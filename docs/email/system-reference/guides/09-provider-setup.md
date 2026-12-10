---
title: "Provider Setup"
parent: "Email System Reference"
grand_parent: "Email"
nav_order: 9
redirect_from:
  - /email-system-reference/guides/09-provider-setup.html
---

# Provider Setup - SMTP & AWS SES

Complete configuration guides for SMTP providers and AWS SES, including authentication, verification, and troubleshooting.

## Table of Contents

1. [SMTP Setup](#smtp-setup)
2. [AWS SES Setup](#aws-ses-setup)
3. [Provider Comparison](#provider-comparison)
4. [Switching Providers](#switching-providers)
5. [Troubleshooting](#troubleshooting)

## SMTP Setup

### Gmail SMTP

**Step 1: Create App Password**

1. Go to Google Account Settings: https://myaccount.google.com/
2. Security → 2-Step Verification (enable if not enabled)
3. App passwords → Select app: Mail, Select device: Other
4. Copy generated password

**Step 2: Configure Environment**

```bash
# .env
EMAIL_PROVIDER=smtp
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password  # 16-character app password
EMAIL_FROM=your-email@gmail.com
EMAIL_FROM_NAME=Your App Name
```

**Step 3: Test Connection**

```go
func testGmailSMTP() {
    config := &mail.EmailConfig{
        SMTPHost:     "smtp.gmail.com",
        SMTPPort:     "587",
        SMTPUser:     os.Getenv("EMAIL_USER"),
        SMTPPassword: os.Getenv("EMAIL_PASSWORD"),
        FromAddress:  os.Getenv("EMAIL_FROM"),
    }

    sender, err := mail.NewSMTPSender(config)
    if err != nil {
        log.Fatalf("SMTP init failed: %v", err)
    }

    err = sender.Validate()
    if err != nil {
        log.Fatalf("SMTP validation failed: %v", err)
    }

    log.Println("Gmail SMTP configured successfully!")
}
```

**Limitations:**
- 500 emails per day (free Gmail)
- 2,000 emails per day (Google Workspace)
- Rate limits may apply

### SendGrid SMTP

**Step 1: Create API Key**

1. Sign up at https://sendgrid.com
2. Settings → API Keys → Create API Key
3. Choose "Restricted Access" → Full Access to Mail Send
4. Copy API Key

**Step 2: Configure**

```bash
# .env
EMAIL_PROVIDER=smtp
EMAIL_HOST=smtp.sendgrid.net
EMAIL_PORT=587
EMAIL_USER=apikey  # Literal string "apikey"
EMAIL_PASSWORD=your-sendgrid-api-key
EMAIL_FROM=verified-sender@yourdomain.com
EMAIL_FROM_NAME=Your App Name
```

**Step 3: Verify Sender**

1. SendGrid → Settings → Sender Authentication
2. Verify Single Sender (for testing) OR
3. Authenticate Domain (for production)

**Benefits:**
- 100 emails/day (free tier)
- 40,000+ emails/day (paid plans)
- Good deliverability
- Detailed analytics

### Amazon SES SMTP

**Step 1: Verify Email/Domain**

```bash
# AWS CLI
aws ses verify-email-identity --email-address sender@yourdomain.com

# Or verify domain
aws ses verify-domain-identity --domain yourdomain.com
```

**Step 2: Create SMTP Credentials**

1. AWS Console → SES → SMTP Settings
2. Create SMTP Credentials
3. Download credentials

**Step 3: Configure**

```bash
# .env
EMAIL_PROVIDER=smtp
EMAIL_HOST=email-smtp.us-east-1.amazonaws.com  # Region-specific
EMAIL_PORT=587
EMAIL_USER=your-smtp-username  # From credentials
EMAIL_PASSWORD=your-smtp-password  # From credentials
EMAIL_FROM=verified-sender@yourdomain.com
EMAIL_FROM_NAME=Your App Name

# AWS Region
AWS_REGION=us-east-1
```

**Production Checklist:**
- [ ] Move out of SES Sandbox (request production access)
- [ ] Configure SPF, DKIM, DMARC
- [ ] Set up SNS for bounces and complaints
- [ ] Monitor sending limits

### Custom SMTP Server

For self-hosted or custom SMTP:

```bash
# .env
EMAIL_PROVIDER=smtp
EMAIL_HOST=mail.yourdomain.com
EMAIL_PORT=587  # or 465 for SSL, 25 for unencrypted
EMAIL_USER=smtp-user
EMAIL_PASSWORD=smtp-password
EMAIL_FROM=noreply@yourdomain.com
EMAIL_FROM_NAME=Your App Name

# TLS Settings
EMAIL_TLS_ENABLED=true
EMAIL_TLS_SKIP_VERIFY=false  # Set true only for dev/testing
```

## AWS SES Setup

### Complete AWS SES Setup

**Step 1: Verify Domain**

```bash
# Verify domain
aws ses verify-domain-identity --domain yourdomain.com

# Get verification token
aws ses get-identity-verification-attributes --identities yourdomain.com
```

Add TXT record to DNS:

```dns
_amazonses.yourdomain.com. TXT "verification-token-from-aws"
```

**Step 2: Configure DKIM**

```bash
# Enable DKIM
aws ses set-identity-dkim-enabled --identity yourdomain.com --dkim-enabled
```

Add DKIM CNAME records to DNS (provided by AWS).

**Step 3: Create IAM User**

```bash
# Create IAM user for SES
aws iam create-user --user-name ses-smtp-user

# Attach SES sending policy
aws iam put-user-policy \
  --user-name ses-smtp-user \
  --policy-name ses-send-policy \
  --policy-document file://ses-policy.json
```

**File: `ses-policy.json`**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ses:SendEmail",
        "ses:SendRawEmail"
      ],
      "Resource": "*"
    }
  ]
}
```

**Step 4: Create Access Keys**

```bash
aws iam create-access-key --user-name ses-smtp-user
```

**Step 5: Configure Application**

```bash
# .env
EMAIL_PROVIDER=aws_ses

# AWS Credentials
AWS_REGION=us-east-1
AWS_ACCESS_KEY=your-access-key-id
AWS_SECRET_KEY=your-secret-access-key

# Email Settings
EMAIL_FROM=noreply@yourdomain.com
EMAIL_FROM_NAME=Your Application
```

**Step 6: Request Production Access**

1. AWS Console → SES → Account Dashboard
2. Request production access
3. Provide use case details
4. Wait for approval (usually 24-48 hours)

### SES Bounce Handling

**File: `pkg/mail/ses_bounces.go`**

```go
package mail

import (
    "encoding/json"
    "log"

    "github.com/aws/aws-sdk-go/aws"
    "github.com/aws/aws-sdk-go/service/sns"
)

// SetupSESBounceHandling configures SNS for bounce notifications
func SetupSESBounceHandling(snsClient *sns.SNS, topicARN string) error {
    // Subscribe to SNS topic
    input := &sns.SubscribeInput{
        Protocol: aws.String("https"),
        TopicArn: aws.String(topicARN),
        Endpoint: aws.String("https://yourapp.com/api/ses/bounces"),
    }

    _, err := snsClient.Subscribe(input)
    return err
}

// HandleSESNotification processes SNS notification
func HandleSESNotification(payload []byte) error {
    var notification SESNotification
    if err := json.Unmarshal(payload, &notification); err != nil {
        return err
    }

    switch notification.NotificationType {
    case "Bounce":
        handleBounce(notification.Bounce)
    case "Complaint":
        handleComplaint(notification.Complaint)
    case "Delivery":
        log.Printf("Email delivered: %s", notification.Mail.MessageId)
    }

    return nil
}

func handleBounce(bounce Bounce) {
    for _, recipient := range bounce.BouncedRecipients {
        log.Printf("Bounce: %s - %s", recipient.EmailAddress, bounce.BounceType)

        if bounce.BounceType == "Permanent" {
            // Suppress this email address
            suppressEmail(recipient.EmailAddress)
        }
    }
}

func handleComplaint(complaint Complaint) {
    for _, recipient := range complaint.ComplainedRecipients {
        log.Printf("Complaint: %s", recipient.EmailAddress)

        // Immediately suppress
        suppressEmail(recipient.EmailAddress)
    }
}

// SESNotification structures
type SESNotification struct {
    NotificationType string     `json:"notificationType"`
    Mail             MailInfo   `json:"mail"`
    Bounce           Bounce     `json:"bounce,omitempty"`
    Complaint        Complaint  `json:"complaint,omitempty"`
}

type Bounce struct {
    BounceType        string              `json:"bounceType"`
    BouncedRecipients []BouncedRecipient  `json:"bouncedRecipients"`
}

type Complaint struct {
    ComplainedRecipients []ComplainedRecipient `json:"complainedRecipients"`
}
```

## Provider Comparison

| Feature | Gmail SMTP | SendGrid | AWS SES | Custom SMTP |
|---------|-----------|----------|---------|-------------|
| **Cost** | Free (limited) | Free tier available | $0.10/1000 emails | Self-hosted cost |
| **Daily Limit** | 500-2,000 | 100-40,000+ | 62,000+ | Unlimited |
| **Deliverability** | Good | Excellent | Excellent | Depends |
| **Analytics** | No | Yes | Limited | No |
| **Bounce Handling** | No | Yes | Yes (with SNS) | Manual |
| **Setup Complexity** | Easy | Easy | Moderate | High |
| **Best For** | Development | Small-Medium apps | High volume | Full control |

## Switching Providers

### Runtime Provider Switching

**File: `pkg/mail/provider_manager.go`**

```go
package mail

// ProviderManager manages multiple email providers
type ProviderManager struct {
    primary   Sender
    fallback  Sender
    logger    *log.Logger
}

// NewProviderManager creates manager with fallback
func NewProviderManager(primary, fallback Sender, logger *log.Logger) *ProviderManager {
    return &ProviderManager{
        primary:  primary,
        fallback: fallback,
        logger:   logger,
    }
}

// Send attempts primary, falls back on failure
func (pm *ProviderManager) Send(email Email) (string, error) {
    // Try primary provider
    messageID, err := pm.primary.Send(email)
    if err == nil {
        return messageID, nil
    }

    pm.logger.Printf("Primary provider failed: %v, trying fallback", err)

    // Try fallback provider
    messageID, err = pm.fallback.Send(email)
    if err != nil {
        return "", fmt.Errorf("all providers failed: %w", err)
    }

    pm.logger.Printf("Fallback provider succeeded: %s", messageID)
    return messageID, nil
}
```

### Configuration

```bash
# .env - Primary: AWS SES, Fallback: SMTP
EMAIL_PRIMARY_PROVIDER=aws_ses
AWS_REGION=us-east-1
AWS_ACCESS_KEY=your-key
AWS_SECRET_KEY=your-secret

EMAIL_FALLBACK_PROVIDER=smtp
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password
```

### Usage

```go
// Initialize both providers
sesSender, _ := mail.NewSESSender(sesConfig)
smtpSender, _ := mail.NewSMTPSender(smtpConfig)

// Create provider manager
providerManager := mail.NewProviderManager(sesSender, smtpSender, logger)

// Use in service
service.sender = providerManager
```

## Troubleshooting

### SMTP Connection Issues

**Error: "Connection refused"**

```bash
# Test SMTP connection
telnet smtp.gmail.com 587

# Check firewall
sudo iptables -L | grep 587

# Verify DNS
nslookup smtp.gmail.com
```

**Error: "Authentication failed"**

```go
// Verify credentials
auth := smtp.PlainAuth("", user, password, host)

// Test auth
client, _ := smtp.Dial(host + ":587")
client.Auth(auth) // Check error here
```

**Error: "TLS handshake failed"**

```go
// Debug TLS config
tlsConfig := &tls.Config{
    ServerName: host,
    MinVersion: tls.VersionTLS12,
    InsecureSkipVerify: true, // ONLY for debugging!
}

// Enable TLS logging
os.Setenv("GODEBUG", "tls13=1")
```

### AWS SES Issues

**Error: "Email address not verified"**

```bash
# List verified identities
aws ses list-verified-email-addresses

# Verify email
aws ses verify-email-identity --email-address sender@domain.com

# Check verification status
aws ses get-identity-verification-attributes \
  --identities sender@domain.com
```

**Error: "Daily sending quota exceeded"**

```bash
# Check current quota
aws ses get-send-quota

# Output:
# Max24HourSend: 200.0
# MaxSendRate: 1.0
# SentLast24Hours: 205.0  # Over quota!

# Request limit increase
# AWS Console → SES → Account Dashboard → Request increase
```

**Error: "Message rejected (sandbox)"**

```bash
# Check sandbox status
aws ses get-account-sending-enabled

# Request production access
# AWS Console → SES → Account Dashboard → Request production access
```

### Deliverability Issues

**Emails going to spam**

1. **Set up SPF record:**

```dns
yourdomain.com. TXT "v=spf1 include:_spf.google.com ~all"
```

2. **Set up DKIM:**

```bash
# For SES
aws ses set-identity-dkim-enabled --identity yourdomain.com --dkim-enabled
```

3. **Set up DMARC:**

```dns
_dmarc.yourdomain.com. TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc@yourdomain.com"
```

4. **Check sender reputation:**

```bash
# Use mail-tester.com
# Send test email to provided address
# Check score and recommendations
```

**High bounce rate**

```go
// Implement email validation
func validateEmailDomain(email string) error {
    parts := strings.Split(email, "@")
    domain := parts[1]

    // Check MX records
    mxRecords, err := net.LookupMX(domain)
    if err != nil || len(mxRecords) == 0 {
        return fmt.Errorf("invalid domain: %s", domain)
    }

    return nil
}
```

### Performance Issues

**Slow email sending**

```go
// Enable connection pooling
pool := mail.NewSMTPPool(config, 10) // 10 connections

// Use batch sending
service.SendBatch(emails)

// Increase workers
service.StartWorkers(5) // 5 concurrent workers
```

**Memory leaks**

```bash
# Profile memory
go test -memprofile=mem.prof
go tool pprof mem.prof

# Check for goroutine leaks
go test -trace=trace.out
go tool trace trace.out
```

## Summary

### Quick Start Checklist

- [ ] Choose provider (Gmail for dev, SES/SendGrid for production)
- [ ] Create account and get credentials
- [ ] Verify sender email/domain
- [ ] Configure environment variables
- [ ] Test connection with validation
- [ ] Set up SPF, DKIM, DMARC (production)
- [ ] Configure bounce handling
- [ ] Monitor sending metrics
- [ ] Set up fallback provider
- [ ] Test deliverability with mail-tester.com

## Conclusion

You now have a complete, production-ready email system with:

- ✅ Dual caching (compile-time + runtime)
- ✅ Multi-provider support (SMTP + AWS SES)
- ✅ Template management with custom functions
- ✅ Attachments and inline images
- ✅ Rate limiting and security
- ✅ Monitoring and metrics
- ✅ Comprehensive testing
- ✅ Integration guides for popular frameworks

Refer back to the [README](../README.md) for navigation to specific topics.
