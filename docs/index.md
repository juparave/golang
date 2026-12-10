# Go

[go-intersect lib](https://github.com/juliangruber/go-intersect/blob/master/intersect.go)

## Vim-Go

- [Vim-go](vimgo.md)
- [Vim tips](vimtips.md)
- [Vim Slices](slices.md)

### Web servers

- [fiber](fiber.md)
- [http](http.md)

### Config

- [Set app config with env variables and json file](config.md)

### Mail

- [Email System Reference](email-system-reference/README.md)
- [net/smtp](net_smtp.md)

### Tests

[Tests](tests.md)

### Templates

[Practical Go Lessons. Chap32 Templates](https://www.practical-go-lessons.com/chap-32-templates)

- [html Templates](html_templates.md)

### Databases

[gorm](gorm.md)
[pocketbase](pocketbase.md)

### Strings

[Go strings handling overview](https://yourbasic.org/golang/string-functions-reference-cheat-sheet/)

### Dates

[Dates](dates.md)

### Enums

[Using Enums (and Enum Types) in Golang](https://www.sohamkamani.com/golang/enums/)

### JSON

Print struct in json format

```go
var lead models.Lead
jsonData, err := json.MarshalIndent(lead, "", "    ")
if err != nil {
    return err
}
fmt.Println(string(jsonData))
```

### Constants

Use CamelCase to name constants, use capital letter to export outside package

```go
const (
	AuthURL      = "https://api.someservice.com/api/v1/auth"
	DialURL      = "https://api.someservice.com/api/v1/calls/dial"
    /// These constants should be stored in environment variables
	clientID     = "CLIENTSTRING"
	clientSecret = "CLIENTSECRET"
)
```

### Excelize

Handle `xlsx` files with [Excelize](https://xuri.me/excelize/en/)

### Stripe

Simple `stripe` guide to handle subscription, in work [tips](stripe.md)

- [Styling](styles.md)
