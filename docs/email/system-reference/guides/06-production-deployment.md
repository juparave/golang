---
title: "Production Deployment"
parent: "Email System Reference"
grand_parent: "Email"
nav_order: 6
redirect_from:
  - /email-system-reference/guides/06-production-deployment.html
---

# Production Deployment

Best practices for deploying and monitoring your email system in production environments.

## Table of Contents

1. [Environment Configuration](#environment-configuration)
2. [Monitoring & Metrics](#monitoring--metrics)
3. [Email Deliverability](#email-deliverability)
4. [Error Handling & Recovery](#error-handling--recovery)
5. [Performance Optimization](#performance-optimization)

## Environment Configuration

### Production vs Development

**File: `.env.production`**

```bash
# Email Provider
EMAIL_PROVIDER=aws_ses           # Use AWS SES in production
EMAIL_HOST=email-smtp.us-east-1.amazonaws.com
EMAIL_PORT=587

# Authentication
EMAIL_USER=${AWS_ACCESS_KEY_ID}
EMAIL_PASSWORD=${AWS_SECRET_ACCESS_KEY}

# Headers
EMAIL_FROM_ADDRESS=noreply@example.com
EMAIL_FROM_NAME=My Application

# AWS SES Specific
AWS_REGION=us-east-1
AWS_ACCESS_KEY=${AWS_ACCESS_KEY_ID}
AWS_SECRET_KEY=${AWS_SECRET_ACCESS_KEY}

# Operational Settings
EMAIL_CHANNEL_BUFFER=500         # Larger buffer for production
EMAIL_ASYNC=true
EMAIL_WORKER_COUNT=5             # Multiple workers for throughput

# Security
EMAIL_ENABLE_TLS=true
EMAIL_VALIDATE_RECIPIENTS=true

# Monitoring
EMAIL_ENABLE_METRICS=true
EMAIL_METRICS_PORT=9090

# Rate Limiting
EMAIL_RATE_LIMIT_PER_USER=10
EMAIL_RATE_LIMIT_WINDOW=1h
EMAIL_GLOBAL_RATE_LIMIT=1000

# Dev Mode (MUST be false in production)
EMAIL_DEV_MODE=false
EMAIL_TEST_RECIPIENT=

# Logging
EMAIL_LOG_LEVEL=info
EMAIL_LOG_FORMAT=json

# Dead Letter Queue
EMAIL_DLQ_ENABLED=true
EMAIL_DLQ_PATH=/var/email/dlq
```

### Multi-Worker Architecture

**File: `pkg/mail/workers.go`**

```go
package mail

// StartWorkers starts multiple email workers for throughput
func (s *Service) StartWorkers(workerCount int) {
    for i := 0; i < workerCount; i++ {
        s.wg.Add(1)
        go s.worker(i)
    }

    s.logger.Printf("Started %d email workers", workerCount)
}

// worker processes emails with worker ID for tracking
func (s *Service) worker(workerID int) {
    defer s.wg.Done()

    logger := log.New(os.Stdout, fmt.Sprintf("[WORKER-%d] ", workerID), log.LstdFlags)

    for {
        select {
        case <-s.shutdown:
            logger.Println("Shutting down...")
            return

        case mailData := <-s.mailChan:
            startTime := time.Now()
            var result EmailResult

            if mailData.Email != nil {
                result = s.processSend(*mailData.Email)
            } else if mailData.TemplateData != nil {
                result = s.processTemplateSend(*mailData.TemplateData)
            }

            // Record metrics
            duration := time.Since(startTime)
            if result.Success {
                s.metrics.RecordSuccess(duration)
            } else {
                s.metrics.RecordFailure()

                // Send to dead letter queue on failure
                if s.config.DLQEnabled {
                    s.sendToDLQ(mailData, result.Error)
                }
            }

            // Send result if blocking
            if mailData.ResultChan != nil {
                mailData.ResultChan <- result
            }

            logger.Printf("Processed email in %v (success: %v)", duration, result.Success)
        }
    }
}
```

## Monitoring & Metrics

### Prometheus Metrics

**File: `pkg/mail/prometheus.go`**

```go
package mail

import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

var (
    emailsSent = promauto.NewCounter(prometheus.CounterOpts{
        Name: "emails_sent_total",
        Help: "Total number of emails sent successfully",
    })

    emailsFailed = promauto.NewCounter(prometheus.CounterOpts{
        Name: "emails_failed_total",
        Help: "Total number of failed email sends",
    })

    emailSendDuration = promauto.NewHistogram(prometheus.HistogramOpts{
        Name:    "email_send_duration_seconds",
        Help:    "Email send duration in seconds",
        Buckets: prometheus.DefBuckets,
    })

    emailQueueSize = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "email_queue_size",
        Help: "Current size of email queue",
    })

    templateCacheHits = promauto.NewCounter(prometheus.CounterOpts{
        Name: "template_cache_hits_total",
        Help: "Total number of template cache hits",
    })

    templateCacheMisses = promauto.NewCounter(prometheus.CounterOpts{
        Name: "template_cache_misses_total",
        Help: "Total number of template cache misses",
    })
)

// RecordMetrics updates Prometheus metrics
func (s *Service) RecordMetrics(result EmailResult, duration time.Duration) {
    if result.Success {
        emailsSent.Inc()
    } else {
        emailsFailed.Inc()
    }

    emailSendDuration.Observe(duration.Seconds())
    emailQueueSize.Set(float64(s.GetQueueSize()))
}

// ExposeMetrics starts Prometheus metrics server
func ExposeMetrics(port string) {
    http.Handle("/metrics", promhttp.Handler())
    go http.ListenAndServe(":"+port, nil)
}
```

### Health Check Endpoint

```go
// HealthCheck returns service health status
func (s *Service) HealthCheck() map[string]interface{} {
    return map[string]interface{}{
        "status":     "healthy",
        "queue_size": s.GetQueueSize(),
        "queue_capacity": cap(s.mailChan),
        "queue_usage_pct": float64(s.GetQueueSize()) / float64(cap(s.mailChan)) * 100,
        "metrics":    s.metrics.Stats(),
        "cache":      s.cache.Stats(),
    }
}

// Expose as HTTP endpoint
func setupHealthEndpoint(service *Service) {
    http.HandleFunc("/health/email", func(w http.ResponseWriter, r *http.Request) {
        health := service.HealthCheck()
        json.NewEncoder(w).Encode(health)
    })
}
```

## Email Deliverability

### Warm-Up Schedule

When starting with a new domain or IP:

```go
// WarmupSchedule gradually increases send volume
type WarmupSchedule struct {
    Day            int
    MaxEmailsPerDay int
}

var defaultWarmup = []WarmupSchedule{
    {Day: 1,  MaxEmailsPerDay: 50},
    {Day: 2,  MaxEmailsPerDay: 100},
    {Day: 3,  MaxEmailsPerDay: 200},
    {Day: 7,  MaxEmailsPerDay: 500},
    {Day: 14, MaxEmailsPerDay: 1000},
    {Day: 21, MaxEmailsPerDay: 2000},
    {Day: 30, MaxEmailsPerDay: 5000},
}

// WarmupManager enforces warm-up limits
type WarmupManager struct {
    startDate  time.Time
    schedule   []WarmupSchedule
    sentToday  int
    lastReset  time.Time
}

func (wm *WarmupManager) CanSend() bool {
    wm.checkDayReset()

    daysSinceStart := int(time.Since(wm.startDate).Hours() / 24)

    var limit int
    for _, s := range wm.schedule {
        if daysSinceStart >= s.Day {
            limit = s.MaxEmailsPerDay
        }
    }

    return wm.sentToday < limit
}

func (wm *WarmupManager) checkDayReset() {
    if time.Since(wm.lastReset) >= 24*time.Hour {
        wm.sentToday = 0
        wm.lastReset = time.Now()
    }
}
```

### Bounce & Complaint Handling

**File: `pkg/mail/bounces.go`**

```go
package mail

// BounceType categorizes email bounces
type BounceType string

const (
    BounceTypeHard       BounceType = "hard"       // Permanent failure
    BounceTypeSoft       BounceType = "soft"       // Temporary failure
    BounceTypeComplaint  BounceType = "complaint"  // Spam complaint
)

// BounceHandler processes bounce notifications
type BounceHandler struct {
    db     Database
    logger *log.Logger
}

// ProcessBounce handles SES bounce notification
func (bh *BounceHandler) ProcessBounce(notification SESBounceNotification) error {
    for _, recipient := range notification.Bounce.BouncedRecipients {
        email := recipient.EmailAddress

        switch notification.Bounce.BounceType {
        case "Permanent":
            // Hard bounce - suppress this email
            bh.logger.Printf("Hard bounce for %s - suppressing", email)
            bh.db.SuppressEmail(email, BounceTypeHard)

        case "Transient":
            // Soft bounce - track but allow retries
            bh.logger.Printf("Soft bounce for %s - tracking", email)
            bh.db.TrackBounce(email, BounceTypeSoft)

        case "Complaint":
            // Spam complaint - immediate suppression
            bh.logger.Printf("Complaint for %s - suppressing immediately", email)
            bh.db.SuppressEmail(email, BounceTypeComplaint)
        }
    }

    return nil
}

// IsSuppressed checks if email is suppressed
func (bh *BounceHandler) IsSuppressed(email string) bool {
    return bh.db.IsEmailSuppressed(email)
}
```

### Reputation Monitoring

```go
// ReputationMonitor tracks sending reputation
type ReputationMonitor struct {
    bounceRate     float64
    complaintRate  float64
    openRate       float64
    threshold      ReputationThresholds
}

type ReputationThresholds struct {
    MaxBounceRate    float64 // e.g., 5%
    MaxComplaintRate float64 // e.g., 0.1%
    MinOpenRate      float64 // e.g., 15%
}

// CheckReputation verifies metrics are within acceptable ranges
func (rm *ReputationMonitor) CheckReputation() error {
    if rm.bounceRate > rm.threshold.MaxBounceRate {
        return fmt.Errorf("bounce rate too high: %.2f%% (max: %.2f%%)",
            rm.bounceRate*100, rm.threshold.MaxBounceRate*100)
    }

    if rm.complaintRate > rm.threshold.MaxComplaintRate {
        return fmt.Errorf("complaint rate too high: %.2f%% (max: %.2f%%)",
            rm.complaintRate*100, rm.threshold.MaxComplaintRate*100)
    }

    return nil
}
```

## Error Handling & Recovery

### Dead Letter Queue

**File: `pkg/mail/dlq.go`**

```go
package mail

import (
    "encoding/json"
    "os"
    "path/filepath"
    "time"
)

// sendToDLQ stores failed emails for later review
func (s *Service) sendToDLQ(mailData MailData, err error) {
    if !s.config.DLQEnabled {
        return
    }

    // Create DLQ entry
    entry := DLQEntry{
        Timestamp: time.Now(),
        Email:     mailData.Email,
        Template:  mailData.TemplateData,
        Error:     err.Error(),
    }

    // Serialize to JSON
    data, jsonErr := json.Marshal(entry)
    if jsonErr != nil {
        s.logger.Printf("Failed to marshal DLQ entry: %v", jsonErr)
        return
    }

    // Write to DLQ directory
    filename := fmt.Sprintf("%d_%s.json",
        time.Now().Unix(),
        randomString(8))

    path := filepath.Join(s.config.DLQPath, filename)

    if err := os.WriteFile(path, data, 0644); err != nil {
        s.logger.Printf("Failed to write DLQ file: %v", err)
    } else {
        s.logger.Printf("Email saved to DLQ: %s", path)
    }
}

type DLQEntry struct {
    Timestamp time.Time
    Email     *Email
    Template  *TemplateEmail
    Error     string
}

// ProcessDLQ retries failed emails
func (s *Service) ProcessDLQ() error {
    files, err := os.ReadDir(s.config.DLQPath)
    if err != nil {
        return err
    }

    for _, file := range files {
        if !strings.HasSuffix(file.Name(), ".json") {
            continue
        }

        path := filepath.Join(s.config.DLQPath, file.Name())

        // Read entry
        data, err := os.ReadFile(path)
        if err != nil {
            s.logger.Printf("Failed to read DLQ file %s: %v", path, err)
            continue
        }

        var entry DLQEntry
        if err := json.Unmarshal(data, &entry); err != nil {
            s.logger.Printf("Failed to parse DLQ file %s: %v", path, err)
            continue
        }

        // Retry sending
        var retryErr error
        if entry.Email != nil {
            retryErr = s.Send(*entry.Email)
        } else if entry.Template != nil {
            retryErr = s.SendTemplate(*entry.Template)
        }

        if retryErr == nil {
            // Success - delete DLQ file
            os.Remove(path)
            s.logger.Printf("DLQ email resent successfully: %s", path)
        } else {
            s.logger.Printf("DLQ email retry failed: %s - %v", path, retryErr)
        }
    }

    return nil
}
```

## Performance Optimization

### Connection Pooling

```go
// SMTPPool maintains reusable SMTP connections
type SMTPPool struct {
    mu          sync.Mutex
    connections chan *smtp.Client
    config      *config.EmailConfig
    size        int
}

// NewSMTPPool creates connection pool
func NewSMTPPool(config *config.EmailConfig, size int) *SMTPPool {
    pool := &SMTPPool{
        connections: make(chan *smtp.Client, size),
        config:      config,
        size:        size,
    }

    // Pre-populate pool
    for i := 0; i < size; i++ {
        conn, err := pool.createConnection()
        if err == nil {
            pool.connections <- conn
        }
    }

    return pool
}

// Get retrieves connection from pool
func (p *SMTPPool) Get() (*smtp.Client, error) {
    select {
    case conn := <-p.connections:
        // Test connection
        if err := conn.Noop(); err != nil {
            conn.Close()
            return p.createConnection()
        }
        return conn, nil
    default:
        return p.createConnection()
    }
}

// Return returns connection to pool
func (p *SMTPPool) Return(conn *smtp.Client) {
    select {
    case p.connections <- conn:
        // Returned to pool
    default:
        // Pool full, close connection
        conn.Close()
    }
}
```

### Batch Processing

```go
// BatchProcessor sends emails in optimized batches
type BatchProcessor struct {
    service     *Service
    batchSize   int
    flushInterval time.Duration
    buffer      []Email
    mu          sync.Mutex
}

// Add adds email to batch
func (bp *BatchProcessor) Add(email Email) {
    bp.mu.Lock()
    defer bp.mu.Unlock()

    bp.buffer = append(bp.buffer, email)

    if len(bp.buffer) >= bp.batchSize {
        bp.flush()
    }
}

// flush sends accumulated emails
func (bp *BatchProcessor) flush() {
    if len(bp.buffer) == 0 {
        return
    }

    emails := make([]Email, len(bp.buffer))
    copy(emails, bp.buffer)
    bp.buffer = bp.buffer[:0]

    go bp.service.SendBatch(emails)
}
```

## Next Steps

Continue to **[Testing Strategies](07-testing-strategies.md)** for comprehensive testing approaches.
