---
title: "Security & Rate Limiting"
parent: "Email System Reference"
grand_parent: "Email"
nav_order: 5
redirect_from:
  - /email-system-reference/guides/05-security-and-rate-limiting.html
---

{% raw %}
# Security & Rate Limiting

Protect your email system from abuse, injection attacks, and email floods with production-tested security patterns.

## Table of Contents

1. [Template Injection Prevention](#template-injection-prevention)
2. [Rate Limiting](#rate-limiting)
3. [Input Validation](#input-validation)
4. [Alert System](#alert-system)
5. [Security Best Practices](#security-best-practices)

## Template Injection Prevention

### The Problem

```go
// ❌ DANGEROUS - Vulnerable to XSS
userInput := `<script>alert('XSS')</script>`
body := "<h1>" + userInput + "</h1>"
mailService.Send(mail.Email{Body: body})
```

### The Solution

**Always use templates with auto-escaping:**

```go
// ✅ SAFE - Template auto-escapes
tmpl.Execute(buf, map[string]string{
    "UserInput": `<script>alert('XSS')</script>`,
})
// Output: &lt;script&gt;alert('XSS')&lt;/script&gt;
```

### Safe HTML Function

Only use `safeHTML` for trusted, sanitized content:

```go
// pkg/mail/sanitize.go
package mail

import (
    "regexp"
    "strings"
)

var (
    scriptRegex = regexp.MustCompile(`<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>`)
    iframeRegex = regexp.MustCompile(`<iframe\b[^<]*(?:(?!<\/iframe>)<[^<]*)*<\/iframe>`)
    onEventRegex = regexp.MustCompile(`on\w+\s*=`)
)

// SanitizeHTML removes dangerous HTML elements
func SanitizeHTML(html string) string {
    // Remove scripts
    html = scriptRegex.ReplaceAllString(html, "")

    // Remove iframes
    html = iframeRegex.ReplaceAllString(html, "")

    // Remove inline event handlers
    html = onEventRegex.ReplaceAllString(html, "")

    // Remove javascript: URLs
    html = strings.ReplaceAll(html, "javascript:", "")

    return html
}

// AllowedTags for rich text content
var AllowedTags = []string{
    "p", "br", "strong", "em", "u", "a", "ul", "ol", "li",
    "h1", "h2", "h3", "h4", "h5", "h6",
    "blockquote", "code", "pre",
}

// StripToAllowedTags removes all but allowed tags
func StripToAllowedTags(html string) string {
    // Implementation using bluemonday or similar library
    // For production, use: github.com/microcosm-cc/bluemonday
    p := bluemonday.NewPolicy()
    p.AllowElements(AllowedTags...)
    return p.Sanitize(html)
}
```

### Usage in Templates

```html
<!-- ✅ Auto-escaped by default -->
<p>{{.UserProvidedText}}</p>

<!-- ✅ Sanitized then marked safe -->
<div>{{safeHTML (sanitize .RichTextContent)}}</div>

<!-- ❌ NEVER do this with user input -->
<div>{{safeHTML .UnsanitizedUserInput}}</div>
```

## Rate Limiting

### Per-User Rate Limiting

**File: `pkg/mail/ratelimit.go`**

```go
package mail

import (
    "fmt"
    "sync"
    "time"
)

// RateLimiter prevents email floods
type RateLimiter struct {
    mu sync.RWMutex

    // Per-user limits
    userLimits map[string]*userLimit

    // Global limits
    maxPerUser   int
    maxPerHour   int
    window       time.Duration

    // Cleanup
    cleanupInterval time.Duration
}

type userLimit struct {
    count     int
    firstSent time.Time
    lastSent  time.Time
}

// NewRateLimiter creates a rate limiter
func NewRateLimiter(maxPerUser, maxPerHour int, window time.Duration) *RateLimiter {
    rl := &RateLimiter{
        userLimits:      make(map[string]*userLimit),
        maxPerUser:      maxPerUser,
        maxPerHour:      maxPerHour,
        window:          window,
        cleanupInterval: 10 * time.Minute,
    }

    // Start cleanup goroutine
    go rl.cleanup()

    return rl
}

// Allow checks if email can be sent to user
func (rl *RateLimiter) Allow(userID string) error {
    rl.mu.Lock()
    defer rl.mu.Unlock()

    now := time.Now()

    limit, exists := rl.userLimits[userID]
    if !exists {
        // First email to this user
        rl.userLimits[userID] = &userLimit{
            count:     1,
            firstSent: now,
            lastSent:  now,
        }
        return nil
    }

    // Check if window expired (reset counter)
    if now.Sub(limit.firstSent) > rl.window {
        limit.count = 1
        limit.firstSent = now
        limit.lastSent = now
        return nil
    }

    // Check if exceeded limit
    if limit.count >= rl.maxPerUser {
        return fmt.Errorf("rate limit exceeded: %d emails in %v",
            limit.count,
            rl.window)
    }

    // Allow and increment
    limit.count++
    limit.lastSent = now

    return nil
}

// cleanup removes old entries
func (rl *RateLimiter) cleanup() {
    ticker := time.NewTicker(rl.cleanupInterval)
    defer ticker.Stop()

    for range ticker.C {
        rl.mu.Lock()

        now := time.Now()
        for userID, limit := range rl.userLimits {
            if now.Sub(limit.lastSent) > rl.window*2 {
                delete(rl.userLimits, userID)
            }
        }

        rl.mu.Unlock()
    }
}

// Stats returns current rate limit stats
func (rl *RateLimiter) Stats() map[string]interface{} {
    rl.mu.RLock()
    defer rl.mu.RUnlock()

    return map[string]interface{}{
        "tracked_users": len(rl.userLimits),
        "max_per_user":  rl.maxPerUser,
        "window":        rl.window.String(),
    }
}
```

### Usage in Service

```go
// Add to Service struct
type Service struct {
    rateLimiter *RateLimiter
    // ... other fields
}

// Initialize with rate limiting
mailService := mail.NewService(config, logger)
mailService.rateLimiter = mail.NewRateLimiter(
    10,              // Max 10 emails per user
    1000,            // Max 1000 total per hour
    1 * time.Hour,   // Within 1 hour window
)

// Check before sending
func (s *Service) Send(email Email) error {
    // Extract user ID from email
    userID := extractUserID(email.To[0])

    // Check rate limit
    if err := s.rateLimiter.Allow(userID); err != nil {
        s.logger.Printf("Rate limit hit for user %s: %v", userID, err)
        return err
    }

    // Proceed with sending
    return s.sendInternal(email)
}
```

## Input Validation

**File: `pkg/mail/validation.go`**

```go
package mail

import (
    "fmt"
    "net/mail"
    "strings"
)

// ValidateEmail validates email format
func ValidateEmail(email string) error {
    if email == "" {
        return fmt.Errorf("email cannot be empty")
    }

    addr, err := mail.ParseAddress(email)
    if err != nil {
        return fmt.Errorf("invalid email format: %w", err)
    }

    // Additional checks
    if !strings.Contains(addr.Address, "@") {
        return fmt.Errorf("email must contain @")
    }

    parts := strings.Split(addr.Address, "@")
    if len(parts) != 2 {
        return fmt.Errorf("invalid email structure")
    }

    // Check domain
    domain := parts[1]
    if domain == "" || !strings.Contains(domain, ".") {
        return fmt.Errorf("invalid email domain")
    }

    return nil
}

// ValidateEmailList validates multiple emails
func ValidateEmailList(emails []string) error {
    if len(emails) == 0 {
        return fmt.Errorf("recipient list cannot be empty")
    }

    for _, email := range emails {
        if err := ValidateEmail(email); err != nil {
            return fmt.Errorf("invalid recipient %s: %w", email, err)
        }
    }

    return nil
}

// ValidateSubject checks email subject
func ValidateSubject(subject string) error {
    if subject == "" {
        return fmt.Errorf("subject cannot be empty")
    }

    if len(subject) > 200 {
        return fmt.Errorf("subject too long (max 200 chars)")
    }

    // Check for suspicious patterns
    suspicious := []string{
        "[SPAM]",
        "viagra",
        "casino",
        "winner",
    }

    lowerSubject := strings.ToLower(subject)
    for _, word := range suspicious {
        if strings.Contains(lowerSubject, word) {
            return fmt.Errorf("subject contains suspicious content: %s", word)
        }
    }

    return nil
}

// Validate performs complete email validation
func (s *Service) Validate(email Email) error {
    // Validate recipients
    if err := ValidateEmailList(email.To); err != nil {
        return fmt.Errorf("invalid To addresses: %w", err)
    }

    if len(email.Cc) > 0 {
        if err := ValidateEmailList(email.Cc); err != nil {
            return fmt.Errorf("invalid Cc addresses: %w", err)
        }
    }

    if len(email.Bcc) > 0 {
        if err := ValidateEmailList(email.Bcc); err != nil {
            return fmt.Errorf("invalid Bcc addresses: %w", err)
        }
    }

    // Validate subject
    if err := ValidateSubject(email.Subject); err != nil {
        return err
    }

    // Validate body
    if email.Body == "" {
        return fmt.Errorf("email body cannot be empty")
    }

    if len(email.Body) > 10*1024*1024 { // 10MB
        return fmt.Errorf("email body too large")
    }

    return nil
}
```

## Alert System

### Dev Team Alerts with Rate Limiting

**File: `pkg/mail/alerts.go`**

```go
package mail

import (
    "fmt"
    "sync"
    "time"
)

// AlertType categorizes alerts
type AlertType string

const (
    AlertTypeCritical     AlertType = "CRITICAL"
    AlertTypeWarning      AlertType = "WARNING"
    AlertTypeInfo         AlertType = "INFO"
    AlertTypeDataIntegrity AlertType = "DATA_INTEGRITY"
)

// AlertConfig configures alert system
type AlertConfig struct {
    DevEmail []string
    Cooldown time.Duration
    Enabled  bool
}

// Alerter sends dev team alerts with rate limiting
type Alerter struct {
    service      *Service
    config       AlertConfig
    lastSent     map[AlertType]time.Time
    mu           sync.RWMutex
}

// NewAlerter creates alert system
func NewAlerter(service *Service, config AlertConfig) *Alerter {
    return &Alerter{
        service:  service,
        config:   config,
        lastSent: make(map[AlertType]time.Time),
    }
}

// Send sends dev team alert with rate limiting
func (a *Alerter) Send(alert Alert) error {
    if !a.config.Enabled {
        return nil
    }

    // Check rate limit
    if !a.canSend(alert.Type) {
        return fmt.Errorf("alert rate limited: %s", alert.Type)
    }

    // Render alert email
    htmlBody, err := a.service.RenderTemplate("dev_alert", map[string]interface{}{
        "AlertType":   alert.Type,
        "Message":     alert.Message,
        "Metadata":    alert.Metadata,
        "Timestamp":   time.Now(),
        "Environment": a.config.Environment,
    })

    if err != nil {
        return err
    }

    // Send to dev team
    err = a.service.Send(Email{
        To:      a.config.DevEmail,
        Subject: fmt.Sprintf("[%s] Dev Alert: %s", alert.Type, alert.Message),
        Body:    htmlBody,
    })

    if err == nil {
        a.recordSent(alert.Type)
    }

    return err
}

// canSend checks if alert type can be sent (rate limiting)
func (a *Alerter) canSend(alertType AlertType) bool {
    a.mu.RLock()
    defer a.mu.RUnlock()

    lastSent, exists := a.lastSent[alertType]
    if !exists {
        return true
    }

    return time.Since(lastSent) >= a.config.Cooldown
}

// recordSent records alert send time
func (a *Alerter) recordSent(alertType AlertType) {
    a.mu.Lock()
    defer a.mu.Unlock()
    a.lastSent[alertType] = time.Now()
}

// Alert represents a dev team alert
type Alert struct {
    Type     AlertType
    Message  string
    Metadata map[string]interface{}
}
```

### Usage

```go
// Initialize alerter
alerter := mail.NewAlerter(mailService, mail.AlertConfig{
    DevEmail: []string{"dev@example.com"},
    Cooldown: 1 * time.Hour,
    Enabled:  true,
})

// Send critical alert
alerter.Send(mail.Alert{
    Type:    mail.AlertTypeCritical,
    Message: "Database connection pool exhausted",
    Metadata: map[string]interface{}{
        "active_connections": 100,
        "max_connections":    100,
        "wait_count":         50,
    },
})
```

## Security Best Practices

### 1. Credential Management

```go
// ✅ Load from environment
config := &EmailConfig{
    SMTPPassword: os.Getenv("EMAIL_PASSWORD"),
    AWSSecretKey: os.Getenv("AWS_SECRET_KEY"),
}

// ❌ NEVER hardcode
config := &EmailConfig{
    SMTPPassword: "hardcoded-password", // DON'T DO THIS
}
```

### 2. TLS/SSL Configuration

```go
// Force TLS for SMTP
tlsConfig := &tls.Config{
    ServerName: cfg.SMTPHost,
    MinVersion: tls.VersionTLS12,
    // In production, verify certificates
    InsecureSkipVerify: false,
}

// Start TLS
if err := client.StartTLS(tlsConfig); err != nil {
    return fmt.Errorf("TLS failed: %w", err)
}
```

### 3. SPF, DKIM, DMARC

Configure DNS records for email authentication:

```dns
; SPF: Allow sending from specific servers
example.com. IN TXT "v=spf1 include:_spf.google.com ~all"

; DKIM: Sign emails cryptographically
default._domainkey.example.com. IN TXT "v=DKIM1; k=rsa; p=MIG..."

; DMARC: Policy for failed authentication
_dmarc.example.com. IN TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com"
```

### 4. Unsubscribe Links

```html
<!-- Include unsubscribe for marketing emails -->
<p style="font-size: 12px; color: #666;">
    Don't want these emails?
    <a href="{{.UnsubscribeURL}}">Unsubscribe</a>
</p>

<!-- List-Unsubscribe header (RFC 2369) -->
```

```go
headers["List-Unsubscribe"] = fmt.Sprintf("<%s>", unsubscribeURL)
headers["List-Unsubscribe-Post"] = "List-Unsubscribe=One-Click"
```

### 5. Logging & Auditing

```go
// Log all email activity
type EmailLog struct {
    Timestamp   time.Time
    Recipient   string
    Subject     string
    MessageID   string
    Status      string
    Error       string
}

// Store in database for compliance
func (s *Service) logEmail(email Email, result EmailResult) {
    log := EmailLog{
        Timestamp: time.Now(),
        Recipient: strings.Join(email.To, ","),
        Subject:   email.Subject,
        MessageID: result.MessageID,
        Status:    getStatus(result),
        Error:     getErrorString(result.Error),
    }

    s.auditLogger.Log(log)
}
```

## Next Steps

Continue to **[Production Deployment](06-production-deployment.md)** for production best practices.
{% endraw %}
