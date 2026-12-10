---
title: "Integration Guides"
parent: "Email System Reference"
grand_parent: "Email"
nav_order: 8
redirect_from:
  - /email-system-reference/guides/08-integration-guides.html
---

{% raw %}
# Integration Guides

Step-by-step guides for integrating the email system into existing projects and migrating from basic email implementations.

## Table of Contents

1. [Migrating from Basic Email](#migrating-from-basic-email)
2. [Adding to Echo Projects](#adding-to-echo-projects)
3. [Adding to Gin Projects](#adding-to-gin-projects)
4. [Adding to PocketBase Projects](#adding-to-pocketbase-projects)
5. [Migration Strategies](#migration-strategies)

## Migrating from Basic Email

### Before: Basic SMTP

```go
// Old approach - blocking, no templates, no error handling
func sendEmail(to, subject, body string) {
    from := "noreply@example.com"
    password := "hardcoded-password" // ❌ Insecure

    msg := []byte("To: " + to + "\r\n" +
        "Subject: " + subject + "\r\n" +
        "\r\n" +
        body + "\r\n")

    auth := smtp.PlainAuth("", from, password, "smtp.gmail.com")

    // ❌ Blocks request, no retries, no metrics
    smtp.SendMail("smtp.gmail.com:587", auth, from, []string{to}, msg)
}
```

### After: Production-Ready System

```go
// New approach - async, templates, error handling, monitoring
func sendWelcomeEmail(user User) error {
    return mailService.SendTemplate(mail.TemplateEmail{
        To:           []string{user.Email},
        Subject:      "Welcome to " + appConfig.AppName,
        TemplateName: "welcome",
        Data: map[string]interface{}{
            "Name":    user.Name,
            "AppName": appConfig.AppName,
        },
    })
}
```

### Migration Steps

**Step 1: Install Package**

```bash
# Add to your project
mkdir -p pkg/mail
cp -r /path/to/email-system/pkg/mail/* pkg/mail/
```

**Step 2: Update Configuration**

```go
// config/email.go
type Config struct {
    // ... existing config

    // Add email config
    Email struct {
        Host     string
        Port     string
        User     string
        Password string
        From     string
    }
}

// Load from environment
func LoadConfig() (*Config, error) {
    cfg := &Config{}

    // ... existing loading

    cfg.Email.Host = os.Getenv("EMAIL_HOST")
    cfg.Email.Port = os.Getenv("EMAIL_PORT")
    cfg.Email.User = os.Getenv("EMAIL_USER")
    cfg.Email.Password = os.Getenv("EMAIL_PASSWORD")
    cfg.Email.From = os.Getenv("EMAIL_FROM")

    return cfg, nil
}
```

**Step 3: Initialize Service**

```go
// main.go
func main() {
    // ... existing initialization

    // Initialize email service
    emailConfig := &mail.EmailConfig{
        SMTPHost:     config.Email.Host,
        SMTPPort:     config.Email.Port,
        SMTPUser:     config.Email.User,
        SMTPPassword: config.Email.Password,
        FromAddress:  config.Email.From,
        FromName:     config.AppName,
    }

    logger := log.New(os.Stdout, "[EMAIL] ", log.LstdFlags)
    mailService, err := mail.NewService(emailConfig, logger)
    if err != nil {
        log.Fatalf("Failed to initialize email: %v", err)
    }

    mailService.Start()
    defer mailService.Stop()

    // Make available globally
    app.MailService = mailService

    // ... rest of app
}
```

**Step 4: Replace Old Email Calls**

```go
// Before
sendEmail(user.Email, "Welcome!", "<h1>Welcome</h1>")

// After
mailService.SendTemplate(mail.TemplateEmail{
    To:           []string{user.Email},
    Subject:      "Welcome!",
    TemplateName: "welcome",
    Data:         user,
})
```

**Step 5: Create Templates**

```bash
mkdir -p pkg/mail/templates
```

Create `pkg/mail/templates/welcome.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Welcome</title>
</head>
<body>
    <h1>Welcome, {{.Name}}!</h1>
    <p>Thanks for joining {{.AppName}}.</p>
</body>
</html>
```

## Adding to Echo Projects

### Complete Integration

**File: `internal/email/service.go`**

```go
package email

import (
    "context"
    "your-project/pkg/mail"

    "github.com/labstack/echo/v4"
)

// contextKey is used for storing mail service in context
type contextKey string

const mailServiceKey contextKey = "mailService"

// Middleware adds mail service to Echo context
func Middleware(mailService *mail.Service) echo.MiddlewareFunc {
    return func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            c.Set(string(mailServiceKey), mailService)
            return next(c)
        }
    }
}

// FromContext retrieves mail service from Echo context
func FromContext(c echo.Context) *mail.Service {
    if service, ok := c.Get(string(mailServiceKey)).(*mail.Service); ok {
        return service
    }
    return nil
}
```

**File: `main.go`**

```go
package main

import (
    "your-project/internal/email"
    "your-project/pkg/mail"

    "github.com/labstack/echo/v4"
)

func main() {
    e := echo.New()

    // Initialize email service
    mailService := initMailService()
    defer mailService.Stop()

    // Add email middleware
    e.Use(email.Middleware(mailService))

    // Register routes
    e.POST("/register", registerHandler)
    e.POST("/password/reset", passwordResetHandler)

    e.Start(":8080")
}

func initMailService() *mail.Service {
    config := &mail.EmailConfig{
        SMTPHost:     os.Getenv("EMAIL_HOST"),
        SMTPPort:     os.Getenv("EMAIL_PORT"),
        SMTPUser:     os.Getenv("EMAIL_USER"),
        SMTPPassword: os.Getenv("EMAIL_PASSWORD"),
        FromAddress:  os.Getenv("EMAIL_FROM"),
    }

    logger := log.New(os.Stdout, "[EMAIL] ", log.LstdFlags)
    service, _ := mail.NewService(config, logger)
    service.Start()

    return service
}
```

**File: `handlers/register.go`**

```go
package handlers

import (
    "net/http"
    "your-project/internal/email"

    "github.com/labstack/echo/v4"
)

func registerHandler(c echo.Context) error {
    var req RegisterRequest
    if err := c.Bind(&req); err != nil {
        return err
    }

    // Create user
    user := createUser(req)

    // Send welcome email
    mailService := email.FromContext(c)
    mailService.SendTemplate(mail.TemplateEmail{
        To:           []string{user.Email},
        Subject:      "Welcome to Our App!",
        TemplateName: "welcome",
        Data:         user,
    })

    return c.JSON(http.StatusOK, user)
}
```

## Adding to Gin Projects

### Complete Integration

**File: `internal/email/middleware.go`**

```go
package email

import (
    "your-project/pkg/mail"

    "github.com/gin-gonic/gin"
)

const mailServiceKey = "mailService"

// Middleware adds mail service to Gin context
func Middleware(mailService *mail.Service) gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Set(mailServiceKey, mailService)
        c.Next()
    }
}

// FromContext retrieves mail service from Gin context
func FromContext(c *gin.Context) *mail.Service {
    if service, exists := c.Get(mailServiceKey); exists {
        return service.(*mail.Service)
    }
    return nil
}
```

**File: `main.go`**

```go
package main

import (
    "your-project/internal/email"
    "your-project/pkg/mail"

    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default()

    // Initialize email service
    mailService := initMailService()
    defer mailService.Stop()

    // Add email middleware
    r.Use(email.Middleware(mailService))

    // Register routes
    r.POST("/register", registerHandler)
    r.POST("/password/reset", passwordResetHandler)

    r.Run(":8080")
}
```

**File: `handlers/register.go`**

```go
package handlers

import (
    "net/http"
    "your-project/internal/email"

    "github.com/gin-gonic/gin"
)

func registerHandler(c *gin.Context) {
    var req RegisterRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }

    // Create user
    user := createUser(req)

    // Send welcome email
    mailService := email.FromContext(c)
    mailService.SendTemplate(mail.TemplateEmail{
        To:           []string{user.Email},
        Subject:      "Welcome!",
        TemplateName: "welcome",
        Data:         user,
    })

    c.JSON(http.StatusOK, user)
}
```

## Adding to PocketBase Projects

### Complete Integration

**File: `main.go`**

```go
package main

import (
    "log"
    "os"

    "your-project/pkg/mail"

    "github.com/pocketbase/pocketbase"
    "github.com/pocketbase/pocketbase/core"
)

func main() {
    app := pocketbase.New()

    // Initialize email service
    mailService := initMailService()

    // Hook into user creation
    app.OnRecordAfterCreateRequest("users").Add(func(e *core.RecordCreateEvent) error {
        user := e.Record

        // Send welcome email
        mailService.SendTemplate(mail.TemplateEmail{
            To:           []string{user.GetString("email")},
            Subject:      "Welcome!",
            TemplateName: "welcome",
            Data: map[string]interface{}{
                "Name":  user.GetString("name"),
                "Email": user.GetString("email"),
            },
        })

        return nil
    })

    // Custom email endpoint
    app.OnBeforeServe().Add(func(e *core.ServeEvent) error {
        e.Router.POST("/api/contact", func(c echo.Context) error {
            var req ContactRequest
            if err := c.Bind(&req); err != nil {
                return err
            }

            // Send contact email
            mailService.SendTemplate(mail.TemplateEmail{
                To:           []string{"support@example.com"},
                Subject:      "Contact Form: " + req.Subject,
                TemplateName: "contact",
                Data:         req,
            })

            return c.JSON(200, map[string]bool{"success": true})
        })

        return nil
    })

    // Graceful shutdown
    defer mailService.Stop()

    if err := app.Start(); err != nil {
        log.Fatal(err)
    }
}

func initMailService() *mail.Service {
    config := &mail.EmailConfig{
        SMTPHost:     os.Getenv("EMAIL_HOST"),
        SMTPPort:     os.Getenv("EMAIL_PORT"),
        SMTPUser:     os.Getenv("EMAIL_USER"),
        SMTPPassword: os.Getenv("EMAIL_PASSWORD"),
        FromAddress:  os.Getenv("EMAIL_FROM"),
        FromName:     "My PocketBase App",
    }

    logger := log.New(os.Stdout, "[EMAIL] ", log.LstdFlags)
    service, _ := mail.NewService(config, logger)
    service.Start()

    return service
}
```

### PocketBase Hooks Integration

```go
// Password reset hook
app.OnRecordBeforeUpdateRequest("users").Add(func(e *core.RecordUpdateEvent) error {
    // Check if password is being reset
    if e.Record.GetString("passwordResetToken") != "" {
        mailService.SendTemplate(mail.TemplateEmail{
            To:           []string{e.Record.GetString("email")},
            Subject:      "Password Reset Code",
            TemplateName: "password_reset",
            Data: map[string]interface{}{
                "Name":      e.Record.GetString("name"),
                "Code":      e.Record.GetString("passwordResetToken"),
                "ExpiresAt": time.Now().Add(30 * time.Minute),
            },
        })
    }

    return nil
})

// Order confirmation hook
app.OnRecordAfterCreateRequest("orders").Add(func(e *core.RecordCreateEvent) error {
    order := e.Record

    // Get user
    user, _ := app.Dao().FindRecordById("users", order.GetString("user"))

    // Send order confirmation
    mailService.SendTemplate(mail.TemplateEmail{
        To:           []string{user.GetString("email")},
        Subject:      "Order Confirmation #" + order.GetString("number"),
        TemplateName: "order_confirmation",
        Data: map[string]interface{}{
            "OrderNumber": order.GetString("number"),
            "Total":       order.GetFloat("total"),
            "Items":       order.Get("items"),
        },
    })

    return nil
})
```

## Migration Strategies

### Parallel Run (Safest)

Run old and new systems in parallel, then switch:

```go
// Send via both systems initially
func sendEmail(email Email) error {
    // Old system (remove after verification)
    oldSendEmail(email.To[0], email.Subject, email.Body)

    // New system (primary)
    return mailService.Send(email)
}

// After 1 week of monitoring, remove old system
func sendEmail(email Email) error {
    return mailService.Send(email)
}
```

### Feature Flag Migration

Use feature flags to gradually roll out:

```go
func sendEmail(email Email) error {
    if featureFlags.IsEnabled("new_email_system") {
        return mailService.Send(email)
    }

    // Fallback to old system
    return oldSendEmail(email.To[0], email.Subject, email.Body)
}
```

### Gradual Migration Checklist

- [ ] Set up new email service in dev environment
- [ ] Create all required templates
- [ ] Test template rendering
- [ ] Run parallel (old + new) in staging
- [ ] Monitor metrics for 1 week
- [ ] Enable for 10% of production traffic
- [ ] Increase to 50% after 3 days
- [ ] Full rollout after 1 week
- [ ] Remove old email code after 2 weeks
- [ ] Update documentation

## Common Integration Issues

### Issue 1: Environment Variables Not Loading

**Solution:**

```go
// Load .env file explicitly
import "github.com/joho/godotenv"

func init() {
    if err := godotenv.Load(); err != nil {
        log.Println("No .env file found")
    }
}
```

### Issue 2: Templates Not Found

**Solution:**

```go
// Ensure go:embed directive is correct
//go:embed templates/*.html
var templatesFS embed.FS

// Verify templates directory structure
// pkg/mail/templates/welcome.html (correct)
// templates/welcome.html (wrong - not in pkg/mail/)
```

### Issue 3: Channel Deadlock

**Solution:**

```go
// Always start workers before sending
mailService.Start() // MUST be called before Send()

// Send emails
mailService.Send(email)

// Stop on shutdown
defer mailService.Stop()
```

## Next Steps

Continue to **[Provider Setup](09-provider-setup.md)** for SMTP and AWS SES configuration.
{% endraw %}
