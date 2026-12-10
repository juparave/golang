---
title: "Testing"
parent: "Language Basics"
nav_order: 6
redirect_from:
  - /tests.html
---

# Testing

* [Structuring tests in Go](https://medium.com/@benbjohnson/structuring-tests-in-go-46ddee7a25c)
* [Testing functions for Go](https://github.com/benbjohnson/testing)

## Table-driven tests

```go
var testsWithString = []struct {
	str  string
	find string
	want bool
}{
	{"golang", "g", true},
	{"golang", "z", false},
}

var testsWithInterface = []struct {
	inte interface{}
	find interface{}
	want bool
}{
	{
		[]int{2, 3, 4, 5, 6, 1990},
		7,
		false,
	},
	{
		[]string{"a", "t", "l", "E", "R", "q"},
		"q",
		true,
	},
}

func TestContains(t *testing.T) {

	for _, tt := range testsWithString {
		testname := fmt.Sprintf("%v, %v, %v", tt.str, tt.find, tt.want)
		t.Run(testname, func(t *testing.T) {
			arr := strings.Split(tt.str, "")
			res := Contains(arr, tt.find)
			if res != tt.want {
				t.Errorf("got %v, want %v", res, tt.want)
			}
		})
	}

	for _, tt := range testsWithInterface {
		testname := fmt.Sprintf("interface %v, %v, %v", tt.inte, tt.find, tt.want)
		t.Run(testname, func(t *testing.T) {
			res := Contains(tt.inte, tt.find)
			if res != tt.want {
				t.Errorf("got %v, want %v", res, tt.want)
			}
		})
	}
}
```

## Useful flags

```bash
go test ./...                    # all packages
go test -run TestContains -v     # one test, verbose
go test -run 'TestContains/q'    # one subtest
go test -race ./...              # data race detector
go test -cover ./...             # coverage summary
go test -count=1 ./...           # bypass the test cache
```

## Re-run on save with `entr`

    $ ls *.go | entr -c go test -v ./...

