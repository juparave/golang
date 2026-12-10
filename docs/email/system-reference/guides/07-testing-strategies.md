---
title: "Testing Strategies"
parent: "Email System Reference"
grand_parent: "Email"
nav_order: 7
redirect_from:
  - /email-system-reference/guides/07-testing-strategies.html
---

{% raw %}
# Testing Strategies

Comprehensive testing approaches for email systems including unit tests, integration tests, and preview endpoints.

## Table of Contents

1. [Unit Testing](#unit-testing)
2. [Integration Testing](#integration-testing)
3. [Email Preview Endpoint](#email-preview-endpoint)
4. [Mock Senders](#mock-senders)
5. [Testing Checklist](#testing-checklist)

## Unit Testing

### Testing Template Rendering

**File: `pkg/mail/templates_test.go`**

```go
package mail_test

import (
    "testing"
    "strings"

    "your-project/pkg/mail"
)

func TestTemplateRendering(t *testing.T) {
    tests := []struct {
        name         string
        templateName string
        data         interface{}
        wantContains []string
        wantError    bool
    }{
        {
            name:         "welcome email",
            templateName: "welcome",
            data: map[string]interface{}{
                "Name":    "John Doe",
                "AppName": "TestApp",
            },
            wantContains: []string{
                "John Doe",
                "TestApp",
                "Welcome",
            },
            wantError: false,
        },
        {
            name:         "missing template",
            templateName: "nonexistent",
            data:         map[string]interface{}{},
            wantError:    true,
        },
        {
            name:         "XSS protection",
            templateName: "welcome",
            data: map[string]interface{}{
                "Name": "<script>alert('XSS')</script>",
            },
            wantContains: []string{
                "&lt;script&gt;",
                "&lt;/script&gt;",
            },
            wantError: false,
        },
    }

    tm, err := mail.NewTemplateManager()
    if err != nil {
        t.Fatalf("Failed to create template manager: %v", err)
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result, err := tm.Render(tt.templateName, tt.data)

            if (err != nil) != tt.wantError {
                t.Errorf("Render() error = %v, wantError %v", err, tt.wantError)
                return
            }

            if !tt.wantError {
                for _, want := range tt.wantContains {
                    if !strings.Contains(result, want) {
                        t.Errorf("Render() result missing expected string: %s", want)
                    }
                }
            }
        })
    }
}

func TestCustomTemplateFunctions(t *testing.T) {
    tests := []struct {
        name     string
        template string
        data     interface{}
        want     string
    }{
        {
            name:     "formatDate",
            template: "{{formatDate .Date \"2006-01-02\"}}",
            data: map[string]interface{}{
                "Date": time.Date(2024, 1, 15, 0, 0, 0, 0, time.UTC),
            },
            want: "2024-01-15",
        },
        {
            name:     "truncate",
            template: "{{truncate .Text 10}}",
            data: map[string]interface{}{
                "Text": "This is a long text",
            },
            want: "This is a...",
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            tmpl, _ := template.New("test").Funcs(makeTemplateFuncs()).Parse(tt.template)
            var buf bytes.Buffer
            tmpl.Execute(&buf, tt.data)

            if buf.String() != tt.want {
                t.Errorf("got %q, want %q", buf.String(), tt.want)
            }
        })
    }
}
```

### Testing Email Validation

**File: `pkg/mail/validation_test.go`**

```go
package mail_test

func TestValidateEmail(t *testing.T) {
    tests := []struct {
        email   string
        wantErr bool
    }{
        {"valid@example.com", false},
        {"user+tag@example.com", false},
        {"user@subdomain.example.com", false},
        {"", true},
        {"invalid", true},
        {"invalid@", true},
        {"@invalid.com", true},
        {"no-domain@", true},
    }

    for _, tt := range tests {
        t.Run(tt.email, func(t *testing.T) {
            err := mail.ValidateEmail(tt.email)
            if (err != nil) != tt.wantErr {
                t.Errorf("ValidateEmail(%q) error = %v, wantErr %v",
                    tt.email, err, tt.wantErr)
            }
        })
    }
}
```

### Testing Rate Limiting

**File: `pkg/mail/ratelimit_test.go`**

```go
package mail_test

func TestRateLimiter(t *testing.T) {
    rl := mail.NewRateLimiter(
        3,                // Max 3 emails per user
        100,              // Max 100 total
        1*time.Minute,    // Within 1 minute
    )

    userID := "user123"

    // Should allow first 3 emails
    for i := 0; i < 3; i++ {
        if err := rl.Allow(userID); err != nil {
            t.Errorf("Email %d should be allowed, got error: %v", i+1, err)
        }
    }

    // Should block 4th email
    if err := rl.Allow(userID); err == nil {
        t.Error("4th email should be blocked")
    }

    // Wait for window to expire
    time.Sleep(1 * time.Minute)

    // Should allow after window reset
    if err := rl.Allow(userID); err != nil {
        t.Errorf("Email after window reset should be allowed, got error: %v", err)
    }
}
```

### Testing Template Cache

**File: `pkg/mail/cache_test.go`**

```go
package mail_test

func TestTemplateCache(t *testing.T) {
    cache := mail.NewTemplateCache(5 * time.Minute)

    // Test cache miss
    _, found := cache.Get("nonexistent")
    if found {
        t.Error("Expected cache miss")
    }

    // Test cache set and hit
    cache.Set("key1", "<html>cached content</html>")
    content, found := cache.Get("key1")
    if !found {
        t.Error("Expected cache hit")
    }
    if content != "<html>cached content</html>" {
        t.Errorf("Got %q, want cached content", content)
    }

    // Test expiration
    shortCache := mail.NewTemplateCache(1 * time.Second)
    shortCache.Set("key2", "content")
    time.Sleep(2 * time.Second)

    _, found = shortCache.Get("key2")
    if found {
        t.Error("Expected cache entry to be expired")
    }

    // Test size limit
    limitedCache := mail.NewTemplateCache(5 * time.Minute)
    limitedCache.maxSize = 2

    limitedCache.Set("key1", "content1")
    limitedCache.Set("key2", "content2")
    limitedCache.Set("key3", "content3") // Should evict oldest

    // Check oldest was evicted
    if limitedCache.Size() > 2 {
        t.Errorf("Cache size %d exceeds max size 2", limitedCache.Size())
    }
}
```

## Integration Testing

### Test Setup Helper

**File: `pkg/mail/testing.go`**

```go
package mail

import (
    "log"
    "os"
    "testing"
)

// TestService creates a service for testing
func TestService(t *testing.T) (*Service, *MockSender) {
    t.Helper()

    mockSender := NewMockSender()

    config := &config.EmailConfig{
        FromAddress:   "test@example.com",
        FromName:      "Test Sender",
        ChannelBuffer: 10,
        EnableAsync:   false, // Sync for testing
        DevMode:       true,
    }

    logger := log.New(os.Stdout, "[TEST] ", log.LstdFlags)

    service := &Service{
        config:    config,
        mailChan:  make(chan MailData, config.ChannelBuffer),
        sender:    mockSender,
        templates: mustLoadTemplates(),
        cache:     NewTemplateCache(10 * time.Minute),
        logger:    logger,
        shutdown:  make(chan struct{}),
    }

    return service, mockSender
}

func mustLoadTemplates() *TemplateManager {
    tm, err := NewTemplateManager()
    if err != nil {
        panic(err)
    }
    return tm
}
```

### End-to-End Test

**File: `pkg/mail/integration_test.go`**

```go
package mail_test

func TestSendEmail_EndToEnd(t *testing.T) {
    service, mockSender := mail.TestService(t)

    email := mail.Email{
        To:      []string{"user@example.com"},
        Subject: "Test Email",
        Body:    "<h1>Test</h1>",
    }

    // Send email
    err := service.Send(email)
    if err != nil {
        t.Fatalf("Send failed: %v", err)
    }

    // Verify mock sender received it
    if len(mockSender.SentEmails) != 1 {
        t.Fatalf("Expected 1 sent email, got %d", len(mockSender.SentEmails))
    }

    sent := mockSender.SentEmails[0]
    if sent.Subject != "Test Email" {
        t.Errorf("Got subject %q, want %q", sent.Subject, "Test Email")
    }
}

func TestSendTemplate_EndToEnd(t *testing.T) {
    service, mockSender := mail.TestService(t)

    email := mail.TemplateEmail{
        To:           []string{"user@example.com"},
        Subject:      "Welcome!",
        TemplateName: "welcome",
        Data: map[string]interface{}{
            "Name":    "John",
            "AppName": "TestApp",
        },
    }

    err := service.SendTemplate(email)
    if err != nil {
        t.Fatalf("SendTemplate failed: %v", err)
    }

    if len(mockSender.SentEmails) != 1 {
        t.Fatalf("Expected 1 sent email, got %d", len(mockSender.SentEmails))
    }

    sent := mockSender.SentEmails[0]

    // Verify template was rendered
    if !strings.Contains(sent.Body, "John") {
        t.Error("Email body missing user name")
    }
    if !strings.Contains(sent.Body, "TestApp") {
        t.Error("Email body missing app name")
    }
}

func TestAttachments_EndToEnd(t *testing.T) {
    service, mockSender := mail.TestService(t)

    pdfData := []byte("fake PDF content")

    email := mail.Email{
        To:      []string{"user@example.com"},
        Subject: "Invoice",
        Body:    "<h1>Your invoice is attached</h1>",
        Attachments: []mail.Attachment{
            {
                Filename:    "invoice.pdf",
                ContentType: "application/pdf",
                Data:        pdfData,
            },
        },
    }

    err := service.Send(email)
    if err != nil {
        t.Fatalf("Send failed: %v", err)
    }

    sent := mockSender.SentEmails[0]
    if len(sent.Attachments) != 1 {
        t.Errorf("Expected 1 attachment, got %d", len(sent.Attachments))
    }

    att := sent.Attachments[0]
    if att.Filename != "invoice.pdf" {
        t.Errorf("Got filename %q, want %q", att.Filename, "invoice.pdf")
    }
}
```

## Email Preview Endpoint

### Implementation

**File: `cmd/web/handlers/email_preview.go`**

```go
package handlers

import (
    "net/http"
    "time"

    "github.com/labstack/echo/v4"
    "your-project/pkg/mail"
)

// EmailPreviewHandler renders email templates for preview
func EmailPreviewHandler(c echo.Context) error {
    templateName := c.Param("template")

    mailService := c.Get("mail").(*mail.Service)

    // Sample data for preview
    sampleData := getSampleData(templateName)

    // Render template
    html, err := mailService.RenderTemplate(templateName, sampleData)
    if err != nil {
        return c.JSON(http.StatusBadRequest, map[string]string{
            "error": err.Error(),
        })
    }

    // Return rendered HTML
    return c.HTML(http.StatusOK, html)
}

// getSampleData returns sample data for each template
func getSampleData(templateName string) map[string]interface{} {
    samples := map[string]map[string]interface{}{
        "welcome": {
            "Name":    "John Doe",
            "AppName": "My Application",
            "LoginURL": "https://example.com/login",
        },
        "password_reset": {
            "Name":      "John Doe",
            "Code":      "123456",
            "ExpiresAt": time.Now().Add(30 * time.Minute),
        },
        "invoice": {
            "InvoiceNumber": "INV-2024-001",
            "Amount":        "$99.99",
            "DueDate":       time.Now().Add(7 * 24 * time.Hour),
            "CustomerName":  "John Doe",
        },
    }

    if data, ok := samples[templateName]; ok {
        return data
    }

    // Default sample data
    return map[string]interface{}{
        "Name":      "Sample User",
        "Timestamp": time.Now(),
    }
}

// ListTemplatesHandler returns all available templates
func ListTemplatesHandler(c echo.Context) error {
    mailService := c.Get("mail").(*mail.Service)

    templates := mailService.ListTemplates()

    return c.JSON(http.StatusOK, map[string]interface{}{
        "templates": templates,
    })
}
```

### Route Setup

```go
// In routes.go
e.GET("/api/email-preview/:template", handlers.EmailPreviewHandler)
e.GET("/api/email-templates", handlers.ListTemplatesHandler)
```

### Usage

```bash
# Preview welcome email
curl http://localhost:8080/api/email-preview/welcome

# List all templates
curl http://localhost:8080/api/email-templates
```

## Mock Senders

### Mock Implementation

**File: `pkg/mail/mock_sender.go`**

```go
package mail

import (
    "fmt"
    "sync"
)

// MockSender captures emails for testing
type MockSender struct {
    mu sync.Mutex

    SentEmails    []Email
    ShouldFail    bool
    FailureError  error
    SendDelay     time.Duration
}

// NewMockSender creates a mock sender
func NewMockSender() *MockSender {
    return &MockSender{
        SentEmails: make([]Email, 0),
    }
}

// Send captures email instead of sending
func (m *MockSender) Send(email Email) (string, error) {
    m.mu.Lock()
    defer m.mu.Unlock()

    if m.SendDelay > 0 {
        time.Sleep(m.SendDelay)
    }

    if m.ShouldFail {
        if m.FailureError != nil {
            return "", m.FailureError
        }
        return "", fmt.Errorf("mock send failure")
    }

    m.SentEmails = append(m.SentEmails, email)

    messageID := fmt.Sprintf("mock-%d", len(m.SentEmails))
    return messageID, nil
}

// SendBatch captures batch
func (m *MockSender) SendBatch(emails []Email) ([]EmailResult, error) {
    results := make([]EmailResult, len(emails))

    for i, email := range emails {
        msgID, err := m.Send(email)
        results[i] = EmailResult{
            Success:   err == nil,
            MessageID: msgID,
            Error:     err,
            SentAt:    time.Now(),
        }
    }

    return results, nil
}

// Validate always succeeds for mock
func (m *MockSender) Validate() error {
    return nil
}

// Reset clears captured emails
func (m *MockSender) Reset() {
    m.mu.Lock()
    defer m.mu.Unlock()
    m.SentEmails = make([]Email, 0)
}

// GetSent returns all captured emails (thread-safe)
func (m *MockSender) GetSent() []Email {
    m.mu.Lock()
    defer m.mu.Unlock()

    copy := make([]Email, len(m.SentEmails))
    copy(copy, m.SentEmails)
    return copy
}

// AssertEmailSent checks if email matching criteria was sent
func (m *MockSender) AssertEmailSent(t *testing.T, to, subject string) {
    t.Helper()

    m.mu.Lock()
    defer m.mu.Unlock()

    for _, email := range m.SentEmails {
        if contains(email.To, to) && email.Subject == subject {
            return // Found it
        }
    }

    t.Errorf("No email sent to %s with subject %s", to, subject)
}

func contains(slice []string, item string) bool {
    for _, s := range slice {
        if s == item {
            return true
        }
    }
    return false
}
```

## Testing Checklist

### Before Deployment

- [ ] All template functions tested with edge cases
- [ ] XSS protection verified (script tags escaped)
- [ ] Rate limiting tested (per-user and global)
- [ ] Template cache hit/miss behavior verified
- [ ] Email validation rejects invalid addresses
- [ ] Attachments tested (size limits, MIME types)
- [ ] Mock sender captures all email properties
- [ ] Preview endpoint works for all templates
- [ ] Integration tests pass with real SMTP (dev)
- [ ] Metrics collection verified
- [ ] Dead letter queue tested
- [ ] Error scenarios handled gracefully
- [ ] Concurrent sending tested (race detector)
- [ ] Memory leaks checked (long-running tests)
- [ ] Email client compatibility tested (Gmail, Outlook)

### Manual Testing

```bash
# Run tests with race detector
go test -race ./pkg/mail/...

# Run with coverage
go test -cover ./pkg/mail/...

# Run integration tests
go test -tags=integration ./pkg/mail/...

# Benchmark template rendering
go test -bench=BenchmarkRender ./pkg/mail/...
```

### Email Client Testing

Test rendered emails in:
- Gmail (desktop + mobile)
- Outlook (desktop + mobile)
- Apple Mail (desktop + mobile)
- Yahoo Mail
- Thunderbird

Use tools like:
- [Litmus](https://litmus.com) - Email testing platform
- [Email on Acid](https://www.emailonacid.com) - Email preview
- [MailTrap](https://mailtrap.io) - Email sandbox

## Next Steps

Continue to **[Integration Guides](08-integration-guides.md)** for adding to existing projects.
{% endraw %}
