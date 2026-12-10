---
title: "Setup & Architecture"
parent: "Email System Reference"
grand_parent: "Email"
nav_order: 1
redirect_from:
  - /email-system-reference/guides/01-setup-and-architecture.html
---

# Setup & Architecture - Complete Walkthrough

This guide walks you through building a production-ready email system from scratch, following proven architectural patterns.

## Table of Contents

1. [Project Structure](#project-structure)
2. [Core Components](#core-components)
3. [Step-by-Step Implementation](#step-by-step-implementation)
4. [Integration Examples](#integration-examples)

## Project Structure

```
your-project/
├── pkg/
│   └── mail/
│       ├── service.go          # Main email service
│       ├── sender.go            # SMTP/API sending logic
│       ├── templates.go         # Template management
│       ├── cache.go             # Template caching
│       ├── types.go             # Data structures
│       ├── templates/           # Embedded templates
│       │   ├── welcome.html
│       │   ├── password_reset.html
│       │   └── alert.html
│       └── assets/              # Embedded assets
│           └── logo.png
├── config/
│   └── email.go                 # Configuration structs
└── main.go
```

## Core Components

### 1. Configuration

**File: `config/email.go`**

```go
package config

// EmailConfig holds all email service configuration
type EmailConfig struct {
    // SMTP Settings
    SMTPHost     string
    SMTPPort     string
    SMTPUser     string
    SMTPPassword string

    // Email Headers
    FromAddress string
    FromName    string

    // Provider Selection
    Provider     string // "smtp" or "aws_ses"

    // AWS SES (if using)
    AWSRegion    string
    AWSAccessKey string
    AWSSecretKey string

    // Operational Settings
    ChannelBuffer int  // Email queue size (default: 100)
    EnableAsync   bool // Send async via channel (default: true)

    // Development/Testing
    DevMode       bool   // Enable preview mode
    TestRecipient string // Override all recipients in dev mode
}

// LoadFromEnv loads email config from environment variables
func LoadEmailConfig() (*EmailConfig, error) {
    config := &EmailConfig{
        SMTPHost:      os.Getenv("EMAIL_HOST"),
        SMTPPort:      os.Getenv("EMAIL_PORT"),
        SMTPUser:      os.Getenv("EMAIL_USER"),
        SMTPPassword:  os.Getenv("EMAIL_PASSWORD"),
        FromAddress:   os.Getenv("EMAIL_FROM_ADDRESS"),
        FromName:      os.Getenv("EMAIL_FROM_NAME"),
        Provider:      getEnvOrDefault("EMAIL_PROVIDER", "smtp"),
        ChannelBuffer: getEnvAsInt("EMAIL_CHANNEL_BUFFER", 100),
        EnableAsync:   getEnvAsBool("EMAIL_ASYNC", true),
        DevMode:       getEnvAsBool("EMAIL_DEV_MODE", false),
    }

    // Validate required fields
    if config.SMTPHost == "" || config.FromAddress == "" {
        return nil, fmt.Errorf("missing required email configuration")
    }

    return config, nil
}

func getEnvOrDefault(key, defaultVal string) string {
    if val := os.Getenv(key); val != "" {
        return val
    }
    return defaultVal
}

func getEnvAsInt(key string, defaultVal int) int {
    if val := os.Getenv(key); val != "" {
        if i, err := strconv.Atoi(val); err == nil {
            return i
        }
    }
    return defaultVal
}

func getEnvAsBool(key string, defaultVal bool) bool {
    if val := os.Getenv(key); val != "" {
        if b, err := strconv.ParseBool(val); err == nil {
            return b
        }
    }
    return defaultVal
}
```

### 2. Data Structures

**File: `pkg/mail/types.go`**

```go
package mail

import "time"

// Email represents a basic email to send
type Email struct {
    To          []string
    Cc          []string
    Bcc         []string
    Subject     string
    Body        string    // Plain HTML body
    Attachments []Attachment
}

// TemplateEmail represents an email using a template
type TemplateEmail struct {
    To           []string
    Cc           []string
    Bcc          []string
    Subject      string
    TemplateName string      // Template filename without .html
    Data         interface{} // Context data for template
    Attachments  []Attachment
}

// Attachment represents an email attachment
type Attachment struct {
    Filename    string
    ContentType string
    Data        []byte
    Inline      bool   // If true, embed as CID attachment
    ContentID   string // For inline attachments
}

// EmailResult represents the outcome of sending an email
type EmailResult struct {
    Success   bool
    MessageID string
    Error     error
    SentAt    time.Time
}

// MailData is the internal structure sent through the channel
type MailData struct {
    Email        *Email
    TemplateData *TemplateEmail
    ResultChan   chan<- EmailResult // Optional: for blocking sends
}
```

### 3. Main Service

**File: `pkg/mail/service.go`**

```go
package mail

import (
    "fmt"
    "log"
    "sync"
    "time"

    "your-project/config"
)

// Service manages email operations
type Service struct {
    config      *config.EmailConfig
    mailChan    chan MailData
    sender      Sender
    templates   *TemplateManager
    cache       *TemplateCache
    logger      *log.Logger
    wg          sync.WaitGroup
    shutdown    chan struct{}
}

// NewService creates a new email service
func NewService(cfg *config.EmailConfig, logger *log.Logger) (*Service, error) {
    // Initialize sender based on provider
    var sender Sender
    var err error

    switch cfg.Provider {
    case "smtp":
        sender, err = NewSMTPSender(cfg)
    case "aws_ses":
        sender, err = NewSESSender(cfg)
    default:
        return nil, fmt.Errorf("unknown email provider: %s", cfg.Provider)
    }

    if err != nil {
        return nil, fmt.Errorf("failed to initialize email sender: %w", err)
    }

    // Initialize template manager
    templates, err := NewTemplateManager()
    if err != nil {
        return nil, fmt.Errorf("failed to load templates: %w", err)
    }

    service := &Service{
        config:    cfg,
        mailChan:  make(chan MailData, cfg.ChannelBuffer),
        sender:    sender,
        templates: templates,
        cache:     NewTemplateCache(10 * time.Minute), // 10min cache TTL
        logger:    logger,
        shutdown:  make(chan struct{}),
    }

    return service, nil
}

// Start begins the background email worker
func (s *Service) Start() {
    s.wg.Add(1)
    go s.worker()
    s.logger.Println("Email service started")
}

// Stop gracefully shuts down the email service
func (s *Service) Stop() {
    close(s.shutdown)
    s.wg.Wait()
    close(s.mailChan)
    s.logger.Println("Email service stopped")
}

// Send sends a basic HTML email
func (s *Service) Send(email Email) error {
    if !s.config.EnableAsync {
        return s.sendSync(email)
    }

    // Async send via channel
    select {
    case s.mailChan <- MailData{Email: &email}:
        return nil
    default:
        s.logger.Println("WARNING: Email channel full, sending synchronously")
        return s.sendSync(email)
    }
}

// SendTemplate sends an email using a template
func (s *Service) SendTemplate(email TemplateEmail) error {
    if !s.config.EnableAsync {
        return s.sendTemplateSync(email)
    }

    // Async send via channel
    select {
    case s.mailChan <- MailData{TemplateData: &email}:
        return nil
    default:
        s.logger.Println("WARNING: Email channel full, sending synchronously")
        return s.sendTemplateSync(email)
    }
}

// SendBlocking sends an email and waits for result
func (s *Service) SendBlocking(email Email) EmailResult {
    resultChan := make(chan EmailResult, 1)

    s.mailChan <- MailData{
        Email:      &email,
        ResultChan: resultChan,
    }

    return <-resultChan
}

// worker is the background goroutine that processes email queue
func (s *Service) worker() {
    defer s.wg.Done()

    for {
        select {
        case <-s.shutdown:
            s.logger.Println("Email worker shutting down...")
            return

        case mailData := <-s.mailChan:
            var result EmailResult

            if mailData.Email != nil {
                result = s.processSend(*mailData.Email)
            } else if mailData.TemplateData != nil {
                result = s.processTemplateSend(*mailData.TemplateData)
            }

            // Send result back if blocking send
            if mailData.ResultChan != nil {
                mailData.ResultChan <- result
            }

            // Log errors
            if !result.Success {
                s.logger.Printf("Email send failed: %v", result.Error)
            } else {
                s.logger.Printf("Email sent successfully: %s", result.MessageID)
            }
        }
    }
}

// processSend handles the actual sending of a basic email
func (s *Service) processSend(email Email) EmailResult {
    // Apply dev mode overrides
    if s.config.DevMode && s.config.TestRecipient != "" {
        email.To = []string{s.config.TestRecipient}
        email.Cc = nil
        email.Bcc = nil
    }

    // Send via provider
    messageID, err := s.sender.Send(email)

    return EmailResult{
        Success:   err == nil,
        MessageID: messageID,
        Error:     err,
        SentAt:    time.Now(),
    }
}

// processTemplateSend handles template-based email sending
func (s *Service) processTemplateSend(email TemplateEmail) EmailResult {
    // Check cache first
    cacheKey := s.cache.GenerateKey(email.TemplateName, email.Data)
    if cached, found := s.cache.Get(cacheKey); found {
        s.logger.Printf("Using cached template: %s", email.TemplateName)
        return s.processSend(Email{
            To:          email.To,
            Cc:          email.Cc,
            Bcc:         email.Bcc,
            Subject:     email.Subject,
            Body:        cached,
            Attachments: email.Attachments,
        })
    }

    // Render template
    rendered, err := s.templates.Render(email.TemplateName, email.Data)
    if err != nil {
        return EmailResult{
            Success: false,
            Error:   fmt.Errorf("template render failed: %w", err),
            SentAt:  time.Now(),
        }
    }

    // Cache rendered output
    s.cache.Set(cacheKey, rendered)

    // Send email
    return s.processSend(Email{
        To:          email.To,
        Cc:          email.Cc,
        Bcc:         email.Bcc,
        Subject:     email.Subject,
        Body:        rendered,
        Attachments: email.Attachments,
    })
}

// sendSync sends email synchronously (for dev/testing)
func (s *Service) sendSync(email Email) error {
    result := s.processSend(email)
    return result.Error
}

// sendTemplateSync sends template email synchronously
func (s *Service) sendTemplateSync(email TemplateEmail) error {
    result := s.processTemplateSend(email)
    return result.Error
}

// GetQueueSize returns current email queue size
func (s *Service) GetQueueSize() int {
    return len(s.mailChan)
}

// ClearCache clears the template cache
func (s *Service) ClearCache() {
    s.cache.Clear()
    s.logger.Println("Template cache cleared")
}
```

## Step-by-Step Implementation

### Step 1: Initialize Project Structure

```bash
mkdir -p pkg/mail/templates
mkdir -p pkg/mail/assets
mkdir -p config
touch pkg/mail/service.go
touch pkg/mail/types.go
touch pkg/mail/sender.go
touch pkg/mail/templates.go
touch pkg/mail/cache.go
touch config/email.go
```

### Step 2: Set Up Environment Variables

**File: `.env`**

```bash
# SMTP Configuration
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=noreply@example.com
EMAIL_PASSWORD=your-app-password

# Email Headers
EMAIL_FROM_ADDRESS=noreply@example.com
EMAIL_FROM_NAME=My Application

# Provider Selection
EMAIL_PROVIDER=smtp

# Operational Settings
EMAIL_CHANNEL_BUFFER=100
EMAIL_ASYNC=true

# Development Settings
EMAIL_DEV_MODE=true
EMAIL_TEST_RECIPIENT=developer@example.com
```

### Step 3: Initialize in Application

**File: `main.go`**

```go
package main

import (
    "log"
    "os"
    "os/signal"
    "syscall"

    "your-project/config"
    "your-project/pkg/mail"

    "github.com/joho/godotenv"
)

func main() {
    // Load environment variables
    if err := godotenv.Load(); err != nil {
        log.Println("No .env file found, using system env vars")
    }

    // Initialize logger
    logger := log.New(os.Stdout, "[EMAIL] ", log.LstdFlags)

    // Load email configuration
    emailConfig, err := config.LoadEmailConfig()
    if err != nil {
        log.Fatalf("Failed to load email config: %v", err)
    }

    // Create email service
    mailService, err := mail.NewService(emailConfig, logger)
    if err != nil {
        log.Fatalf("Failed to create email service: %v", err)
    }

    // Start background worker
    mailService.Start()

    // Ensure graceful shutdown
    defer mailService.Stop()

    // Example: Send welcome email
    err = mailService.SendTemplate(mail.TemplateEmail{
        To:           []string{"user@example.com"},
        Subject:      "Welcome to Our App!",
        TemplateName: "welcome",
        Data: map[string]interface{}{
            "Name":    "John Doe",
            "AppName": "My Application",
        },
    })

    if err != nil {
        log.Printf("Failed to queue email: %v", err)
    } else {
        log.Println("Email queued successfully")
    }

    // Wait for graceful shutdown
    waitForShutdown(mailService, logger)
}

func waitForShutdown(mailService *mail.Service, logger *log.Logger) {
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)

    <-sigChan
    logger.Println("Shutdown signal received, draining email queue...")

    // Give emails time to send before shutdown
    for mailService.GetQueueSize() > 0 {
        logger.Printf("Waiting for %d emails to send...", mailService.GetQueueSize())
        time.Sleep(1 * time.Second)
    }

    logger.Println("All emails sent, shutting down")
}
```

## Integration Examples

### Echo Framework

```go
package main

import (
    "github.com/labstack/echo/v4"
    "your-project/pkg/mail"
)

func main() {
    e := echo.New()

    // Initialize mail service
    mailService, _ := mail.NewService(emailConfig, logger)
    mailService.Start()
    defer mailService.Stop()

    // Add to Echo context
    e.Use(func(next echo.HandlerFunc) echo.HandlerFunc {
        return func(c echo.Context) error {
            c.Set("mail", mailService)
            return next(c)
        }
    })

    // Use in handlers
    e.POST("/register", func(c echo.Context) error {
        mailService := c.Get("mail").(*mail.Service)

        mailService.SendTemplate(mail.TemplateEmail{
            To:           []string{user.Email},
            Subject:      "Welcome!",
            TemplateName: "welcome",
            Data:         user,
        })

        return c.JSON(200, "User registered")
    })

    e.Start(":8080")
}
```

### Gin Framework

```go
package main

import (
    "github.com/gin-gonic/gin"
    "your-project/pkg/mail"
)

func main() {
    r := gin.Default()

    // Initialize mail service
    mailService, _ := mail.NewService(emailConfig, logger)
    mailService.Start()
    defer mailService.Stop()

    // Add to Gin context
    r.Use(func(c *gin.Context) {
        c.Set("mail", mailService)
        c.Next()
    })

    // Use in handlers
    r.POST("/register", func(c *gin.Context) {
        mailService := c.MustGet("mail").(*mail.Service)

        mailService.SendTemplate(mail.TemplateEmail{
            To:           []string{user.Email},
            Subject:      "Welcome!",
            TemplateName: "welcome",
            Data:         user,
        })

        c.JSON(200, gin.H{"message": "User registered"})
    })

    r.Run(":8080")
}
```

### Standalone Service

```go
package main

import (
    "your-project/pkg/mail"
)

// Create global mail service
var mailService *mail.Service

func init() {
    config, _ := config.LoadEmailConfig()
    logger := log.New(os.Stdout, "[EMAIL] ", log.LstdFlags)

    mailService, _ = mail.NewService(config, logger)
    mailService.Start()
}

// Use anywhere in your application
func RegisterUser(user User) error {
    // ... registration logic ...

    // Send welcome email
    return mailService.SendTemplate(mail.TemplateEmail{
        To:           []string{user.Email},
        Subject:      "Welcome!",
        TemplateName: "welcome",
        Data:         user,
    })
}
```

## Architecture Decisions Explained

### Why Channel-Based?

**Problem**: Email sending can take 1-5 seconds, blocking HTTP requests.

**Solution**: Buffer emails in a channel, process asynchronously.

**Benefits**:
- HTTP handlers return immediately (< 1ms)
- Natural rate limiting via buffer size
- Graceful degradation when queue full
- Easy to monitor (queue size metric)

### Why Dual Caching?

**Problem**: Rendering HTML templates is CPU-intensive.

**Solution**:
1. **Compile-time**: Embed templates in binary (no file I/O)
2. **Runtime**: Cache rendered output (skip re-rendering)

**Benefits**:
- 10x faster email sending for common templates
- No disk access in production
- Memory-efficient with TTL-based eviction

### Why Interface-Based Senders?

**Problem**: Need to support multiple email providers.

**Solution**: `Sender` interface with SMTP/SES implementations.

**Benefits**:
- Easy to add new providers (Mailgun, SendGrid)
- Testable with mock senders
- Switch providers without code changes

## Next Steps

Continue to **[Templates & Caching](02-templates-and-caching.md)** to implement the template system.
