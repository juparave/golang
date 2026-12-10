---
title: "net/smtp Basics"
parent: "Email"
nav_order: 1
redirect_from:
  - /net_smtp.html
---

# Sending mail with `net/smtp`

The `net/smtp` package in Go provides a simple way to send email messages over
the Simple Mail Transfer Protocol (SMTP). This package is included in the
standard library, so no external dependencies are required.

## Basic usage

Here is a basic example of how to send an email using the `net/smtp` package:

```go
package main

import (
    "net/smtp"
    "strings"
)

func main() {
    // Set up SMTP connection
    smtpHost := "smtp.example.com"
    smtpPort := "587"
    auth := smtp.PlainAuth("", "user@example.com", "password", smtpHost)

    // Set up email headers and content
    from := "user@example.com"
    to := []string{"recipient@example.com"}
    // Headers end with a blank line (CRLF CRLF); everything after it is the body.
    headers := "From: " + from + "\r\n" +
        "To: " + strings.Join(to, ", ") + "\r\n" +
        "Subject: Hello from Go\r\n" +
        "\r\n"
    body := "This is a test email sent from Go.\r\n"

    // Send the email
    err := smtp.SendMail(smtpHost+":"+smtpPort, auth, from, to, []byte(headers+body))
    if err != nil {
        panic(err)
    }
}
```

In this example, we first set up the SMTP connection by specifying the SMTP
server hostname, port number, and authentication credentials. We then build the
message: headers, a blank line, then the body. Finally, we use the
`smtp.SendMail` function to send the email. `SendMail` upgrades the connection
with STARTTLS when the server offers it (port 587); for implicit TLS (port 465)
dial with `tls.Dial` and use `smtp.NewClient` instead.

{: .note }
The `to` slice is the SMTP *envelope*: who actually receives the message. The
`To:` header is only what recipients see. That is how BCC works: an address in
the envelope but not in any header.

## Sending to Multiple Recipients

To send an email to multiple recipients, simply pass a slice of email addresses
to the to parameter of the smtp.SendMail function:

```go
to := []string{"recipient1@example.com", "recipient2@example.com", "recipient3@example.com"}
err := smtp.SendMail(smtpHost+":"+smtpPort, auth, from, to, []byte(headers+body))
```

Trim the addresses first: a stray space makes the server reject the `RCPT TO`
command (RFC 5321 doesn't allow whitespace in addresses).

```go
to := []string{" recipient1@example.com ", "recipient2@example.com", " recipient3@example.com "}
for i, addr := range to {
    to[i] = strings.TrimSpace(addr)
}
err := smtp.SendMail(smtpHost+":"+smtpPort, auth, from, to, []byte(headers+body))
```

## Formatting the Email Body

The `smtp.SendMail` function expects the email body to be in the format of a byte
slice containing the email headers followed by a blank line and the email
content. To send an HTML email, include the appropriate `Content-Type` header in
the email headers:

```go
subject := "Hello from Go"
body := "<html><body><h1>This is an HTML email sent from Go.</h1></body></html>"
headers := fmt.Sprintf("From: %s\r\nTo: %s\r\nSubject: %s\r\nMIME-Version: 1.0\r\nContent-Type: text/html; charset=\"UTF-8\"\r\n\r\n",
    from, strings.Join(to, ", "), mime.QEncoding.Encode("utf-8", subject))
err := smtp.SendMail(smtpHost+":"+smtpPort, auth, from, to, []byte(headers+body))
```

Headers must be ASCII. `mime.QEncoding.Encode` turns a subject like
`Tu contraseña` into `=?utf-8?q?Tu_contrase=C3=B1a?=` and leaves plain ASCII
untouched. For a display name with accents in `From:`, build the header with
`(&mail.Address{Name: "Peña", Address: from}).String()` from `net/mail`, which
encodes it for you.

If rendering an html template:

```go
// hold the body of the email
var body bytes.Buffer

// Parse the html template
tmpl, err := template.ParseFS(templates, "templates/"+m.TemplateName+".html")
if err != nil {
    app.ErrorLog.Println("Error parsing template:", err)
    return err
}

// Render the template with the given data
err = tmpl.Execute(&body, m.TemplateCtx)
if err != nil {
    app.ErrorLog.Println("Error executing template:", err)
    return err
}

from := "user@example.com"
fromHeader := fmt.Sprintf("From: Example User <%s>\r\n", from)
to := []string{"recipient@example.com"}
for i, addr := range to {
    // clear whitespaces from to's list
    to[i] = strings.TrimSpace(addr)
}
toHeader := fmt.Sprintf("To: %s\r\n", strings.Join(to, ", "))
subject := "Hello from go"
subjectHeader := "Subject: " + mime.QEncoding.Encode("utf-8", subject) + "\r\n"
mimeHeader := "MIME-Version: 1.0\r\nContent-Type: text/html; charset=\"UTF-8\"\r\n\r\n"
msg := []byte(fromHeader + toHeader + subjectHeader + mimeHeader + body.String())

// Send the email
err = smtp.SendMail(smtpHost+":"+smtpPort, auth, from, to, msg)
if err != nil {
    app.ErrorLog.Println("Error sending email:", err)
    return err
}
```


## Email Attachments

In order to send an email with attachments, you need to create a MIME
`multipart/mixed` message: the first part is the body, the next parts are the
files. Here's an example code that shows how to send an email with a PDF file
as an attachment:

{: .warning }
Don't use `multipart.Writer.FormDataContentType()` for email. It returns
`multipart/form-data`, which is for HTTP uploads, and many mail clients will not
display it. Write `multipart/mixed` yourself with `Boundary()`.

```go
// Set up SMTP connection
smtpHost := app.Email.Host
smtpPort := app.Email.Port
auth := smtp.PlainAuth("",
    app.Email.Account,
    app.Email.Password,
    smtpHost)

// Create a new buffer for the email
var emailBuffer bytes.Buffer

// Create a multipart writer
multipartWriter := multipart.NewWriter(&emailBuffer)

// Set up email headers and content
from := app.Email.Account
fromHeader := fmt.Sprintf("From: Example User <%s>\r\n", from)
// Set the toAddresses address
toAddresses := strings.Split(m.To, ",")
for i, address := range toAddresses {
    toAddresses[i] = strings.TrimSpace(address)
}
toHeader := fmt.Sprintf("To: %s\r\n", strings.Join(toAddresses, ", "))
// Email Subject (encoded: headers must be ASCII)
subject := "Subject: " + mime.QEncoding.Encode("utf-8", m.Subject) + "\r\n"
// Set mime header: multipart/mixed, with the writer's boundary
mimeHeader := "MIME-Version: 1.0\r\nContent-Type: multipart/mixed; boundary=\"" + multipartWriter.Boundary() + "\"\r\n\r\n"
// Concatenate to create mail headers
headers := fromHeader + toHeader + subject + mimeHeader

// write the headers to the buffer
emailBuffer.WriteString(headers)

// Create a new part for the html body
htmlPart, err := multipartWriter.CreatePart(
    textproto.MIMEHeader{
        "Content-Type":              {"text/html; charset=UTF-8"},
        "Content-Transfer-Encoding": {"quoted-printable"},
    })
if err != nil {
    app.ErrorLog.Println("Error creating html part:", err)
    return err
}
// SMTP lines may not exceed 998 characters; quoted-printable wraps them.
htmlWriter := quotedprintable.NewWriter(htmlPart)

// Register the custom template function before parsing the template
tmpl := template.New(fmt.Sprintf("%s.html", m.TemplateName)).Funcs(template.FuncMap{
    "safeHTML": safeHTML,
})

// Render HTML template
tmpl, err = tmpl.ParseFS(templates, "templates/"+m.TemplateName+".html")
if err != nil {
    app.ErrorLog.Println("Error parsing template:", err)
    return err
}

// Render the template with the given data
err = tmpl.Execute(htmlWriter, m.TemplateCtx)
if err != nil {
    app.ErrorLog.Println("Error executing template:", err)
    return err
}
if err := htmlWriter.Close(); err != nil {
    return err
}

// Check if there's an attachment and add it to the email
if *m.Attachment != "" {
    // The attachment arrives base64 encoded: check that it decodes, then
    // send it re-encoded in 76-character lines, as the part header declares.
    attachmentData, err := base64.StdEncoding.DecodeString(*m.Attachment)
    if err != nil {
        app.ErrorLog.Println("Error decoding attachment:", err)
        return err
    }

    // set the filename that appears in the mail
    filename := "your_filename.pdf"
    attachmentPart, err := multipartWriter.CreatePart(textproto.MIMEHeader{
        "Content-Disposition":       {fmt.Sprintf(`attachment; filename="%s"`, filename)},
        "Content-Type":              {"application/pdf"}, // Set the appropriate content type based on the file
        "Content-Transfer-Encoding": {"base64"},
    })
    if err != nil {
        app.ErrorLog.Println("Error creating attachment part:", err)
        return err
    }

    // Write the attachment as base64, never as raw bytes, and only into its
    // part: anything written to emailBuffer directly lands outside the MIME
    // structure and corrupts the message.
    encoded := base64.StdEncoding.EncodeToString(attachmentData)
    for len(encoded) > 76 {
        if _, err := io.WriteString(attachmentPart, encoded[:76]+"\r\n"); err != nil {
            return err
        }
        encoded = encoded[76:]
    }
    if _, err := io.WriteString(attachmentPart, encoded+"\r\n"); err != nil {
        app.ErrorLog.Println("Error writing attachment to email:", err)
        return err
    }
}

// Close the multipart writer
err = multipartWriter.Close()
if err != nil {
    app.ErrorLog.Println("Error closing multipart writer:", err)
    return err
}

// Send the email
err = smtp.SendMail(smtpHost+":"+smtpPort, auth, from, toAddresses, emailBuffer.Bytes())
if err != nil {
    app.ErrorLog.Println("Error sending email:", err)
    return err
}

```

Imports used above: `bytes`, `encoding/base64`, `fmt`, `html/template`, `io`,
`mime`, `mime/multipart`, `mime/quotedprintable`, `net/smtp`, `net/textproto`,
`strings`.

## Going further

For a plain-text alternative, inline images (`cid:` logos) and one shared layout
for every transactional email, see
[One Layout, Many Emails](content-struct-emails.html). For the full production
setup (queue, retries, providers), see the
[Email System Reference](system-reference/).
