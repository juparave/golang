---
title: "Email System Reference"
parent: "Email"
nav_order: 2
has_children: true
permalink: /email/system-reference/
redirect_from:
  - /email-system-reference/
  - /email-system-reference/README.html
---

# Email System Reference - Production-Ready Implementation

A comprehensive guide for implementing a robust, scalable email system in Go with template management, caching, rate limiting, and multi-provider support.

## Overview

This reference documentation is based on battle-tested patterns from production systems, providing everything you need to build a professional email infrastructure from scratch.

### Key Features

✅ **Template Management** - HTML templates with custom functions and compile-time embedding
✅ **Dual Caching** - Source template embedding + rendered output caching
✅ **Async Sending** - Channel-based non-blocking email dispatch
✅ **Multi-Provider** - SMTP and AWS SES support
✅ **Attachments** - Multipart MIME with CID and inline images
✅ **Rate Limiting** - Prevent email floods with smart throttling
✅ **Production-Ready** - Error handling, logging, monitoring, and testing
✅ **Security** - Template injection prevention, input validation, and sanitization

## Quick Start

### 1. Basic Setup (5 minutes)

```go
package main

import (
    "myapp/pkg/mail"
    "time"
)

func main() {
    // Initialize email configuration
    config := &mail.Config{
        SMTPHost:     "smtp.gmail.com",
        SMTPPort:     "587",
        SMTPUser:     "noreply@example.com",
        SMTPPassword: "your-app-password",
        FromAddress:  "noreply@example.com",
        FromName:     "My Application",
    }

    // Create mail service with 100-email buffer
    mailService := mail.NewService(config, 100)

    // Start background listener
    mailService.Start()

    // Send your first email
    err := mailService.Send(mail.Email{
        To:      []string{"user@example.com"},
        Subject: "Welcome!",
        Body:    "<h1>Hello World</h1><p>Your email system works!</p>",
    })

    if err != nil {
        log.Fatal(err)
    }
}
```

### 2. Template-Based Email (10 minutes)

```go
// Define your template context
type WelcomeEmail struct {
    Name     string
    AppName  string
    LoginURL string
}

// Send templated email
data := WelcomeEmail{
    Name:     "John Doe",
    AppName:  "MyApp",
    LoginURL: "https://myapp.com/login",
}

err := mailService.SendTemplate(mail.TemplateEmail{
    To:           []string{"user@example.com"},
    Subject:      "Welcome to MyApp!",
    TemplateName: "welcome",
    Data:         data,
})
```

### 3. Advanced Features (15 minutes)

```go
// Email with attachments
err := mailService.SendWithAttachment(mail.Email{
    To:      []string{"user@example.com"},
    Subject: "Your Invoice",
    Template: "invoice",
    Data:    invoiceData,
    Attachments: []mail.Attachment{
        {
            Filename:    "invoice.pdf",
            ContentType: "application/pdf",
            Data:        pdfBytes,
        },
    },
})

// Rate-limited system alerts
alerter := mail.NewAlerter(mailService, mail.AlertConfig{
    Cooldown: 1 * time.Hour, // Max 1 alert per hour per type
    DevEmail: "dev-team@example.com",
})

alerter.Send(mail.Alert{
    Type:    mail.AlertTypeCritical,
    Message: "Database connection failed",
    Metadata: map[string]interface{}{
        "error":     err.Error(),
        "timestamp": time.Now(),
    },
})
```

## Documentation Structure

### Core Implementation
- **[Setup & Architecture](guides/01-setup-and-architecture.md)** - Complete from-scratch walkthrough
- **[Templates & Caching](guides/02-templates-and-caching.md)** - HTML templates, custom functions, caching strategies
- **[Sending Emails](guides/03-sending-emails.md)** - Patterns for async sending, retries, error handling

### Advanced Features
- **[Attachments & Multipart](guides/04-attachments-and-multipart.md)** - Files, images, complex MIME structures
- **[Security & Rate Limiting](guides/05-security-and-rate-limiting.md)** - Preventing abuse, injection protection
- **[Production Deployment](guides/06-production-deployment.md)** - Monitoring, logging, deliverability

### Integration & Testing
- **[Testing Strategies](guides/07-testing-strategies.md)** - Unit tests, integration tests, preview endpoints
- **[Integration Guides](guides/08-integration-guides.md)** - Adding to existing projects, migration paths
- **[Provider Setup](guides/09-provider-setup.md)** - SMTP, AWS SES, switching providers

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      Application Layer                       │
│  (Handlers, Controllers, Business Logic)                    │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ mail.Send(email)
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                      Mail Service                            │
│  - Validation                                                │
│  - Template Rendering (with cache)                           │
│  - Channel Dispatch                                          │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ buffered channel (async)
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   Background Worker                          │
│  - Goroutine Listener                                        │
│  - SMTP/API Dispatch                                         │
│  - Error Handling & Retry                                    │
└────────────────────┬────────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        ▼                         ▼
┌───────────────┐         ┌───────────────┐
│  SMTP Server  │         │   AWS SES     │
│  (Fallback)   │         │  (Primary)    │
└───────────────┘         └───────────────┘
```

## Key Design Decisions

### 1. Channel-Based Architecture
- **Non-blocking**: Email sending never blocks request handlers
- **Buffered**: 100-email buffer prevents queue saturation
- **Graceful degradation**: Channel full = log error, continue serving

### 2. Dual Caching Strategy
- **Compile-time**: Embed templates in binary with `//go:embed`
- **Runtime**: Cache rendered HTML for frequently-sent emails
- **Cache invalidation**: Time-based + manual clearing

### 3. Template System
- **Standard library**: Go's `html/template` - no external dependencies
- **Custom functions**: Extend with `safeHTML`, `formatDate`, etc.
- **Type-safe**: Strongly-typed context structs prevent errors

### 4. Error Handling
- **Graceful failures**: Email errors logged, not panicked
- **Retry logic**: Exponential backoff for transient failures
- **Dead letter queue**: Failed emails stored for manual review

## Real-World Examples

This reference includes production-tested patterns for:

- **Transactional Emails**: Welcome, password reset, email verification
- **System Alerts**: Error notifications, anomaly detection, dev team alerts
- **Marketing Emails**: Newsletters, promotional campaigns (with unsubscribe)
- **Operational Emails**: Order confirmations, shipping updates, invoices
- **Re-engagement**: Milestone achievements, inactive user campaigns

## Prerequisites

- Go 1.21+ (uses generics and embed)
- Basic understanding of SMTP or email APIs
- Familiarity with Go templates (or willing to learn)

## What This Reference Covers

✅ Complete implementation from zero to production
✅ Template design and HTML email best practices
✅ Both SMTP and API provider integration
✅ Attachment handling (PDFs, images, etc.)
✅ Email deliverability (SPF, DKIM, reputation)
✅ Security and injection prevention
✅ Testing strategies and QA approaches
✅ Production deployment and monitoring
✅ Performance optimization and caching

## What This Reference Doesn't Cover

❌ Marketing automation platforms (Mailchimp, SendGrid Marketing)
❌ Email list management and segmentation
❌ A/B testing and analytics
❌ WYSIWYG email builders
❌ Detailed CSS framework for emails (use Foundation for Emails or MJML)

## Contributing

This reference is based on production systems handling millions of emails. If you implement improvements or find issues, contributions are welcome.

## License

MIT License - Free to use in commercial and personal projects.

## Next Steps

Start with **[Setup & Architecture](guides/01-setup-and-architecture.md)** for a complete walkthrough, or jump to specific guides based on your needs.
