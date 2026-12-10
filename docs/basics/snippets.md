---
title: "Snippets"
parent: "Language Basics"
nav_order: 1
---

# Snippets
{: .no_toc }

Small, frequently needed patterns.

1. TOC
{:toc}

## Pretty-print a struct as JSON

```go
var lead models.Lead
jsonData, err := json.MarshalIndent(lead, "", "    ")
if err != nil {
    return err
}
fmt.Println(string(jsonData))
```

## Constants

Use `CamelCase` for constant names; start with a capital letter to export them
outside the package.

```go
const (
	AuthURL = "https://api.someservice.com/api/v1/auth"
	DialURL = "https://api.someservice.com/api/v1/calls/dial"
)
```

{: .warning }
Secrets such as client IDs and client secrets don't belong in constants. Load
them from environment variables instead (see [App Configuration](config.md)).

## Enums

Go has no `enum` keyword; use a named type plus `iota`:

```go
type Status int

const (
	StatusPending Status = iota
	StatusActive
	StatusCanceled
)

func (s Status) String() string {
	return [...]string{"pending", "active", "canceled"}[s]
}
```

More: [Using Enums (and Enum Types) in Golang](https://www.sohamkamani.com/golang/enums/).

## Strings

- [Go strings handling overview](https://yourbasic.org/golang/string-functions-reference-cheat-sheet/)
- `strings.Cut` (Go 1.18+) splits once around a separator:

```go
key, value, found := strings.Cut("name=gopher", "=")
```

## Set intersection

Before generics this needed a library such as
[go-intersect](https://github.com/juliangruber/go-intersect). With the
`slices` package (Go 1.21+):

```go
func Intersect[T comparable](a, b []T) []T {
	var out []T
	for _, v := range a {
		if slices.Contains(b, v) && !slices.Contains(out, v) {
			out = append(out, v)
		}
	}
	return out
}
```

## Module housekeeping

```bash
go get github.com/a-h/generate         # add or upgrade a dependency
go get github.com/a-h/generate@none    # remove it
go mod tidy                            # drop unused requirements
```
