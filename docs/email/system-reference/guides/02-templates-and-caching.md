---
title: "Templates & Caching"
parent: "Email System Reference"
grand_parent: "Email"
nav_order: 2
redirect_from:
  - /email-system-reference/guides/02-templates-and-caching.html
---

{% raw %}
# Templates & Caching - Complete Guide

Learn how to create HTML email templates with custom functions, embed them at compile-time, and cache rendered output for performance.

## Table of Contents

1. [Template System Overview](#template-system-overview)
2. [Compile-Time Embedding](#compile-time-embedding)
3. [Runtime Caching](#runtime-caching)
4. [Custom Template Functions](#custom-template-functions)
5. [Template Best Practices](#template-best-practices)

## Template System Overview

The template system uses Go's `html/template` package with two layers of caching:

```
Template Request
      ↓
[Check Runtime Cache]
      ↓
   Cache Hit? → Return Cached HTML
      ↓ No
[Load from Embedded FS]
      ↓
[Render with Data]
      ↓
[Store in Runtime Cache]
      ↓
Return Rendered HTML
```

## Compile-Time Embedding

### Implementation

**File: `pkg/mail/templates.go`**

```go
package mail

import (
    "bytes"
    "embed"
    "fmt"
    "html/template"
    "strings"
    "time"
)

//go:embed templates/*.html
var templatesFS embed.FS

//go:embed assets/*
var assetsFS embed.FS

// TemplateManager handles template loading and rendering
type TemplateManager struct {
    templates map[string]*template.Template
    funcMap   template.FuncMap
}

// NewTemplateManager creates and initializes template manager
func NewTemplateManager() (*TemplateManager, error) {
    tm := &TemplateManager{
        templates: make(map[string]*template.Template),
        funcMap:   makeTemplateFuncs(),
    }

    // Load all templates at startup
    if err := tm.loadTemplates(); err != nil {
        return nil, err
    }

    return tm, nil
}

// loadTemplates loads all .html files from embedded FS
func (tm *TemplateManager) loadTemplates() error {
    entries, err := templatesFS.ReadDir("templates")
    if err != nil {
        return fmt.Errorf("failed to read templates directory: %w", err)
    }

    for _, entry := range entries {
        if entry.IsDir() || !strings.HasSuffix(entry.Name(), ".html") {
            continue
        }

        name := strings.TrimSuffix(entry.Name(), ".html")

        tmpl := template.New(entry.Name()).Funcs(tm.funcMap)
        tmpl, err = tmpl.ParseFS(templatesFS, "templates/"+entry.Name())
        if err != nil {
            return fmt.Errorf("failed to parse template %s: %w", name, err)
        }

        tm.templates[name] = tmpl
    }

    return nil
}

// Render renders a template with given data
func (tm *TemplateManager) Render(templateName string, data interface{}) (string, error) {
    tmpl, exists := tm.templates[templateName]
    if !exists {
        return "", fmt.Errorf("template not found: %s", templateName)
    }

    var buf bytes.Buffer
    if err := tmpl.Execute(&buf, data); err != nil {
        return "", fmt.Errorf("template execution failed: %w", err)
    }

    return buf.String(), nil
}

// List returns all available template names
func (tm *TemplateManager) List() []string {
    names := make([]string, 0, len(tm.templates))
    for name := range tm.templates {
        names = append(names, name)
    }
    return names
}

// Reload reloads all templates (useful for development)
func (tm *TemplateManager) Reload() error {
    tm.templates = make(map[string]*template.Template)
    return tm.loadTemplates()
}
```

### Benefits of Embedding

✅ **Single Binary**: Templates bundled into executable
✅ **No File I/O**: Zero disk reads in production
✅ **Version Control**: Templates change with code releases
✅ **Fast Startup**: Templates parsed once at compile time
✅ **Deployment Simplicity**: No separate template directory to manage

## Runtime Caching

### Implementation

**File: `pkg/mail/cache.go`**

```go
package mail

import (
    "crypto/sha256"
    "encoding/json"
    "fmt"
    "sync"
    "time"
)

// CacheEntry stores rendered template with expiration
type CacheEntry struct {
    Content   string
    CreatedAt time.Time
    ExpiresAt time.Time
}

// TemplateCache caches rendered email HTML
type TemplateCache struct {
    mu      sync.RWMutex
    cache   map[string]*CacheEntry
    ttl     time.Duration
    maxSize int
}

// NewTemplateCache creates a new template cache
func NewTemplateCache(ttl time.Duration) *TemplateCache {
    cache := &TemplateCache{
        cache:   make(map[string]*CacheEntry),
        ttl:     ttl,
        maxSize: 1000, // Max 1000 cached templates
    }

    // Start cleanup goroutine
    go cache.cleanup()

    return cache
}

// GenerateKey creates a cache key from template name and data
func (tc *TemplateCache) GenerateKey(templateName string, data interface{}) string {
    // Serialize data to JSON for consistent hashing
    dataJSON, err := json.Marshal(data)
    if err != nil {
        // If data can't be marshaled, make key unique to prevent caching
        return fmt.Sprintf("%s:%d", templateName, time.Now().UnixNano())
    }

    // Generate hash of template name + data
    hash := sha256.Sum256(append([]byte(templateName), dataJSON...))
    return fmt.Sprintf("%x", hash[:16]) // Use first 16 bytes for key
}

// Get retrieves cached content if exists and not expired
func (tc *TemplateCache) Get(key string) (string, bool) {
    tc.mu.RLock()
    defer tc.mu.RUnlock()

    entry, exists := tc.cache[key]
    if !exists {
        return "", false
    }

    // Check expiration
    if time.Now().After(entry.ExpiresAt) {
        return "", false
    }

    return entry.Content, true
}

// Set stores rendered content in cache
func (tc *TemplateCache) Set(key, content string) {
    tc.mu.Lock()
    defer tc.mu.Unlock()

    // Check size limit
    if len(tc.cache) >= tc.maxSize {
        // Evict oldest entry
        tc.evictOldest()
    }

    tc.cache[key] = &CacheEntry{
        Content:   content,
        CreatedAt: time.Now(),
        ExpiresAt: time.Now().Add(tc.ttl),
    }
}

// Clear removes all cached entries
func (tc *TemplateCache) Clear() {
    tc.mu.Lock()
    defer tc.mu.Unlock()
    tc.cache = make(map[string]*CacheEntry)
}

// Size returns number of cached entries
func (tc *TemplateCache) Size() int {
    tc.mu.RLock()
    defer tc.mu.RUnlock()
    return len(tc.cache)
}

// Stats returns cache statistics
func (tc *TemplateCache) Stats() map[string]interface{} {
    tc.mu.RLock()
    defer tc.mu.RUnlock()

    return map[string]interface{}{
        "size":     len(tc.cache),
        "max_size": tc.maxSize,
        "ttl":      tc.ttl.String(),
    }
}

// evictOldest removes the oldest cache entry
func (tc *TemplateCache) evictOldest() {
    var oldestKey string
    var oldestTime time.Time

    for key, entry := range tc.cache {
        if oldestKey == "" || entry.CreatedAt.Before(oldestTime) {
            oldestKey = key
            oldestTime = entry.CreatedAt
        }
    }

    if oldestKey != "" {
        delete(tc.cache, oldestKey)
    }
}

// cleanup runs periodically to remove expired entries
func (tc *TemplateCache) cleanup() {
    ticker := time.NewTicker(5 * time.Minute)
    defer ticker.Stop()

    for range ticker.C {
        tc.mu.Lock()

        now := time.Now()
        for key, entry := range tc.cache {
            if now.After(entry.ExpiresAt) {
                delete(tc.cache, key)
            }
        }

        tc.mu.Unlock()
    }
}
```

### Cache Strategy Decision Tree

```
Is template data dynamic?
├─ No (e.g., static welcome emails)
│  └─ Cache Key: Template name only
│     └─ TTL: Long (1 hour+)
│
└─ Yes (e.g., user-specific data)
    ├─ Is data frequently reused?
    │  ├─ Yes (e.g., milestone emails)
    │  │  └─ Cache Key: Template + data hash
    │  │     └─ TTL: Medium (10-30 min)
    │  │
    │  └─ No (e.g., password reset codes)
    │     └─ Don't cache
    │        └─ Render every time
```

## Custom Template Functions

### Implementation

**File: `pkg/mail/template_funcs.go`**

```go
package mail

import (
    "fmt"
    "html/template"
    "strings"
    "time"
)

// makeTemplateFuncs creates the function map for templates
func makeTemplateFuncs() template.FuncMap {
    return template.FuncMap{
        // Safe HTML rendering
        "safeHTML": safeHTML,

        // Date formatting
        "formatDate":     formatDate,
        "formatLongDate": formatLongDate,
        "formatTime":     formatTime,
        "timeAgo":        timeAgo,

        // String manipulation
        "upper":     strings.ToUpper,
        "lower":     strings.ToLower,
        "title":     strings.Title,
        "truncate":  truncate,

        // Utility functions
        "odd":     odd,
        "even":    even,
        "add":     add,
        "sub":     sub,
        "mult":    mult,
        "div":     div,
        "default": defaultValue,

        // URL helpers
        "urlEncode": template.URLQueryEscaper,
    }
}

// safeHTML marks string as safe HTML (use carefully!)
func safeHTML(s string) template.HTML {
    return template.HTML(s)
}

// formatDate formats a date with custom layout
func formatDate(t time.Time, layout string) string {
    return t.Format(layout)
}

// formatLongDate returns date in long format
func formatLongDate(t time.Time) string {
    return t.Format("Monday, January 2, 2006")
}

// formatTime returns time in 12-hour format
func formatTime(t time.Time) string {
    return t.Format("3:04 PM")
}

// timeAgo returns human-readable time difference
func timeAgo(t time.Time) string {
    duration := time.Since(t)

    switch {
    case duration < time.Minute:
        return "just now"
    case duration < time.Hour:
        mins := int(duration.Minutes())
        if mins == 1 {
            return "1 minute ago"
        }
        return fmt.Sprintf("%d minutes ago", mins)
    case duration < 24*time.Hour:
        hours := int(duration.Hours())
        if hours == 1 {
            return "1 hour ago"
        }
        return fmt.Sprintf("%d hours ago", hours)
    default:
        days := int(duration.Hours() / 24)
        if days == 1 {
            return "1 day ago"
        }
        return fmt.Sprintf("%d days ago", days)
    }
}

// truncate truncates string to max length
func truncate(s string, maxLen int) string {
    if len(s) <= maxLen {
        return s
    }
    return s[:maxLen] + "..."
}

// odd returns true if number is odd
func odd(n int) bool {
    return n%2 != 0
}

// even returns true if number is even
func even(n int) bool {
    return n%2 == 0
}

// Mathematical functions
func add(a, b int) int      { return a + b }
func sub(a, b int) int      { return a - b }
func mult(a, b int) int     { return a * b }
func div(a, b int) int      {
    if b == 0 {
        return 0
    }
    return a / b
}

// defaultValue returns default if value is zero/empty
func defaultValue(value, defaultVal interface{}) interface{} {
    if value == nil || value == "" || value == 0 {
        return defaultVal
    }
    return value
}
```

### Using Custom Functions in Templates

**Example: `templates/welcome.html`**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>{{.Subject}}</title>
</head>
<body>
    <h1>{{.AppName | upper}}</h1>

    <p>Hello {{.Name | title}},</p>

    <!-- Date formatting -->
    <p>Account created: {{formatLongDate .CreatedAt}}</p>
    <p>Welcome on {{formatDate .CreatedAt "Jan 2, 2006"}}</p>

    <!-- Conditional rendering -->
    {{if .IsPremium}}
        <div class="badge">PREMIUM USER</div>
    {{else}}
        <div class="badge">FREE USER</div>
    {{end}}

    <!-- Safe HTML rendering -->
    <div class="content">
        {{safeHTML .MessageHTML}}
    </div>

    <!-- Default values -->
    <p>Referral Code: {{default .ReferralCode "Not Available"}}</p>

    <!-- Math operations -->
    <p>Your trial expires in {{sub 30 .DaysUsed}} days</p>
</body>
</html>
```

## Template Best Practices

### 1. Responsive Design

Use mobile-first CSS with media queries:

```html
<style>
    .container {
        max-width: 600px;
        margin: 0 auto;
        padding: 20px;
    }

    @media (max-width: 600px) {
        .container {
            padding: 10px;
        }

        h1 {
            font-size: 24px !important;
        }
    }
</style>
```

### 2. Email Client Compatibility

```html
<!-- Use tables for layout (better email client support) -->
<table width="100%" cellpadding="0" cellspacing="0">
    <tr>
        <td align="center">
            <table width="600" cellpadding="0" cellspacing="0">
                <tr>
                    <td>
                        <!-- Content here -->
                    </td>
                </tr>
            </table>
        </td>
    </tr>
</table>

<!-- Inline CSS (many clients strip <style> tags) -->
<h1 style="color: #333; font-size: 28px; margin: 0;">Title</h1>

<!-- Avoid JavaScript (stripped by all major clients) -->
```

### 3. Template Inheritance

Create a base layout template:

**File: `templates/base.html`**

```html
{{define "base"}}
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{.Subject}}</title>
    {{template "styles" .}}
</head>
<body>
    {{template "header" .}}
    {{template "content" .}}
    {{template "footer" .}}
</body>
</html>
{{end}}
```

Extend it in specific templates:

**File: `templates/welcome.html`**

```html
{{template "base" .}}

{{define "content"}}
<div class="content">
    <h1>Welcome, {{.Name}}!</h1>
    <p>Thank you for joining {{.AppName}}.</p>
</div>
{{end}}
```

### 4. Security - Preventing Injection

```go
// NEVER do this - vulnerable to XSS
body := "<h1>" + userInput + "</h1>"

// ALWAYS use templates - auto-escapes by default
tmpl.Execute(buf, map[string]string{
    "UserInput": userInput, // Automatically escaped
})

// Use safeHTML ONLY for trusted content
{{safeHTML .TrustedHTMLFromDatabase}}

// User input is automatically escaped
{{.UserProvidedText}}
```

### 5. Performance Optimization

```go
// Preload commonly used data
type TemplateData struct {
    AppName    string // Constant - good for caching
    AppLogoURL string // Constant - good for caching
    UserName   string // Variable - affects cache key
    UserEmail  string // Variable - affects cache key
}

// Minimize data in cache key
func (s *Service) SendWelcome(user User) error {
    // Only cache on username (not email)
    // Reduces cache key cardinality
    cacheKey := fmt.Sprintf("welcome:%s", user.Name)

    // ...
}
```

## Example: Complete Template

**File: `templates/password_reset.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Password Reset - {{.AppName}}</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f5f5f5;
            margin: 0;
            padding: 0;
        }
        .container {
            max-width: 600px;
            margin: 20px auto;
            background: #ffffff;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px 20px;
            text-align: center;
        }
        .content {
            padding: 30px 20px;
        }
        .code-box {
            background: #f0f4ff;
            border: 2px solid #667eea;
            border-radius: 8px;
            padding: 20px;
            text-align: center;
            margin: 20px 0;
        }
        .code {
            font-size: 32px;
            font-weight: bold;
            letter-spacing: 5px;
            color: #667eea;
        }
        .footer {
            background: #f8f9fa;
            padding: 20px;
            text-align: center;
            font-size: 14px;
            color: #666;
        }
        @media (max-width: 600px) {
            .container {
                margin: 0;
                border-radius: 0;
            }
            .code {
                font-size: 24px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>Password Reset</h1>
        </div>

        <div class="content">
            <p>Hello {{.Name}},</p>

            <p>We received a request to reset your password. Use the code below:</p>

            <div class="code-box">
                <div class="code">{{.Code}}</div>
                <p>Enter this code in the app</p>
            </div>

            <p><strong>This code expires {{formatTime .ExpiresAt}}</strong></p>

            <p>If you didn't request this, you can safely ignore this email.</p>
        </div>

        <div class="footer">
            <p>© {{formatDate .SentAt "2006"}} {{.AppName}}. All rights reserved.</p>
            <p>This is an automated email. Please do not reply.</p>
        </div>
    </div>
</body>
</html>
```

## Next Steps

Continue to **[Sending Emails](03-sending-emails.md)** to implement the SMTP and API senders.
{% endraw %}
