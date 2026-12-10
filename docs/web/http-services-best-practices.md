---
title: "HTTP Service Best Practices"
parent: "Web Services"
nav_order: 1
redirect_from:
  - /go-http-services-best-practices.html
---

# Best Practices for Writing HTTP Services in Go

This section summarizes Mat Ryer's 2024 article ["How I write HTTP services in Go after 13 years"](https://grafana.com/blog/2024/02/09/how-i-write-http-services-in-go-after-13-years/), which distills modern, maintainable, and testable patterns for building HTTP services in Go. The focus is on explicit dependency injection, clear API surface mapping, testability, and idiomatic Go code.

---

## Key Principles

- **Explicit Dependency Injection:** Pass all dependencies as arguments to constructors and handlers. Avoid hidden dependencies via struct fields.
- **Single Entry Point:** Use a `NewServer` constructor to assemble the HTTP handler, apply middleware, and wire up routes.
- **API Surface in One Place:** List all routes in a single `routes.go` file for clarity.
- **Minimal `main()`:** Delegate all logic to a `run()` function, which takes OS-level dependencies as arguments and returns an error.
- **Testability:** Design so that the entire program can be run and tested from Go tests, with all dependencies injectable.
- **Middleware as Adapters:** Write middleware as functions that wrap `http.Handler`.
- **Handler Factories:** Handler functions return `http.Handler` (or `http.HandlerFunc`), capturing dependencies in closures.
- **Decoding/Encoding Helpers:** Centralize JSON (or other) encoding/decoding logic for consistency.
- **Validation via Interface:** Use a simple `Validator` interface for request validation.
- **Graceful Shutdown:** Use contexts and proper shutdown logic for servers.
- **Inline Types for Handlers:** Define request/response types inside handlers if only used there, to keep global scope clean.
- **Use `sync.Once` for Lazy Expensive Setup:** Defer expensive setup in handlers until first use.

---

## Example Patterns

### 1. Server Construction

```go
func NewServer(
    logger *Logger,
    config *Config,
    commentStore *CommentStore,
    anotherStore *AnotherStore,
) http.Handler {
    mux := http.NewServeMux()
    addRoutes(mux, logger, config, commentStore, anotherStore)
    var handler http.Handler = mux
    handler = someMiddleware(handler)
    handler = someMiddleware2(handler)
    handler = someMiddleware3(handler)
    return handler
}
```

### 2. Route Mapping

```go
func addRoutes(
    mux *http.ServeMux,
    logger *Logger,
    config *Config,
    tenantsStore *TenantsStore,
    commentsStore *CommentsStore,
    conversationService *ConversationService,
    chatGPTService *ChatGPTService,
    authProxy *AuthProxy,
) {
    mux.Handle("/api/v1/", handleTenantsGet(logger, tenantsStore))
    mux.Handle("/oauth2/", handleOAuth2Proxy(logger, authProxy))
    mux.HandleFunc("/healthz", handleHealthzPlease(logger))
    mux.Handle("/", http.NotFoundHandler())
}
```

### 3. Minimal `main()` and `run()`

```go
func run(ctx context.Context, w io.Writer, args []string) error {
    ctx, cancel := signal.NotifyContext(ctx, os.Interrupt)
    defer cancel()
    // ... setup and start server ...
    return nil
}

func main() {
    ctx := context.Background()
    if err := run(ctx, os.Stdout, os.Args); err != nil {
        fmt.Fprintf(os.Stderr, "%s\n", err)
        os.Exit(1)
    }
}
```

### 4. Handler Factories

```go
func handleSomething(logger *Logger) http.Handler {
    thing := prepareThing()
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // use thing to handle request
        logger.Info(r.Context(), "msg", "handleSomething")
    })
}
```

### 5. Encoding/Decoding Helpers

```go
func encode[T any](w http.ResponseWriter, r *http.Request, status int, v T) error {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    if err := json.NewEncoder(w).Encode(v); err != nil {
        return fmt.Errorf("encode json: %w", err)
    }
    return nil
}

func decode[T any](r *http.Request) (T, error) {
    var v T
    if err := json.NewDecoder(r.Body).Decode(&v); err != nil {
        return v, fmt.Errorf("decode json: %w", err)
    }
    return v, nil
}
```

### 6. Validation Interface

```go
type Validator interface {
    Valid(ctx context.Context) map[string]string
}

func decodeValid[T Validator](r *http.Request) (T, map[string]string, error) {
    var v T
    if err := json.NewDecoder(r.Body).Decode(&v); err != nil {
        return v, nil, fmt.Errorf("decode json: %w", err)
    }
    if problems := v.Valid(r.Context()); len(problems) > 0 {
        return v, problems, fmt.Errorf("invalid %T: %d problems", v, len(problems))
    }
    return v, nil, nil
}
```

### 7. Middleware as Adapters

```go
func adminOnly(h http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if !currentUser(r).IsAdmin {
            http.NotFound(w, r)
            return
        }
        h.ServeHTTP(w, r)
    })
}
```

#### Middleware Factory Pattern

```go
func newMiddleware(
    logger Logger,
    db *DB,
    slackClient *slack.Client,
    rroll []byte,
) func(h http.Handler) http.Handler

// Usage:
middleware := newMiddleware(logger, db, slackClient, rroll)
mux.Handle("/route1", middleware(handleSomething(handlerDeps)))
```

### 8. Inline Types in Handlers

```go
func handleSomething() http.HandlerFunc {
    type request struct {
        Name string
    }
    type response struct {
        Greeting string `json:"greeting"`
    }
    return func(w http.ResponseWriter, r *http.Request) {
        // ...
    }
}
```

### 9. Lazy Setup with `sync.Once`

```go
func handleTemplate(files ...string) http.HandlerFunc {
    var (
        init   sync.Once
        tpl    *template.Template
        tplerr error
    )
    return func(w http.ResponseWriter, r *http.Request) {
        init.Do(func() {
            tpl, tplerr = template.ParseFiles(files...)
        })
        if tplerr != nil {
            http.Error(w, tplerr.Error(), http.StatusInternalServerError)
            return
        }
        // use tpl
    }
}
```

### 10. End-to-End Testability

- Prefer end-to-end tests that call the `run` function and interact with the API as a user would.
- Use context cancellation and `/healthz` endpoints to manage test lifecycle and readiness.

#### Example: Waiting for Readiness in Tests

```go
func waitForReady(
    ctx context.Context,
    timeout time.Duration,
    endpoint string,
) error {
    client := http.Client{}
    startTime := time.Now()
    for {
        req, err := http.NewRequestWithContext(ctx, http.MethodGet, endpoint, nil)
        if err != nil {
            return fmt.Errorf("failed to create request: %w", err)
        }
        resp, err := client.Do(req)
        if err != nil {
            continue
        }
        if resp.StatusCode == http.StatusOK {
            resp.Body.Close()
            return nil
        }
        resp.Body.Close()
        select {
        case <-ctx.Done():
            return ctx.Err()
        default:
            if time.Since(startTime) >= timeout {
                return fmt.Errorf("timeout reached while waiting for endpoint")
            }
            time.Sleep(250 * time.Millisecond)
        }
    }
}
```

---

## Summary

- **Explicit, dependency-injected, and testable code** is the goal.
- **Keep the API surface and wiring clear and in one place.**
- **Handlers and middleware should be composable and easy to test.**
- **Prefer end-to-end tests, but use unit tests where appropriate.**
- **Graceful shutdown and readiness endpoints are essential for robust services.**

These patterns are proven in production and scale from small to large Go HTTP services.
