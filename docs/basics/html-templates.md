---
title: "HTML Templates"
parent: "Language Basics"
nav_order: 5
redirect_from:
  - /html_templates.html
---

# HTML Templates

See also [Practical Go Lessons, chapter 32: Templates](https://www.practical-go-lessons.com/chap-32-templates).

## Embed a directory

```go
package transcribe

import (
	"bytes"
	"embed"
	"html/template"
)

//go:embed templates/*
var templates embed.FS

func createChatDisplay(leftText, rightText string) (string, error) {
	type ChatMessage struct {
		Text   string
		IsLeft bool
	}

	var chatMessages []ChatMessage

	// Parse left text as vtt format and append to chatMessages with IsLeft set to true
	// Parse right text as vtt format and append to chatMessages with IsLeft set to false

	// Render HTML template with chatMessages
	t, err := template.ParseFS(templates, "templates/chat.html")
	if err != nil {
		return "", err
	}
	var buf bytes.Buffer
	err = t.Execute(&buf, chatMessages)
	if err != nil {
		return "", err
	}

	return buf.String(), nil
}
```

Add functions to parser.

```go
import (
    "html/template"
)

// Define a custom template function to mark content as safe HTML
func safeHTML(s string) template.HTML {
    return template.HTML(s)
}
```

{: .warning }
`template.HTML` turns off escaping. Only use it for content you trust or have
sanitized (for example with [bluemonday](https://github.com/microcosm-cc/bluemonday)); otherwise it opens an XSS hole.

With an embedded FS, register functions with `Funcs` **before** parsing:

```go
// Register the custom template function
t := template.New("chat.html").Funcs(template.FuncMap{
    "safeHTML": safeHTML,
})

// Parse your template
t, err := t.ParseFS(templates, "templates/chat.html")
if err != nil {
    // handle error
}
```

Simple html return from template

```go
//go:embed templates/*
var templates embed.FS

// PrivacyPolicy returns the Privacy Policy
func PrivacyPolicy(c *fiber.Ctx) error {
	page, err := templates.ReadFile("templates/privacy-policy.html")
	if err != nil {
		app.ErrorLog.Println(err)
		return err
	}

	// Set appropriate headers for HTML response
	c.Set(fiber.HeaderContentType, fiber.MIMETextHTMLCharsetUTF8)
	return c.Send(page)
}
```
