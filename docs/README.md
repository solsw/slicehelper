# slicehelper
[![Go Reference](https://pkg.go.dev/badge/github.com/solsw/slicehelper.svg)](https://pkg.go.dev/github.com/solsw/slicehelper)
[![GitHub](https://img.shields.io/badge/github--green?logo=github)](https://github.com/solsw/slicehelper)

Generic helpers for reversing, sorting, trimming, splitting, and transforming
Go slices. The generic slice parameters also accept named slice types.

## Installation

Requires Go 1.27 or later and uses only the Go standard library.

```sh
go get github.com/solsw/slicehelper
```

## How results relate to the input slice

| Behaviour | Functions |
| --- | --- |
| Return an independent slice when the result is non-nil | `ReverseNew`, `Project` |
| Return the input for a nil slice or nil predicate, otherwise return an independent slice | `Filter` |
| Return a subslice sharing the input's backing array | `TrimStart`, `TrimEnd`, `Trim` |
| Modify the input in place | `RemoveInPlace`, `SortDesc` |
| Return partition boundaries using only the slice length | `Split` |

## Functions

### ReverseNew

```go
func ReverseNew[S ~[]E, E any](s S) S
```

Returns a new slice containing the reversed elements of `s`. The initial slice
remains unchanged. If `s` is nil, nil is returned.

```go
slicehelper.ReverseNew([]int{1, 2, 3}) // [3 2 1]
```

### SortDesc

```go
func SortDesc[S ~[]E, E cmp.Ordered](x S)
```

Like [`slices.Sort`](https://pkg.go.dev/slices#Sort) but sorts `x` in
descending order. `x` is sorted in place.

```go
x := []int{3, 1, 2}
slicehelper.SortDesc(x) // x == [3 2 1]
```

### TrimStart / TrimEnd / Trim

```go
func TrimStart[S ~[]E, E any](s S, pred func(E) bool) S
func TrimEnd[S ~[]E, E any](s S, pred func(E) bool) S
func Trim[S ~[]E, E any](s S, pred func(E) bool) S
```

Remove the leading (`TrimStart`), trailing (`TrimEnd`), or both leading and
trailing (`Trim`) elements of `s` that satisfy `pred`. The result is a subslice
that shares the backing array of `s`. If `s` is nil or empty or `pred` is nil, `s` is
returned.

```go
blank := func(s string) bool { return s == "" }
words := []string{"", "a", "", "b", ""}
slicehelper.TrimStart(words, blank) // []string{"a", "", "b", ""}
slicehelper.TrimEnd(words, blank)   // []string{"", "a", "", "b"}
slicehelper.Trim(words, blank)      // []string{"a", "", "b"}
```

### Split

```go
func Split(length, n int) ([]int, error)
```

Returns `n+1` boundaries for dividing a slice of length `length` into `n`
contiguous parts. The first boundary is zero and the last is `length`. Each
part has `length/n` elements, with one extra element in each of the first
`length%n` parts. The function allocates only the boundary slice. It returns
an error unless `2 <= n && n <= length`.

```go
values := []int{1, 2, 3, 4, 5, 6, 7, 8}
bounds, _ := slicehelper.Split(len(values), 3) // [0 3 6 8]
for i := 0; i < len(bounds)-1; i++ {
	fmt.Println(values[bounds[i]:bounds[i+1]])
}
// [1 2 3]
// [4 5 6]
// [7 8]
```

### RemoveInPlace

```go
func RemoveInPlace[S ~[]E, E any](s S, idx int) (S, error)
```

Removes the element at `idx` and shifts the following elements left. Assign the
returned slice to keep its shorter length. A nil or empty slice, or an index
outside `0 <= idx && idx < len(s)`, yields a nil slice and an error.

```go
values := []int{1, 2, 3}
values, _ = slicehelper.RemoveInPlace(values, 1) // [1 3]
```

### Project

```go
func Project[S ~[]Es, R ~[]Er, Es, Er any](s S, proj func(Es) Er) R
```

Projects the elements of `s` into a new slice with the help of `proj`. If `s`
is nil or `proj` is nil, nil is returned. Supply the input and result slice
types as type arguments. Go infers their element types.

```go
lengths := slicehelper.Project[[]string, []int](
	[]string{"zero", "one"},
	func(s string) int { return len(s) },
) // [4 3]
```

### Filter

```go
func Filter[S ~[]E, E any](s S, pred func(E) bool) S
```

Returns the elements of `s` that satisfy `pred`, in their original order.
A nil slice yields nil. A nil predicate returns `s` itself. With a non-nil
slice and predicate, the result has independent storage, even when `s` is
empty and has spare capacity.

```go
slicehelper.Filter([]int{1, 2, 3, 4}, func(i int) bool { return i%2 == 0 }) // [2 4]
```
