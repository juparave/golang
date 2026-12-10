---
title: "Sending Emails"
parent: "Email System Reference"
grand_parent: "Email"
nav_order: 3
redirect_from:
  - /email-system-reference/guides/03-sending-emails.html
---

# Sending Emails - SMTP and AWS SES

Complete implementations for both SMTP and AWS SES providers with error handling, retries, and monitoring.

## Table of Contents

1. [Sender Interface](#sender-interface)
2. [SMTP Implementation](#smtp-implementation)
3. [AWS SES Implementation](#aws-ses-implementation)
4. [Error Handling & Retries](#error-handling--retries)
5. [Monitoring & Logging](#monitoring--logging)

## Sender Interface

Define a common interface for all email providers:

**File: `pkg/mail/sender.go`**

```go
package mail

// Sender is the interface all email providers must implement
type Sender interface {
    Send(email Email) (messageID string, err error)
    SendBatch(emails []Email) (results []EmailResult, err error)
    Validate() error
}

// BaseSender provides common functionality
type BaseSender struct {
    config *config.EmailConfig
    logger *log.Logger
}

// BuildHeaders creates common email headers
func (b *BaseSender) BuildHeaders(email Email) map[string]string {
    headers := make(map[string]string)

    headers["From"] = fmt.Sprintf("%s <%s>",
        b.config.FromName,
        b.config.FromAddress,
    )

    headers["To"] = strings.Join(email.To, ", ")

    if len(email.Cc) > 0 {
        headers["Cc"] = strings.Join(email.Cc, ", ")
    }

    headers["Subject"] = email.Subject
    headers["MIME-Version"] = "1.0"
    headers["Date"] = time.Now().Format(time.RFC1123Z)
    headers["Message-ID"] = fmt.Sprintf("<%s@%s>",
        generateMessageID(),
        extractDomain(b.config.FromAddress),
    )

    return headers
}

// generateMessageID creates a unique message ID
func generateMessageID() string {
    return fmt.Sprintf("%d.%s",
        time.Now().UnixNano(),
        randomString(16),
    )
}

// extractDomain gets domain from email address
func extractDomain(email string) string {
    parts := strings.Split(email, "@")
    if len(parts) == 2 {
        return parts[1]
    }
    return "localhost"
}

// randomString generates random alphanumeric string
func randomString(n int) string {
    const letters = "abcdefghijklmnopqrstuvwxyz0123456789"
    b := make([]byte, n)
    for i := range b {
        b[i] = letters[rand.Intn(len(letters))]
    }
    return string(b)
}
```

## SMTP Implementation

**File: `pkg/mail/smtp_sender.go`**

```go
package mail

import (
    "bytes"
    "crypto/tls"
    "fmt"
    "net"
    "net/smtp"
    "strings"
    "time"
)

// SMTPSender implements email sending via SMTP
type SMTPSender struct {
    BaseSender
    auth smtp.Auth
    addr string
}

// NewSMTPSender creates a new SMTP sender
func NewSMTPSender(cfg *config.EmailConfig) (*SMTPSender, error) {
    sender := &SMTPSender{
        BaseSender: BaseSender{
            config: cfg,
            logger: log.New(os.Stdout, "[SMTP] ", log.LstdFlags),
        },
        addr: net.JoinHostPort(cfg.SMTPHost, cfg.SMTPPort),
    }

    // Configure SMTP authentication
    sender.auth = smtp.PlainAuth(
        "",
        cfg.SMTPUser,
        cfg.SMTPPassword,
        cfg.SMTPHost,
    )

    // Validate connection
    if err := sender.Validate(); err != nil {
        return nil, err
    }

    return sender, nil
}

// Send sends an email via SMTP
func (s *SMTPSender) Send(email Email) (string, error) {
    // Build message
    message, err := s.buildMessage(email)
    if err != nil {
        return "", fmt.Errorf("failed to build message: %w", err)
    }

    // Get all recipients
    recipients := s.getAllRecipients(email)

    // Send with retry logic
    var lastErr error
    for attempt := 1; attempt <= 3; attempt++ {
        err = s.sendWithTimeout(recipients, message, 30*time.Second)
        if err == nil {
            messageID := s.extractMessageID(message)
            s.logger.Printf("Email sent successfully: %s", messageID)
            return messageID, nil
        }

        lastErr = err
        s.logger.Printf("Attempt %d failed: %v", attempt, err)

        if attempt < 3 {
            backoff := time.Duration(attempt*attempt) * time.Second
            time.Sleep(backoff)
        }
    }

    return "", fmt.Errorf("failed after 3 attempts: %w", lastErr)
}

// sendWithTimeout sends email with timeout protection
func (s *SMTPSender) sendWithTimeout(recipients []string, message []byte, timeout time.Duration) error {
    // Create connection with timeout
    conn, err := net.DialTimeout("tcp", s.addr, timeout)
    if err != nil {
        return fmt.Errorf("connection failed: %w", err)
    }
    defer conn.Close()

    // Set deadline for entire operation
    conn.SetDeadline(time.Now().Add(timeout))

    // Create SMTP client
    client, err := smtp.NewClient(conn, s.config.SMTPHost)
    if err != nil {
        return fmt.Errorf("client creation failed: %w", err)
    }
    defer client.Quit()

    // Start TLS if on port 587
    if s.config.SMTPPort == "587" {
        tlsConfig := &tls.Config{
            ServerName: s.config.SMTPHost,
        }

        if err = client.StartTLS(tlsConfig); err != nil {
            return fmt.Errorf("TLS handshake failed: %w", err)
        }
    }

    // Authenticate
    if err = client.Auth(s.auth); err != nil {
        return fmt.Errorf("authentication failed: %w", err)
    }

    // Set sender
    if err = client.Mail(s.config.FromAddress); err != nil {
        return fmt.Errorf("MAIL FROM failed: %w", err)
    }

    // Set recipients
    for _, recipient := range recipients {
        if err = client.Rcpt(recipient); err != nil {
            return fmt.Errorf("RCPT TO failed for %s: %w", recipient, err)
        }
    }

    // Send data
    writer, err := client.Data()
    if err != nil {
        return fmt.Errorf("DATA command failed: %w", err)
    }

    _, err = writer.Write(message)
    if err != nil {
        return fmt.Errorf("writing message failed: %w", err)
    }

    err = writer.Close()
    if err != nil {
        return fmt.Errorf("closing data writer failed: %w", err)
    }

    return nil
}

// buildMessage constructs the email message
func (s *SMTPSender) buildMessage(email Email) ([]byte, error) {
    var buf bytes.Buffer

    // Write headers
    headers := s.BuildHeaders(email)
    for key, value := range headers {
        buf.WriteString(fmt.Sprintf("%s: %s\r\n", key, value))
    }

    // Determine content type
    if len(email.Attachments) > 0 {
        // Will be handled by multipart builder
        return s.buildMultipartMessage(email)
    }

    // Simple HTML email
    buf.WriteString("Content-Type: text/html; charset=UTF-8\r\n")
    buf.WriteString("\r\n")
    buf.WriteString(email.Body)

    return buf.Bytes(), nil
}

// getAllRecipients gets all To, Cc, and Bcc recipients
func (s *SMTPSender) getAllRecipients(email Email) []string {
    recipients := make([]string, 0)
    recipients = append(recipients, email.To...)
    recipients = append(recipients, email.Cc...)
    recipients = append(recipients, email.Bcc...)
    return recipients
}

// extractMessageID extracts Message-ID from headers
func (s *SMTPSender) extractMessageID(message []byte) string {
    lines := strings.Split(string(message), "\r\n")
    for _, line := range lines {
        if strings.HasPrefix(line, "Message-ID: ") {
            return strings.TrimPrefix(line, "Message-ID: ")
        }
    }
    return "unknown"
}

// Validate checks SMTP configuration
func (s *SMTPSender) Validate() error {
    // Test connection
    conn, err := net.DialTimeout("tcp", s.addr, 10*time.Second)
    if err != nil {
        return fmt.Errorf("cannot connect to SMTP server: %w", err)
    }
    conn.Close()

    return nil
}

// SendBatch sends multiple emails efficiently
func (s *SMTPSender) SendBatch(emails []Email) ([]EmailResult, error) {
    results := make([]EmailResult, len(emails))

    for i, email := range emails {
        messageID, err := s.Send(email)
        results[i] = EmailResult{
            Success:   err == nil,
            MessageID: messageID,
            Error:     err,
            SentAt:    time.Now(),
        }
    }

    return results, nil
}
```

## AWS SES Implementation

**File: `pkg/mail/ses_sender.go`**

```go
package mail

import (
    "fmt"

    "github.com/aws/aws-sdk-go/aws"
    "github.com/aws/aws-sdk-go/aws/credentials"
    "github.com/aws/aws-sdk-go/aws/session"
    "github.com/aws/aws-sdk-go/service/ses"
)

// SESSender implements email sending via AWS SES
type SESSender struct {
    BaseSender
    client *ses.SES
}

// NewSESSender creates a new AWS SES sender
func NewSESSender(cfg *config.EmailConfig) (*SESSender, error) {
    // Create AWS session
    sess, err := session.NewSession(&aws.Config{
        Region: aws.String(cfg.AWSRegion),
        Credentials: credentials.NewStaticCredentials(
            cfg.AWSAccessKey,
            cfg.AWSSecretKey,
            "",
        ),
    })

    if err != nil {
        return nil, fmt.Errorf("failed to create AWS session: %w", err)
    }

    sender := &SESSender{
        BaseSender: BaseSender{
            config: cfg,
            logger: log.New(os.Stdout, "[SES] ", log.LstdFlags),
        },
        client: ses.New(sess),
    }

    // Validate SES configuration
    if err := sender.Validate(); err != nil {
        return nil, err
    }

    return sender, nil
}

// Send sends an email via AWS SES
func (s *SESSender) Send(email Email) (string, error) {
    input := &ses.SendEmailInput{
        Source: aws.String(fmt.Sprintf("%s <%s>",
            s.config.FromName,
            s.config.FromAddress,
        )),
        Destination: &ses.Destination{
            ToAddresses:  aws.StringSlice(email.To),
            CcAddresses:  aws.StringSlice(email.Cc),
            BccAddresses: aws.StringSlice(email.Bcc),
        },
        Message: &ses.Message{
            Subject: &ses.Content{
                Data: aws.String(email.Subject),
            },
            Body: &ses.Body{
                Html: &ses.Content{
                    Data: aws.String(email.Body),
                },
            },
        },
    }

    // Send email
    result, err := s.client.SendEmail(input)
    if err != nil {
        return "", fmt.Errorf("SES send failed: %w", err)
    }

    messageID := aws.StringValue(result.MessageId)
    s.logger.Printf("Email sent via SES: %s", messageID)

    return messageID, nil
}

// SendRaw sends raw email (for attachments)
func (s *SESSender) SendRaw(rawMessage []byte, destinations []string) (string, error) {
    input := &ses.SendRawEmailInput{
        Source:       aws.String(s.config.FromAddress),
        Destinations: aws.StringSlice(destinations),
        RawMessage: &ses.RawMessage{
            Data: rawMessage,
        },
    }

    result, err := s.client.SendRawEmail(input)
    if err != nil {
        return "", fmt.Errorf("SES raw send failed: %w", err)
    }

    return aws.StringValue(result.MessageId), nil
}

// Validate checks SES configuration
func (s *SESSender) Validate() error {
    // Verify sender email is verified in SES
    input := &ses.GetIdentityVerificationAttributesInput{
        Identities: []*string{aws.String(s.config.FromAddress)},
    }

    result, err := s.client.GetIdentityVerificationAttributes(input)
    if err != nil {
        return fmt.Errorf("SES validation failed: %w", err)
    }

    attr, exists := result.VerificationAttributes[s.config.FromAddress]
    if !exists || aws.StringValue(attr.VerificationStatus) != "Success" {
        return fmt.Errorf("sender email not verified in SES: %s", s.config.FromAddress)
    }

    return nil
}

// SendBatch uses SES bulk sending
func (s *SESSender) SendBatch(emails []Email) ([]EmailResult, error) {
    results := make([]EmailResult, len(emails))

    for i, email := range emails {
        messageID, err := s.Send(email)
        results[i] = EmailResult{
            Success:   err == nil,
            MessageID: messageID,
            Error:     err,
            SentAt:    time.Now(),
        }
    }

    return results, nil
}
```

## Error Handling & Retries

**File: `pkg/mail/retry.go`**

```go
package mail

import (
    "fmt"
    "time"
)

// RetryConfig configures retry behavior
type RetryConfig struct {
    MaxAttempts int
    InitialDelay time.Duration
    MaxDelay time.Duration
    Multiplier float64
}

// DefaultRetryConfig returns sensible defaults
func DefaultRetryConfig() RetryConfig {
    return RetryConfig{
        MaxAttempts: 3,
        InitialDelay: 1 * time.Second,
        MaxDelay: 30 * time.Second,
        Multiplier: 2.0,
    }
}

// RetryableError indicates error can be retried
type RetryableError struct {
    Err error
    Retryable bool
}

func (e *RetryableError) Error() string {
    return e.Err.Error()
}

// WithRetry executes function with exponential backoff
func WithRetry(cfg RetryConfig, fn func() error) error {
    var lastErr error
    delay := cfg.InitialDelay

    for attempt := 1; attempt <= cfg.MaxAttempts; attempt++ {
        err := fn()
        if err == nil {
            return nil
        }

        // Check if error is retryable
        if retryErr, ok := err.(*RetryableError); ok && !retryErr.Retryable {
            return err
        }

        lastErr = err

        if attempt < cfg.MaxAttempts {
            time.Sleep(delay)
            delay = time.Duration(float64(delay) * cfg.Multiplier)
            if delay > cfg.MaxDelay {
                delay = cfg.MaxDelay
            }
        }
    }

    return fmt.Errorf("failed after %d attempts: %w", cfg.MaxAttempts, lastErr)
}

// IsRetryableError determines if SMTP error is retryable
func IsRetryableError(err error) bool {
    if err == nil {
        return false
    }

    errStr := err.Error()

    // Temporary network errors
    if strings.Contains(errStr, "timeout") ||
       strings.Contains(errStr, "connection refused") ||
       strings.Contains(errStr, "temporary failure") {
        return true
    }

    // Rate limiting
    if strings.Contains(errStr, "too many") ||
       strings.Contains(errStr, "rate limit") {
        return true
    }

    // Server errors (5xx)
    if strings.Contains(errStr, "500") ||
       strings.Contains(errStr, "502") ||
       strings.Contains(errStr, "503") {
        return true
    }

    return false
}
```

## Monitoring & Logging

**File: `pkg/mail/metrics.go`**

```go
package mail

import (
    "sync"
    "time"
)

// Metrics tracks email sending statistics
type Metrics struct {
    mu sync.RWMutex

    TotalSent     int64
    TotalFailed   int64
    AverageSendTime time.Duration

    sendTimes []time.Duration
}

// NewMetrics creates a new metrics tracker
func NewMetrics() *Metrics {
    return &Metrics{
        sendTimes: make([]time.Duration, 0, 1000),
    }
}

// RecordSuccess records successful email send
func (m *Metrics) RecordSuccess(duration time.Duration) {
    m.mu.Lock()
    defer m.mu.Unlock()

    m.TotalSent++
    m.sendTimes = append(m.sendTimes, duration)
    m.updateAverage()
}

// RecordFailure records failed email send
func (m *Metrics) RecordFailure() {
    m.mu.Lock()
    defer m.mu.Unlock()

    m.TotalFailed++
}

// updateAverage calculates rolling average
func (m *Metrics) updateAverage() {
    if len(m.sendTimes) == 0 {
        return
    }

    // Keep only last 1000 samples
    if len(m.sendTimes) > 1000 {
        m.sendTimes = m.sendTimes[len(m.sendTimes)-1000:]
    }

    var total time.Duration
    for _, t := range m.sendTimes {
        total += t
    }

    m.AverageSendTime = total / time.Duration(len(m.sendTimes))
}

// Stats returns current statistics
func (m *Metrics) Stats() map[string]interface{} {
    m.mu.RLock()
    defer m.mu.RUnlock()

    return map[string]interface{}{
        "total_sent":        m.TotalSent,
        "total_failed":      m.TotalFailed,
        "success_rate":      m.successRate(),
        "avg_send_time_ms":  m.AverageSendTime.Milliseconds(),
    }
}

// successRate calculates success rate percentage
func (m *Metrics) successRate() float64 {
    total := m.TotalSent + m.TotalFailed
    if total == 0 {
        return 0
    }
    return float64(m.TotalSent) / float64(total) * 100
}
```

## Next Steps

Continue to **[Attachments & Multipart](04-attachments-and-multipart.md)** to handle complex email structures.
