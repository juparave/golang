---
title: "One Layout, Many Emails"
parent: "Email"
nav_order: 3
---

{% raw %}

# One layout, many emails: the content-struct pattern

Most apps start with a template file per email: `welcome.html`, `password_reset.html`,
each with its own copy of the header, footer, button styles and fallback link. After a
dozen of them, they drift apart: different colors, different spacing, a template that
reads `{{.FirstName}}` while the handler passes `Name`, and no plain-text version at all.

This pattern replaces them with **one HTML layout** and **one Go struct** that describes
what an email says. Each email becomes a small function that fills the struct. The same
struct renders the HTML and the plain text, so the two versions can never disagree.

```
handler ──Send(to, subject, "welcome", data)──▶ builder("welcome")(data) ──▶ Email{...}
                                                                               │
                                              layout.html ◀── html/template ───┤
                                              Email.Text() ◀───────────────────┘
                                                     │
                              multipart/alternative ─┴─ text/plain + multipart/related(html + logo)
```

## When to use it

- Transactional email: verification, password reset, invitations, receipts, billing notices.
- You want every email to look alike and to change the design in one place.
- You want a real plain-text part (spam filters and some readers like it) without writing it twice.

It is not meant for marketing newsletters with free-form layouts. Those belong in an email builder.

## 1. The content struct

The struct holds every block an email *can* have. The layout shows only the ones that are set.

```go
package mail

// Email is what one message says. The shared layout and the plain-text
// version are both made from it.
type Email struct {
	Subject   string // for <title>; the caller's subject is what's sent
	Preheader string // the inbox preview line

	Status string // optional status pill, always in words ("Payment approved")
	Tone   Tone

	Title    string
	Greeting string     // "Hi, Maria,"
	Lead     string     // the first paragraph says what happened
	Paras    [][]string // more paragraphs, as lines

	Rows    []Row  // optional summary table: label / value
	Message string // optional quoted free text (contact form)
	Steps   []Step // optional numbered list
	Alert   string // optional important notice

	Button, Link string // one action, or none

	Note        string // what happens next, or what to do if this wasn't you
	Signature   []string
	Why         string // why this person gets this email
	Unsubscribe string // optional opt-out link
	Personal    bool   // written by a person: don't say "automated message"
}

type Row struct {
	Label, Value string
	Big          bool // the amount, set larger
	Mono         bool // a credential to type exactly
}

type Step struct{ Title, Text string }

// Tone colors a status pill. The pill's text always names the status,
// so color is never the only signal.
type Tone struct{ Bg, Fg string }

var (
	ToneSuccess = Tone{"#e3f5ec", "#11603f"}
	ToneDanger  = Tone{"#fdeaea", "#a3261b"}
)
```

Two fields pay off more than they look:

- **`Preheader`** is the grey line next to the subject in the inbox. Without it, clients show
  whatever text comes first, which is often "View in browser" or the logo's alt text.
- **`Why`** ("You're getting this because you created an account") answers the reader's first
  question and lowers spam complaints.

## 2. One builder per email

Keep the template *names* your handlers already use and map each to a builder. Call sites
don't change, and a missing key in `data` can't print `<no value>` because builders read with
a helper that returns `""`.

```go
type data map[string]interface{}

// s returns the first non-empty value among keys, so old and new
// key names both work while callers migrate.
func (d data) s(keys ...string) string {
	for _, k := range keys {
		if v, ok := d[k]; ok && v != nil {
			if s := strings.TrimSpace(fmt.Sprint(v)); s != "" {
				return s
			}
		}
	}
	return ""
}

var builders = map[string]func(d data) Email{
	"password_reset":   passwordReset,
	"payment_approved": paymentApproved,
	// ...
}

func passwordReset(d data) Email {
	expires := firstNonEmpty(d.s("ExpiresIn"), "1 hour")
	return Email{
		Preheader: "The link expires in " + expires + ".",
		Title:     "Create a new password",
		Greeting:  hello(d.s("FirstName", "Name")), // accepts the old key too
		Lead:      "We got a request to change your account's password.",
		Button:    "Create password", Link: d.s("ResetURL"),
		Note: "The link expires in " + expires + ". If you didn't ask for it, ignore this email: your password stays the same.",
		Why:  "You're getting this because someone asked to change this account's password.",
	}
}

func paymentApproved(d data) Email {
	return Email{
		Status: "Payment approved", Tone: ToneSuccess,
		Title:  "Your payment was approved",
		Rows: rows( // rows() drops entries whose Value is empty
			Row{Label: "Unit", Value: d.s("Unit")},
			Row{Label: "Period", Value: Period(d.s("Period"))}, // "2026-11" → "November 2026"
			Row{Label: "Amount", Value: Money(d.s("Amount")), Big: true},
		),
		Button: "See my payments", Link: d.url("/portal/payments/" + d.s("PaymentID")),
		Why:    "You're getting this because you registered a payment.",
	}
}
```

Formatting lives in Go (`Money`, `Period`, date helpers), not in template pipelines, so it is
unit-testable and identical in both versions.

**Copy guidelines:** the title says what happened ("Your payment was approved"), not the
category ("Payment notification"). The lead adds the one fact that matters. One button, named
for its action ("Create password", not "Click here"). The note says what happens next or what to
do if this wasn't them.

## 3. The layout

One `layout.html`, executed with an `Email`. Email HTML has its own rules:

- **Tables for layout, inline styles for everything.** Gmail drops `<style>` in some contexts and
  Outlook (Word engine) ignores most CSS. Use `<style>` only for small-screen tweaks with `!important`.
- **Bulletproof button:** a `<td bgcolor>` holding a padded `<a>`, so the button still shows
  where `background` on links is stripped.
- **Max width 560–600px**, wrapped in an MSO conditional table for Outlook.
- **No web fonts, no SVG, no background images.** Use a system font stack and PNG.
- **`<meta name="color-scheme" content="light">`**, and give images a background that survives
  clients that recolor emails in dark mode.
- **Hidden preheader** padded with `&#8203;&nbsp;` so body text doesn't leak into the preview.

```html
<div style="display:none;max-height:0;overflow:hidden;mso-hide:all;">{{.Preheader}}&#8203;&nbsp;&#8203;&nbsp;</div>
...
{{if .Status}}<td bgcolor="{{.Tone.Bg}}" style="border-radius:999px;padding:5px 12px;color:{{.Tone.Fg}};font-weight:700;">{{.Status}}</td>{{end}}
<h1 style="margin:0;font-size:30px;line-height:36px;">{{.Title}}</h1>
{{if .Greeting}}<p>{{.Greeting}}</p>{{end}}
{{if .Lead}}<p>{{.Lead}}</p>{{end}}

{{if .Rows}}<table role="presentation" width="100%">
{{range $i, $r := .Rows}}<tr>
  <td style="{{if $i}}border-top:1px solid #dfe6ef;{{end}}color:#55637a;">{{.Label}}</td>
  <td align="right" style="{{if $i}}border-top:1px solid #dfe6ef;{{end}}font-weight:700;{{if .Big}}font-size:20px;{{end}}">{{.Value}}</td>
</tr>{{end}}
</table>{{end}}

{{if .Link}}<table role="presentation" cellpadding="0" cellspacing="0"><tr>
  <td bgcolor="#0b5f86" style="border-radius:12px;">
    <a href="{{.Link}}" style="display:inline-block;padding:15px 30px;color:#ffffff;text-decoration:none;font-weight:700;">{{.Button}}</a>
  </td></tr></table>{{end}}

{{if and .Link .ShowLink}}<p>Button not working? Copy this link:<br><a href="{{.Link}}">{{.Link}}</a></p>{{end}}
<p style="font-size:13px;">{{.Why}}{{if not .Personal}}<br>Automated message{{end}}</p>
```

A method on the struct is callable from the template (`.ShowLink`). Use it to hide the
copy-the-link fallback for `mailto:` buttons:

```go
func (e Email) ShowLink() bool { return !strings.HasPrefix(e.Link, "mailto:") }
```

Parse it once with `go:embed` and `html/template`, which escapes every field (names, account
names and messages are user input). Color values in `style` attributes pass through the CSS
sanitizer. If one renders as `ZgotmplZ`, the value was rejected.

```go
//go:embed templates/layout.html
var layoutHTML string

var layout = template.Must(template.New("layout").Funcs(template.FuncMap{
	"inc": func(i int) int { return i + 1 }, // 1-based step numbers
}).Parse(layoutHTML))
```

## 4. The plain-text version, from the same struct

```go
func (e Email) Text() string {
	var t strings.Builder
	line := func(s string) {
		if s != "" {
			t.WriteString(s + "\n\n")
		}
	}
	line(e.Title)
	line(e.Greeting)
	line(e.Lead)
	for _, r := range e.Rows {
		t.WriteString("- " + r.Label + ": " + r.Value + "\n")
	}
	if e.Link != "" {
		t.WriteString("\n" + e.Button + ":\n" + strings.TrimPrefix(e.Link, "mailto:") + "\n\n")
	}
	line(e.Note)
	t.WriteString("--\n" + e.Why + "\n")
	return t.String()
}
```

## 5. Sending: text + HTML + inline logo

The logo travels **inside** the message as a `cid:` image. It shows even when the client
blocks remote images, and nothing is fetched when the email is opened, so there's no tracking pixel.
The correct nesting is:

```
multipart/alternative
├── text/plain                       ← Email.Text()
└── multipart/related; type="text/html"
    ├── text/html                    ← <img src="cid:mark">
    └── image/png  Content-ID: <mark>, Content-Disposition: inline
```

Wrap the whole thing in `multipart/mixed` only if you also attach files (PDF invoices). Clients pick the
*last* alternative they can display, so HTML goes after text.

```go
//go:embed assets/mark.png
var markPNG []byte

var inlineImages = []struct {
	cid, file string
	data      []byte
}{{"mark", "logo.png", markPNG}}

type Message struct {
	To, Subject, HTML, Text, ReplyTo, BCC string // BCC only goes in the envelope
}

func compose(m Message, from, fromAddress string, now time.Time) ([]byte, error) {
	var b bytes.Buffer
	h := func(k, v string) { fmt.Fprintf(&b, "%s: %s\r\n", k, v) }
	h("From", from) // build with (&mail.Address{Name, Address}).String(): it encodes accents
	h("To", m.To)
	h("Subject", mime.QEncoding.Encode("utf-8", m.Subject)) // raw UTF-8 subjects get mangled
	h("Date", now.Format(time.RFC1123Z))
	h("Message-ID", messageID(fromAddress)) // <random@your-domain>; missing IDs hurt deliverability
	h("MIME-Version", "1.0")

	w := multipart.NewWriter(&b)
	h("Content-Type", `multipart/alternative; boundary="`+w.Boundary()+`"`)
	b.WriteString("\r\n")
	if err := writeText(w, "text/plain", m.Text); err != nil {
		return nil, err
	}
	if err := writeHTML(w, m.HTML); err != nil { // related part when cid: images are used
		return nil, err
	}
	return b.Bytes(), w.Close()
}

// writeHTML nests a multipart/related writer inside one part of w.
func writeHTML(w *multipart.Writer, html string) error {
	var inner bytes.Buffer
	rw := multipart.NewWriter(&inner)
	part, err := w.CreatePart(textproto.MIMEHeader{
		"Content-Type": {`multipart/related; type="text/html"; boundary="` + rw.Boundary() + `"`},
	})
	if err != nil {
		return err
	}
	if err := writeText(rw, "text/html", html); err != nil {
		return err
	}
	for _, img := range inlineImages {
		if !strings.Contains(html, `cid:`+img.cid+`"`) {
			continue // carry only the images this email shows
		}
		p, _ := rw.CreatePart(textproto.MIMEHeader{
			"Content-Type":              {`image/png; name="` + img.file + `"`},
			"Content-Transfer-Encoding": {"base64"},
			"Content-ID":                {"<" + img.cid + ">"},
			"Content-Disposition":       {`inline; filename="` + img.file + `"`},
		})
		writeBase64Lines(p, img.data) // 76-char lines, CRLF
	}
	if err := rw.Close(); err != nil {
		return err
	}
	_, err = part.Write(inner.Bytes())
	return err
}

func writeText(w *multipart.Writer, contentType, body string) error {
	part, err := w.CreatePart(textproto.MIMEHeader{
		"Content-Type":              {contentType + `; charset="UTF-8"`},
		"Content-Transfer-Encoding": {"quoted-printable"},
	})
	if err != nil {
		return err
	}
	q := quotedprintable.NewWriter(part)
	if _, err := io.WriteString(q, body); err != nil {
		return err
	}
	return q.Close()
}
```

{: .warning }
Don't use `multipart.Writer.FormDataContentType()` for email. It returns
`multipart/form-data`, which is for HTTP uploads. Write the `Content-Type` header yourself
with `w.Boundary()`.

**Images:** export the logo at 2× its display size (for example, 62×100 for a 31×50 slot)
and always set `width`/`height` attributes. Keep it small (under ~20 KB), because it ships in every email.

**Secrets:** messages that carry a credential (reset links, temporary passwords) should never be
BCC'd to an internal archive address.

## 6. Preview in the browser

A dev-only route renders each email with sample data. Browsers can't resolve `cid:`, so the
preview swaps those references for data URIs:

```go
func InlinePreviewImages(html []byte) []byte {
	for _, img := range inlineImages {
		uri := "data:image/png;base64," + base64.StdEncoding.EncodeToString(img.data)
		html = bytes.ReplaceAll(html, []byte(`"cid:`+img.cid+`"`), []byte(`"`+uri+`"`))
	}
	return html
}
```

To review every email at once, render each preview to PNG with headless Chrome:

```bash
for t in welcome password_reset payment_approved; do
  curl -s localhost:5000/preview/email/$t > $t.html
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
    --hide-scrollbars --window-size=640,1500 --screenshot=$PWD/$t.png file://$PWD/$t.html
done
```

Headless Chrome won't size a window below ~500px, so check the phone layout in a real
client (or a service like Litmus) before calling it done.

## 7. Tests worth having

```go
// Every email renders with no data and with full data, escapes user input,
// and never prints "<no value>".
func TestEveryEmailRenders(t *testing.T) {
	for name := range builders {
		for _, d := range []map[string]interface{}{nil, {"FirstName": "<b>x</b>"}} {
			html, text, err := RenderEmail(name, d)
			if err != nil || strings.Contains(html, "<b>x</b>") ||
				strings.Contains(html+text, "<no value>") {
				t.Fatalf("%s: %v", name, err)
			}
		}
	}
}

// The composed message parses and has the right MIME tree.
func TestComposeStructure(t *testing.T) {
	raw, _ := compose(Message{To: "a@example.com", Subject: "Ñandú", HTML: html, Text: text}, from, addr, time.Now())
	msg, _ := mail.ReadMessage(bytes.NewReader(raw))
	subject, _ := new(mime.WordDecoder).DecodeHeader(msg.Header.Get("Subject"))
	// walk the parts with multipart.NewReader and assert:
	// multipart/alternative, text/plain, multipart/related, text/html, image/png, Content-ID <mark>
	_ = subject
}
```

Also test the formatters (`Money("1234567.891") == "$1,234,567.89"`, `Period("2026-13")`
passes through unchanged).

## Migrating from per-file templates

1. Add the layout, the struct and `Text()`.
2. Write one builder per existing template name, reading the keys handlers already pass
   (accept old and new names with `d.s("FirstName", "Name")`).
3. Switch `Render` to `builders[name](data)` → layout. Keep the public API (`Send(to, subject, name, data)`).
4. Delete the old template files and render every email in the preview.
5. Fix the data mismatches the rewrite exposes. There are always some.

## Checklist

- [ ] Every email: title says what happened, one action, preheader, "why you get this"
- [ ] Status in words, never color alone
- [ ] Plain-text part generated from the same struct
- [ ] Logo embedded via `cid:`, 2× resolution, explicit size
- [ ] `Subject` and `From` name encoded, `Date` and `Message-ID` set
- [ ] Credentials never BCC'd
- [ ] Preview route for every email, all rendered and checked
- [ ] Checked once in Gmail, Outlook and Apple Mail, on a phone

{% endraw %}
