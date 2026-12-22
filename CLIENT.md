В репозитории `github.com/cli/cli/v2` создание `http.Client` устроено многослойно: от ленивой инициализации в фабрике зависимостей до цепочки `http.RoundTripper`-ов и базового конструктора во внешней библиотеке `cli/go-gh`.

Ниже — путь создания `http.Client` сверху вниз и ключевые приёмы работы с ним, которые стоит изучить на этом примере.

---

### 1. Точка входа и ленивая фабрика: `pkg/cmd/factory/default.go`

При запуске `gh` (`cmd/gh/main.go` → `internal/ghcmd/cmd.go`) вызывается `factory.New(...)` из `pkg/cmd/factory/default.go`, который собирает структуру `cmdutil.Factory`.

Важная деталь: **`http.Client` не создаётся сразу при старте приложения.** Вместо готового `*http.Client` фабрика хранит функции-конструкторы:

- `HttpClient func() (*http.Client, error)` — основной клиент для GitHub API.
- `PlainHttpClient func() (*http.Client, error)` — «чистый» клиент без авто-подстановки токенов (нужен, например, в `pkg/cmd/auth/login/login.go` во время авторизации).

**Зачем так сделано:**
Команды получают зависимости **лениво** только внутри `RunE`. Создание клиента требует чтения конфигурации (`hosts.yml`), настройки логирования (`IOStreams`) и потенциального обращения к системному хранилищу ключей (keyring). Если пользователь вызвал `gh --help` или неверно передал флаги, лишней инициализации не происходит.

*(Примечание: команда `gh api` в `pkg/cmd/api/api.go` вызывает `api.NewHTTPClient` напрямую со своей сигнатурой `func(api.HTTPClientOptions) (*http.Client, error)`, чтобы гибко управлять кэшем и подробным логированием через флаги.)*

---

### 2. Сборка и настройка транспортов в самом `cli/cli`: `api/http_client.go`

Главный файл внутри репозитория, который стоит открыть для изучения — **`api/http_client.go`**. В нём находятся функции `NewHTTPClient(opts HTTPClientOptions)` и `NewExternalHTTPClient(opts ExternalHTTPClientOptions)`.

Сначала `NewHTTPClient` делегирует базовое создание клиента библиотеке `github.com/cli/go-gh/v2/pkg/api` (`ghAPI.NewHTTPClient(clientOpts)`), а затем оборачивает его `client.Transport` в свои middleware.

На этом уровне можно подсмотреть несколько важных тонкостей работы с `http.Client`:

#### А. Обман базового конструктора ради динамической авторизации

В `ghAPI.ClientOptions` намеренно передаются невалидные заглушки:

```go
clientOpts := ghAPI.ClientOptions{
    Host:      "none",
    AuthToken: "none",
    ...
}
```

Это сделано специально, чтобы `go-gh` не зашивал токен и хост статически в момент создания клиента. Вместо этого `cli/cli` определяет хост и подставляет токен **в момент каждого запроса** через собственный `RoundTripper` (`AddAuthTokenHeader` или `AddAuthTokenHeaderWithRefresh`).

- Это позволяет одному клиенту работать с разными инстансами (например, `github.com` и GitHub Enterprise Server) и **на лету обновлять истекающий токен** прямо перед выполнением запроса.

#### Б. Паттерн Decorator (Middleware) через `http.RoundTripper` и `funcTripper`

В Go стандартный способ расширять поведение `http.Client` — оборачивать `client.Transport` (интерфейс `http.RoundTripper`). Чтобы не создавать новую структуру под каждый мелкий перехватчик, в `api/http_client.go` используется функциональный адаптер `funcTripper` (по аналогии с `http.HandlerFunc`):

```go
type funcTripper struct {
    roundTrip func(*http.Request) (*http.Response, error)
}
func (tr funcTripper) RoundTrip(req *http.Request) (*http.Response, error) {
    return tr.roundTrip(req)
}
```

Через него реализованы:

- `AddAuthTokenHeader` / `AddAuthTokenHeaderWithRefresh` — добавление заголовка `Authorization`.
- `AddCacheTTLHeader` — добавление внутреннего заголовка `X-GH-CACHE-TTL`, чтобы слой кэширования в `go-gh` закэшировал ответ на нужное время.
- `ExtractHeader` — чтение нужного заголовка из `http.Response` (например, OAuth scopes) прозрачно для вызывающего кода.
- `telemetryDisablerTransport` — обёртка, которая отключает телеметрию, если целевой хост оказался enterprise-инстансом.

#### В. Безопасное клонирование `http.Client` (`NewCachedHTTPClient`)

Обратите внимание, как в `api/http_client.go` создаётся кэширующий клиент поверх уже существующего:

```go
func NewCachedHTTPClient(httpClient *http.Client, ttl time.Duration) *http.Client {
    newClient := *httpClient
    newClient.Transport = AddCacheTTLHeader(httpClient.Transport, ttl)
    return &newClient
}
```

Копирование структуры `http.Client` по значению (`newClient := *httpClient`) с заменой только поля `Transport` позволяет:

1. Не мутировать исходный `httpClient` для остальных частей программы.
2. **Переиспользовать базовый `http.Transport` (пул TCP/TLS-соединений)**, просто обернув его в ещё один `RoundTripper` (так делают, например, для кэширования запросов `featuredetection` на 24 часа).

#### Г. Изоляция клиентов для внешних хостов (`NewExternalHTTPClient`)

Если программе нужно сходить на сторонний URL (не к GitHub API), используется `NewExternalHTTPClient`. Он выставляет `SkipDefaultHeaders: true` и не навешивает транспорты авторизации. Это защищает от утечки токенов при обращении к внешним ресурсам (при этом сохраняя `User-Agent` и отладочный логгер).

#### Д. Разделение уровней отладочного логирования (`LogHeadlineOnly`)

Для вывода HTTP-трафика (при `GH_DEBUG=api`) подключается библиотека `henvic/httpretty`. Примечательная тонкость в `HTTPClientOptions`: флаг `LogHeadlineOnly` нужен для клиента обновления токенов (token refresher), чтобы при фоновом обновлении токена в середину пользовательского лога не вывалились заголовки и тело auth-запроса.

---

### 3. Где физически создаётся `*http.Client`: `github.com/cli/go-gh/v2/pkg/api`

Конечное инстанцирование `&http.Client{...}` происходит не в самом `cli/cli`, а в вынесенной библиотеке **`github.com/cli/go-gh/v2/pkg/api`** (файл `http_client.go` в репозитории `cli/go-gh`).

На этом уровне настраиваются:

- **Базовый транспорт**: по умолчанию используется `http.DefaultTransport` (что автоматически даёт пул соединений и поддержку переменных окружения `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`).
- **Unix Domain Socket**: если в настройках задан `UnixDomainSocket`, базовый транспорт настраивается на диалер через unix-сокет.
- **Защита терминала (Sanitizer)**: в цепочку транспортов `go-gh` встроен `newSanitizerRoundTripper` (пакет `asciisanitizer`), который вычищает опасные ANSI escape-последовательности из ответов сервера до того, как они попадут в консоль.
- **HTTP-кэш на диске** (управляется через `EnableCache` и `CacheTTL`).
- **Таймаут и логгер (`httpretty`)**.

---

### 4. Что ещё полезно посмотреть рядом

1. **`api/client.go` (`NewClientFromHTTP`)** — обёртка над `*http.Client`, которая добавляет удобные методы для REST/GraphQL, пагинацию и по-запросные опции (`RequestOption`), например `WithoutFollowingRedirects` (показано, как аккуратно управлять политикой редиректов `CheckRedirect` на уровне одного запроса, не ломая общий клиент).
2. **`pkg/httpmock/`** — реализация моков для `http.Client` в тестах. Весь репозиторий тестирует HTTP-логику без поднятия реальных локальных серверов (`httptest.Server`) просто за счёт подмены `client.Transport` на `httpmock.Registry`, реализующий `http.RoundTripper`.

### Резюме: с каких файлов начать чтение

1. `pkg/cmd/factory/default.go` — посмотреть, как `HttpClient` и `PlainHttpClient` внедряются в команды.
2. `api/http_client.go` — изучить все `RoundTripper`-обёртки, `NewHTTPClient`, `NewExternalHTTPClient` и `NewCachedHTTPClient`.
3. `api/client.go` — посмотреть, как поверх `*http.Client` строится доменный API-клиент.
4. Внешний репозиторий `cli/go-gh` (`pkg/api/http_client.go`) — посмотреть, как конструируется сам базовый `&http.Client{}` поверх `http.DefaultTransport`.
