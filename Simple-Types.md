# Simple Types

## Special Types

### bool

`bool` (boolean) has two values `false`, `true`

There is no easy way to convert a boolean type to/from integers. Typically in programming logic, the value of `0` is the same as the value of `false` and the value of `true` is equal to the value of `1`.

In Go, booleans and integers are just separate things.

### error

`error`: a special type with one function, `Error()`

`err := f(x)`

an error may be nil or non-nil.

If error is nil, `f(x)` did not fail. If it's non-nil, it's an error!

### pointer

Pointers are physically addresses, logically opaque.

a pointer may be nil or non-nil

no pointer manipulation except through package `unsafe`

# Initialization

In Go, every variable is initialized at it's point of declaration. Either you do it or Go will do it itself. 

There are no uninitialized variables in Go.

Go initializes all variables to "zero" by default if you do not:

* All numerical types get `0` (float 0.0, complex 0i)

* `bool` gets `false`

* `string` gets `""` (the empty string, length `0`)

* Everything else gets nil. (pointers, slices, maps, channels, functions (func variables), interfaces)

# Constants

Only numbers, strings and booleans can be constants (immutable)

Constant can be a literal or a compile-time function of a constant

```
const (

a = 1 // int
b = 2 * 1024 // 2048
c = b << 3 // 16384

g uint8 = 0x07 // 7
h uintn8 = g & 0x03 // 3

s = "a string"
t = len(s) // 8
u = s[2:] // SYNTAX ERROR
)
```

The only things you can make a constant out of are numbers, booleans and strings.

Go's primary meaning of a constant is "immutable", e.g. never changing. I can put this constant in machine memory and the machine will literally prevent me from changing it.

This has to do with **concurrency** Go is a concurrent programming language.

