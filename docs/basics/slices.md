---
title: "Slices & Maps"
parent: "Language Basics"
nav_order: 3
redirect_from:
  - /slices.html
---

# Slices & Maps
{: .no_toc }

1. TOC
{:toc}

## Unpack slices on assignment

Python allows `a, b, c = "foo;bar;baz".split(";")`. Go doesn't, but a small
helper with multiple return values does the job:

```go
func splitCoord(s, sep string) (string, string, string) {
	x := strings.Split(s, sep)
	return x[0], x[1], x[2]
}

x, y, z := splitCoord("21,34,6", ",")
```

{: .warning }
The helper panics if the input has fewer than three parts. Check `len(x)` when
the input isn't trusted.

## The `slices` package (Go 1.21+)

The standard library now covers most of what used to need hand-written loops:

```go
import "slices"

nums := []int{5, 2, 8, 2}

slices.Contains(nums, 8)        // true
slices.Index(nums, 2)           // 1
slices.Sort(nums)               // [2 2 5 8]
nums = slices.Compact(nums)     // [2 5 8] (removes consecutive duplicates)
slices.Max(nums)                // 8
slices.Reverse(nums)            // [8 5 2]

i, found := slices.BinarySearch([]int{1, 3, 5}, 3) // 1, true

// sort structs by a field
slices.SortFunc(users, func(a, b User) int {
	return strings.Compare(a.Name, b.Name)
})
```

## The `maps` package (Go 1.21+)

```go
import "maps"

m := map[string]int{"a": 1, "b": 2}

clone := maps.Clone(m)
maps.Copy(clone, map[string]int{"c": 3})

// Go 1.23+: iterate keys in sorted order
for _, k := range slices.Sorted(maps.Keys(m)) {
	fmt.Println(k, m[k])
}
```

## Range over integers (Go 1.22+)

```go
for i := range 3 {
	fmt.Println(i) // 0, 1, 2
}
```
