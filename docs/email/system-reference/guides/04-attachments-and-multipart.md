---
title: "Attachments & Multipart Emails"
parent: "Email System Reference"
grand_parent: "Email"
nav_order: 4
redirect_from:
  - /email-system-reference/guides/04-attachments-and-multipart.html
---

{% raw %}
# Attachments & Multipart Emails

Complete guide to sending files, inline images, and complex MIME structures with both CID attachments and CDN-hosted images.

## Table of Contents

1. [Multipart MIME Structure](#multipart-mime-structure)
2. [File Attachments](#file-attachments)
3. [Inline Images (CID)](#inline-images-cid)
4. [CDN-Hosted Images](#cdn-hosted-images)
5. [Complete Examples](#complete-examples)

## Multipart MIME Structure

### MIME Message Anatomy

```
Content-Type: multipart/mixed; boundary="BOUNDARY_OUTER"

--BOUNDARY_OUTER
Content-Type: multipart/related; boundary="BOUNDARY_INNER"

--BOUNDARY_INNER
Content-Type: text/html; charset=UTF-8

<html><body><img src="cid:logo" /></body></html>

--BOUNDARY_INNER
Content-Type: image/png
Content-ID: <logo>
Content-Disposition: inline

[Binary image data]

--BOUNDARY_INNER--

--BOUNDARY_OUTER
Content-Type: application/pdf
Content-Disposition: attachment; filename="invoice.pdf"

[Binary PDF data]

--BOUNDARY_OUTER--
```

### Implementation

**File: `pkg/mail/multipart.go`**

```go
package mail

import (
    "bytes"
    "encoding/base64"
    "fmt"
    "io"
    "mime/multipart"
    "net/textproto"
    "strings"
)

// MultipartBuilder builds complex MIME messages
type MultipartBuilder struct {
    outerBoundary string
    innerBoundary string
}

// NewMultipartBuilder creates a new builder
func NewMultipartBuilder() *MultipartBuilder {
    return &MultipartBuilder{
        outerBoundary: generateBoundary(),
        innerBoundary: generateBoundary(),
    }
}

// Build creates complete multipart message
func (mb *MultipartBuilder) Build(email Email) ([]byte, error) {
    var buf bytes.Buffer

    // Create outer multipart writer (mixed - for attachments)
    outerWriter := multipart.NewWriter(&buf)
    outerWriter.SetBoundary(mb.outerBoundary)

    // Find inline vs regular attachments
    inlineAttachments, regularAttachments := mb.categorizeAttachments(email.Attachments)

    // If we have inline images, use multipart/related
    if len(inlineAttachments) > 0 {
        relatedPart, err := outerWriter.CreatePart(textproto.MIMEHeader{
            "Content-Type": {fmt.Sprintf("multipart/related; boundary=\"%s\"", mb.innerBoundary)},
        })
        if err != nil {
            return nil, err
        }

        innerWriter := multipart.NewWriter(relatedPart)
        innerWriter.SetBoundary(mb.innerBoundary)

        // Add HTML body
        if err := mb.addHTMLPart(innerWriter, email.Body); err != nil {
            return nil, err
        }

        // Add inline images
        for _, att := range inlineAttachments {
            if err := mb.addInlineAttachment(innerWriter, att); err != nil {
                return nil, err
            }
        }

        innerWriter.Close()
    } else {
        // No inline images, just HTML
        if err := mb.addHTMLPart(outerWriter, email.Body); err != nil {
            return nil, err
        }
    }

    // Add regular attachments
    for _, att := range regularAttachments {
        if err := mb.addRegularAttachment(outerWriter, att); err != nil {
            return nil, err
        }
    }

    outerWriter.Close()

    return buf.Bytes(), nil
}

// categorizeAttachments separates inline and regular attachments
func (mb *MultipartBuilder) categorizeAttachments(attachments []Attachment) (inline, regular []Attachment) {
    for _, att := range attachments {
        if att.Inline && att.ContentID != "" {
            inline = append(inline, att)
        } else {
            regular = append(regular, att)
        }
    }
    return
}

// addHTMLPart adds the HTML body
func (mb *MultipartBuilder) addHTMLPart(w *multipart.Writer, htmlBody string) error {
    part, err := w.CreatePart(textproto.MIMEHeader{
        "Content-Type":              {"text/html; charset=UTF-8"},
        "Content-Transfer-Encoding": {"quoted-printable"},
    })
    if err != nil {
        return err
    }

    _, err = part.Write([]byte(htmlBody))
    return err
}

// addInlineAttachment adds inline image with Content-ID
func (mb *MultipartBuilder) addInlineAttachment(w *multipart.Writer, att Attachment) error {
    headers := textproto.MIMEHeader{}
    headers.Set("Content-Type", att.ContentType)
    headers.Set("Content-Transfer-Encoding", "base64")
    headers.Set("Content-ID", fmt.Sprintf("<%s>", att.ContentID))
    headers.Set("Content-Disposition", "inline")

    part, err := w.CreatePart(headers)
    if err != nil {
        return err
    }

    // Encode to base64
    encoder := base64.NewEncoder(base64.StdEncoding, part)
    _, err = encoder.Write(att.Data)
    if err != nil {
        return err
    }

    return encoder.Close()
}

// addRegularAttachment adds file attachment
func (mb *MultipartBuilder) addRegularAttachment(w *multipart.Writer, att Attachment) error {
    headers := textproto.MIMEHeader{}
    headers.Set("Content-Type", att.ContentType)
    headers.Set("Content-Transfer-Encoding", "base64")
    headers.Set("Content-Disposition", fmt.Sprintf("attachment; filename=\"%s\"", att.Filename))

    part, err := w.CreatePart(headers)
    if err != nil {
        return err
    }

    // Encode to base64
    encoder := base64.NewEncoder(base64.StdEncoding, part)
    _, err = encoder.Write(att.Data)
    if err != nil {
        return err
    }

    return encoder.Close()
}

// generateBoundary creates a MIME boundary string
func generateBoundary() string {
    return fmt.Sprintf("====Boundary_%s====", randomString(32))
}
```

## File Attachments

### Adding PDF Attachments

```go
// Example: Send invoice with PDF
func SendInvoice(mailService *mail.Service, user User, pdfData []byte) error {
    return mailService.Send(mail.Email{
        To:      []string{user.Email},
        Subject: "Your Invoice",
        Body:    "<h1>Invoice Attached</h1><p>Thank you for your purchase.</p>",
        Attachments: []mail.Attachment{
            {
                Filename:    fmt.Sprintf("invoice_%s.pdf", user.ID),
                ContentType: "application/pdf",
                Data:        pdfData,
                Inline:      false,
            },
        },
    })
}
```

### Adding Multiple Files

```go
// Example: Send multiple attachments
attachments := []mail.Attachment{
    {
        Filename:    "contract.pdf",
        ContentType: "application/pdf",
        Data:        contractPDF,
    },
    {
        Filename:    "terms.pdf",
        ContentType: "application/pdf",
        Data:        termsPDF,
    },
    {
        Filename:    "receipt.xlsx",
        ContentType: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
        Data:        excelData,
    },
}

mailService.Send(mail.Email{
    To:          []string{user.Email},
    Subject:     "Documents Attached",
    Body:        documentEmailHTML,
    Attachments: attachments,
})
```

### Content Type Reference

```go
var ContentTypes = map[string]string{
    "pdf":  "application/pdf",
    "doc":  "application/msword",
    "docx": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
    "xls":  "application/vnd.ms-excel",
    "xlsx": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
    "csv":  "text/csv",
    "txt":  "text/plain",
    "zip":  "application/zip",
    "png":  "image/png",
    "jpg":  "image/jpeg",
    "gif":  "image/gif",
    "svg":  "image/svg+xml",
}

// GetContentType returns MIME type for file extension
func GetContentType(filename string) string {
    ext := strings.ToLower(filepath.Ext(filename))
    ext = strings.TrimPrefix(ext, ".")

    if ct, ok := ContentTypes[ext]; ok {
        return ct
    }
    return "application/octet-stream" // Default
}
```

## Inline Images (CID)

### Embedding Logo with CID

**File: `pkg/mail/assets.go`**

```go
package mail

import (
    "embed"
    "fmt"
)

//go:embed assets/*
var assetsFS embed.FS

// AssetManager handles embedded assets
type AssetManager struct {
    cache map[string][]byte
}

// NewAssetManager creates asset manager
func NewAssetManager() (*AssetManager, error) {
    manager := &AssetManager{
        cache: make(map[string][]byte),
    }

    // Preload common assets
    if err := manager.preload(); err != nil {
        return nil, err
    }

    return manager, nil
}

// preload loads common assets into memory
func (am *AssetManager) preload() error {
    commonAssets := []string{
        "logo.png",
        "header_bg.png",
        "footer_bg.png",
    }

    for _, asset := range commonAssets {
        data, err := assetsFS.ReadFile("assets/" + asset)
        if err != nil {
            continue // Skip missing assets
        }
        am.cache[asset] = data
    }

    return nil
}

// Get returns asset data
func (am *AssetManager) Get(name string) ([]byte, error) {
    if data, ok := am.cache[name]; ok {
        return data, nil
    }

    data, err := assetsFS.ReadFile("assets/" + name)
    if err != nil {
        return nil, fmt.Errorf("asset not found: %s", name)
    }

    am.cache[name] = data
    return data, nil
}

// GetAttachment returns asset as email attachment
func (am *AssetManager) GetAttachment(name, contentID string) (mail.Attachment, error) {
    data, err := am.Get(name)
    if err != nil {
        return mail.Attachment{}, err
    }

    return mail.Attachment{
        Filename:    name,
        ContentType: GetContentTypeFromFilename(name),
        ContentID:   contentID,
        Data:        data,
        Inline:      true,
    }, nil
}
```

### Using CID Images in Templates

**Template: `templates/welcome.html`**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Welcome</title>
</head>
<body>
    <div style="text-align: center;">
        <!-- Reference inline image via CID -->
        <img src="cid:logo" alt="Logo" width="200" />
    </div>

    <h1>Welcome, {{.Name}}!</h1>

    <div style="background: url('cid:header_bg') no-repeat;">
        <p>Your content here</p>
    </div>
</body>
</html>
```

### Sending with CID Attachments

```go
// Example: Send email with embedded logo
func SendWelcomeWithLogo(mailService *mail.Service, assetManager *mail.AssetManager, user User) error {
    // Get logo as inline attachment
    logoAttachment, err := assetManager.GetAttachment("logo.png", "logo")
    if err != nil {
        return err
    }

    // Render template
    htmlBody, err := mailService.RenderTemplate("welcome", map[string]interface{}{
        "Name": user.Name,
    })
    if err != nil {
        return err
    }

    // Send with inline logo
    return mailService.Send(mail.Email{
        To:      []string{user.Email},
        Subject: "Welcome!",
        Body:    htmlBody,
        Attachments: []mail.Attachment{
            logoAttachment,
        },
    })
}
```

### CID vs Base64 Comparison

| Method | Email Size | Compatibility | Best For |
|--------|-----------|---------------|----------|
| **CID Attachments** | Larger (MIME headers) | Excellent | Logos, repeated images |
| **Base64 Inline** | Very Large | Good | Small icons, single use |
| **CDN URLs** | Smallest | Requires internet | Large images, tracking pixels |

## CDN-Hosted Images

### Using External Images

**Template: `templates/newsletter.html`**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
</head>
<body>
    <!-- CDN-hosted logo (no attachment needed) -->
    <img src="https://cdn.example.com/emails/logo.png" alt="Logo" width="200" />

    <h1>{{.Title}}</h1>

    <!-- Large promotional image from CDN -->
    <img src="https://cdn.example.com/promos/{{.PromoID}}.jpg"
         alt="{{.PromoTitle}}"
         style="max-width: 100%;" />

    <!-- Tracking pixel -->
    <img src="https://analytics.example.com/track/{{.EmailID}}"
         width="1"
         height="1"
         style="display:none;" />
</body>
</html>
```

### Best Practices for CDN Images

```go
// CDN URL helper
type CDNHelper struct {
    BaseURL string
}

func (h *CDNHelper) ImageURL(path string) string {
    return fmt.Sprintf("%s/emails/%s", h.BaseURL, path)
}

func (h *CDNHelper) PromoImageURL(promoID string) string {
    return fmt.Sprintf("%s/promos/%s.jpg", h.BaseURL, promoID)
}

// Usage in template data
templateData := map[string]interface{}{
    "Title":    "Summer Sale",
    "LogoURL":  cdnHelper.ImageURL("logo.png"),
    "PromoURL": cdnHelper.PromoImageURL("summer-2024"),
}
```

### Hybrid Approach

Use CID for critical branding, CDN for content:

```html
<body>
    <!-- Critical logo: CID (works offline) -->
    <img src="cid:logo" alt="Company Logo" />

    <!-- Content images: CDN (smaller email, trackable) -->
    <img src="https://cdn.example.com/newsletter/banner.jpg" />

    <!-- Social icons: CDN (frequently updated) -->
    <img src="https://cdn.example.com/icons/twitter.png" />
</body>
```

## Complete Examples

### Example 1: Invoice with PDF and Logo

```go
func SendInvoiceEmail(service *mail.Service, invoice Invoice) error {
    // Generate PDF
    pdfData, err := generateInvoicePDF(invoice)
    if err != nil {
        return err
    }

    // Get logo asset
    assetManager, _ := mail.NewAssetManager()
    logoAttachment, _ := assetManager.GetAttachment("logo.png", "logo")

    // Render template
    htmlBody, err := service.RenderTemplate("invoice", map[string]interface{}{
        "InvoiceNumber": invoice.Number,
        "Amount":        invoice.Total,
        "DueDate":       invoice.DueDate,
    })
    if err != nil {
        return err
    }

    // Send email
    return service.Send(mail.Email{
        To:      []string{invoice.CustomerEmail},
        Subject: fmt.Sprintf("Invoice #%s", invoice.Number),
        Body:    htmlBody,
        Attachments: []mail.Attachment{
            logoAttachment, // Inline CID logo
            {
                Filename:    fmt.Sprintf("invoice_%s.pdf", invoice.Number),
                ContentType: "application/pdf",
                Data:        pdfData,
                Inline:      false, // Regular attachment
            },
        },
    })
}
```

### Example 2: Newsletter with Mixed Images

```go
func SendNewsletter(service *mail.Service, newsletter Newsletter) error {
    // CDN URLs for large content images
    cdnHelper := &mail.CDNHelper{
        BaseURL: "https://cdn.example.com",
    }

    // Asset manager for branding
    assetManager, _ := mail.NewAssetManager()
    logoAttachment, _ := assetManager.GetAttachment("logo.png", "logo")
    headerAttachment, _ := assetManager.GetAttachment("newsletter_header.png", "header")

    // Template data
    data := map[string]interface{}{
        "Title":         newsletter.Title,
        "MainImageURL":  cdnHelper.ImageURL(fmt.Sprintf("newsletters/%s.jpg", newsletter.ID)),
        "PromoImageURL": cdnHelper.PromoImageURL(newsletter.PromoID),
    }

    htmlBody, _ := service.RenderTemplate("newsletter", data)

    return service.Send(mail.Email{
        To:      newsletter.Recipients,
        Subject: newsletter.Subject,
        Body:    htmlBody,
        Attachments: []mail.Attachment{
            logoAttachment,
            headerAttachment,
        },
    })
}
```

### Example 3: Password Reset (No Attachments)

```go
func SendPasswordReset(service *mail.Service, user User, code string) error {
    // Simple email, no attachments needed
    // Use CDN for logo to keep email small
    data := map[string]interface{}{
        "Name":    user.Name,
        "Code":    code,
        "LogoURL": "https://cdn.example.com/emails/logo.png",
    }

    return service.SendTemplate(mail.TemplateEmail{
        To:           []string{user.Email},
        Subject:      "Password Reset Code",
        TemplateName: "password_reset",
        Data:         data,
    })
}
```

## Performance Considerations

### Attachment Size Limits

```go
const (
    MaxAttachmentSize = 25 * 1024 * 1024 // 25 MB per attachment
    MaxTotalSize      = 25 * 1024 * 1024 // 25 MB total email size
)

// ValidateAttachments checks size limits
func ValidateAttachments(attachments []Attachment) error {
    var totalSize int64

    for _, att := range attachments {
        size := int64(len(att.Data))

        if size > MaxAttachmentSize {
            return fmt.Errorf("attachment too large: %s (%d MB)",
                att.Filename,
                size/1024/1024)
        }

        totalSize += size
    }

    if totalSize > MaxTotalSize {
        return fmt.Errorf("total email size too large: %d MB", totalSize/1024/1024)
    }

    return nil
}
```

## Next Steps

Continue to **[Security & Rate Limiting](05-security-and-rate-limiting.md)** to protect your email system.
{% endraw %}
