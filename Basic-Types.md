# Keywords & Symbols

## 25 keywords; you may not use these as names:

`| break | default | func | interface | select |`

`| case | defer | go | map | struct |`

`| chan | else | goto | package | switch |`

`| const | fallthrough | if | range | type |`

`| continue | for | import | return | var |`

## Operators & symbols

![](https://miro.medium.com/max/596/1*-qFBhNWp7wSWmVG36NRDow.png)

## Constants

`true, false, iota, nil`

## Types

`int int8 int16 int32 int64 `

`uint uint8 uint16 uint32 uint64 uintptr`

`float32 float64 complex64 complex128`

`bool byte rune string error`

## Functions

`make len cap new append copy close delete`

`complex real imag`

`panic recover`

# Integers

"Unsized" integers default to the machine's natural wordsize:

* 64 bits on my laptop
* 32 bits on my raspberry pi

**int** is the default type for integers in Go, even lengths.

Signed: int

Unsigned: uint

## Real and Imaginary numbers

Non-integers are represented in floating point:

* floating point numbers:
float32 float64

* complex (imaginary) floating point numbers:
complex64 complex128

**Dont use floating point for monetary calculations!**

Try a package like Go money

## Simple declarations
There are two ways to declare a variable.

Anywhere:

`var a int`

Here, `a` is going to be a variable of type `int` because you gave it a type as part of the variable declaration.

Below, we have a couple more variables.

```
var (
     b = 2
     f = 2.01
)
```
In parentheses is your variable group. Here, we did not give `b` and `f` types explicitly, however, Go can infer what the type is by looking at the number.

For `b` we have a number `2`. `2` is an `int`, therefore `b` is an `int`.

For `f` the initialized value is `2.01` and that is not an integer. Go immediately assumes that is a `float64` and therefore `f` has type `float64`.

So we have either given our variables types explicitly by providing the type in the variable declaration or **implicitly** because of the value that you've used to initialize the variable.

### Short declaration operator

`:=`

`c := 2`

The purpose of a short declaration operator is to declare a variable and assign it a value at the same time, implicitly.

One of the ideas of Go was to make it "typesafe" in a static typing compiled way, while making it as easy to use as a dynamically typed compiled languages like Python.

So in the case of `c := 2` the expression does not have to be a literal, it can be an expression that calculates something and the result of that calculation is the type of the value of the variable. Easy!

