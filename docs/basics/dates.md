---
title: "Time & Dates"
parent: "Language Basics"
nav_order: 2
redirect_from:
  - /dates.html
---

# Time and Dates in Golang

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    var t time.Time
    fmt.Println(t)
    fmt.Println(t.IsZero())
}
```

output

    0001-01-01 00:00:00 +0000 UTC
    true

## Date format

Go layouts are written using the reference time

    Mon Jan 2 15:04:05 MST 2006

which is easy to remember as `01/02 03:04:05PM '06 -0700`: month 1, day 2,
hour 3 (15), minute 4, second 5, year 6, zone -7.

Prefer the predefined layouts over hand-written strings:

| Constant | Layout |
| :--- | :--- |
| `time.DateOnly` (Go 1.20+) | `2006-01-02` |
| `time.TimeOnly` (Go 1.20+) | `15:04:05` |
| `time.DateTime` (Go 1.20+) | `2006-01-02 15:04:05` |
| `time.RFC3339` | `2006-01-02T15:04:05Z07:00` |
| `time.Kitchen` | `3:04PM` |

```go
fmt.Println(time.Now().Format(time.DateOnly)) // 2026-12-10
```

## Handle zero dates

It's better to persist `NULL` than the zero date (`0001-01-01`). Use a pointer
(`*time.Time`) so the field can be `nil`:

```go
if lead.AssignmentDate != nil && lead.AssignmentDate.IsZero() {
	lead.AssignmentDate = nil
}
```

## Date parser

```go
// ParseDate converts a string 'yyyy-mm-dd' to a time.Time
func ParseDate(s string) time.Time {
	parsed, err := time.Parse(time.DateOnly, s)
	if err != nil {
		// defaults to current date
		return time.Now()
	}
	return parsed
}

// ParseDateF converts a string with defined format to a time.Time
func ParseDateF(s, format string) time.Time {
	parsed, err := time.Parse(format, s)
	if err != nil {
		// defaults to current date
		return time.Now()
	}
	return parsed
}
```

Parse in a specific location when the date string carries no zone information:

```go
// convert comp.Fecha to time.Time using the America/Mexico_City timezone
loc, err := time.LoadLocation("America/Mexico_City")
if err != nil {
	return err
}
fecha, err := time.ParseInLocation("2006-01-02T15:04:05", comp.Fecha, loc)
```

{: .note }
`LoadLocation` needs the system tz database. In minimal containers (scratch,
distroless) add `import _ "time/tzdata"` to embed it in the binary.
