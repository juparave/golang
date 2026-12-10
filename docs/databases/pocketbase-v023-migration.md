---
title: "PocketBase v0.23+ Migration"
parent: "Databases"
nav_order: 2
redirect_from:
  - /cheatsheet_v23_migration.html
---

# PocketBase v0.22 → v0.23+ Migration Cheatsheet

## Overview

PocketBase v0.23+ replaced the **Echo** web framework with a standard Go 1.22+ `net/http` router. It also flattened the `Dao` structure, moving database methods directly to the PocketBase app instance.

## Watch out: naming conflict

{: .warning }
**Issue:** Our codebase uses a global variable `app` (of type `*config.AppConfig`) in `server/cmd/web/main.go` and other files. PocketBase examples and new hooks often use `app` to refer to the PocketBase instance (`core.App`).

**Solution:** Rename our global configuration variable `app` to `appConfig` or `cfg` throughout the codebase to avoid shadowing or confusion.

## 1. Dependency Upgrade
Update `go.mod` to use the latest PocketBase version.
```bash
go get github.com/pocketbase/pocketbase@v0.23.0 # or latest
```
*Remove `github.com/labstack/echo/v5` from imports.*

## 2. Routes & Middleware (Echo Removal)
The `echo.Context` is gone. Handlers now receive `*core.RequestEvent`.

| Feature | Old (Echo) | New (PocketBase v0.23+) |
| :--- | :--- | :--- |
| **Handler Signature** | `func(c echo.Context) error` | `func(e *core.RequestEvent) error` |
| **Path Param** | `c.PathParam("id")` | `e.Request.PathValue("id")` |
| **Query Param** | `c.QueryParam("q")` | `e.Request.URL.Query().Get("q")` |
| **Request Body** | `c.Bind(&data)` | `e.BindBody(&data)` |
| **JSON Response** | `c.JSON(200, data)` | `e.JSON(200, data)` |
| **Error Response** | `return echo.NewHTTPError(...)` | `return e.BadRequestError("msg", err)` |
| **Get Auth User** | `c.Get(apis.ContextAuthRecordKey)` | `e.Auth` (a `*core.Record`, `nil` if unauthenticated) |
| **Form File** | `c.FormFile("file")` | `e.FindUploadedFiles("file")` or `e.Request.FormFile("file")` |

### Middleware
Middleware signature changed from returning `echo.HandlerFunc` to using `e.Next()`.
```go
// Old
func AuthMiddleware(next echo.HandlerFunc) echo.HandlerFunc {
    return func(c echo.Context) error {
        // ...
        return next(c)
    }
}

// New
func AuthMiddleware(e *core.RequestEvent) error {
    // ... check logic
    return e.Next()
}
// Usage, inside app.OnServe().BindFunc(func(se *core.ServeEvent) error { ... }):
se.Router.POST("/path", handler).BindFunc(AuthMiddleware)
// built-in alternative: .Bind(apis.RequireAuth())
```

## 3. Database & DAO Access
`pb.Dao()` is removed. DB methods are now directly on the app instance (`pb` or `e.App`).

| Feature | Old (DAO) | New (App Instance) |
| :--- | :--- | :--- |
| **Find Record** | `pb.Dao().FindRecordById(...)` | `pb.FindRecordById(...)` |
| **Save Record** | `pb.Dao().SaveRecord(record)` | `pb.Save(record)` |
| **Find Collection** | `pb.Dao().FindCollectionByNameOrId(...)` | `pb.FindCollectionByNameOrId(...)` |
| **Transaction** | `pb.Dao().RunInTransaction(...)` | `pb.RunInTransaction(...)` |

**Example Migration (`server/internal/models/consecutive.go`):**
```go
// Old
record, err := pb.Dao().FindFirstRecordByData("consecutives", "ref", ref)

// New
record, err := pb.FindFirstRecordByData("consecutives", "ref", ref)
```

## 4. Hooks
Hooks are bound with `BindFunc` and must call `e.Next()`. Request hooks receive
`*core.RecordRequestEvent`; `OnBeforeServe` became `OnServe`.

```go
// Old
app.OnRecordBeforeCreateRequest().Add(func(e *core.RecordCreateEvent) error {
    // ...
    return nil
})

// New
app.OnRecordCreateRequest().BindFunc(func(e *core.RecordRequestEvent) error {
    // ...
    return e.Next()
})
```
*Note: `OnRecordBefore...` often maps to `OnRecord...` with `BindFunc`. Check specific hook names.*

## 5. File Uploads
Migration of `c.FormFile("file")` in `ImportInventoryHandler`.
PocketBase v0.23+ uses `e.Request.FormFile` (standard net/http) or `e.FindUploadedFiles`.
```go
// server/cmd/web/handlers/inventory_import.go

// Old
file, err := c.FormFile("file")

// New
file, header, err := e.Request.FormFile("file")
// OR, to get *filesystem.File values ready to assign to a file field:
files, err := e.FindUploadedFiles("file")
```

## 6. Sentry Integration
`sentryecho` will no longer work.
**Solution:** Use `sentry-go/http` handler or a custom middleware for `*core.RequestEvent`.
```go
// Custom Sentry Middleware
func SentryMiddleware(e *core.RequestEvent) error {
    hub := sentry.CurrentHub().Clone()
    hub.Scope().SetRequest(e.Request)
    // ... attach hub to context if needed, though PocketBase context is different
    
    defer func() {
        if err := recover(); err != nil {
            hub.Recover(err)
            e.JSON(500, map[string]string{"error": "Internal Server Error"})
        }
    }()
    return e.Next()
}
```

## Action plan (example project)

Official guide: [Upgrading to v0.23](https://pocketbase.io/v023upgrade/go/).

1.  **Rename `app`** global variable to `appConfig` in `server/`.
2.  **Update `go.mod`**.
3.  **Fix DAOs**: Search/replace `Dao().` -> nothing (carefully).
4.  **Fix Routes**: Update `server/cmd/web/routes.go` and `server/cmd/web/main.go`.
5.  **Fix Handlers**: Update signatures and logic in `server/cmd/web/handlers/`.
6.  **Fix Hooks**: Update `server/internal/database/ticket_interceptors.go`.
7.  **Replace Sentry**: Remove `sentryecho` usage and implement a simple recovery middleware if needed.
