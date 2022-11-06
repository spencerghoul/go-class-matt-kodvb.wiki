# Code examples and explanations

## Type, Values, Verbs

```
package main

import (
       "fmt"
)

func main() {
         a := 2
         b := 2.1
         
         fmt.Printf("a: %T %v\n", a, a)
         fmt.Printf("b: %T %v\n", b, b)
}
```

The `%T` verb is going to show the type of something.

the `%v` verb is going to show the value of something.

When run, this will output the type and value of both `a` and `b`

(\n means the output after \n should be printed on a new line)

### Output 1:

```
a: int 2
b: float64 2.1
```

In the above example, we had to give `a` and `b` twice because there are two verbs. `%T` to show the type, and `%v` to show the value.

In the below example, we are going to provide the parameter `[1]` and ask `%v` to reuse whatever the parameter `[1]` was. 

Since this is programming, arrays start with 0. In this case, the parameter `[0]` would be the Printf string, so the first parameter after that is the `a` or `b` variable.

Below, we can now remove the redundant `a` and `b`.

```
package main

import (
       "fmt"
)

func main() {
         a := 2
         b := 2.1
         
         fmt.Printf("a: %T %[1]v\n", a)
         fmt.Printf("b: %T %[1]v\n", b)
}
```

### Output 2:

```
a: int 2
b: float64 2.1
```

So, if you need the type and the value of a variable you do not have to put it in twice. This is convenient if it's not a variable but, an expression or a function call that you don't want called twice.

#### Can I assign b to a?

```
package main

import (
       "fmt"
)

func main() {
         a := 2
         b := 2.1
         
         fmt.Printf("a: %T %[1]v\n", a)
         fmt.Printf("b: %T %[1]v\n", b)

         a = b
}
```
If you were to run the above, it would fail. Go is a relatively strict language with types and you cannot just assign a float to an int or vice versa.

In this instance, you must explicitly convert it. You have to do a typecast.

```
package main

import (
       "fmt"
)

func main() {
         a := 2
         b := 2.1
         
         fmt.Printf("a: %T %[1]v\n", a)
         fmt.Printf("b: %T %[1]v\n", b)

         a = int(b)
         fmt.Printf("a: %T %[1]v\n", a)
}
```

You must specify the int conversion. So in the above case, you are saying take `b`, convert it to an integer and put that into `a` and proceed to print "what is `a`?"

### Output 3:

```
a: int 2
b: float64 2.1
a: int 2
```

Now, let's say we change `b` to equal `3.1`. What will `a` be then?

```
package main

import (
       "fmt"
)

func main() {
         a := 2
         b := 3.1
         
         fmt.Printf("a: %T %[1]v\n", a)
         fmt.Printf("b: %T %[1]v\n", b)

         a = int(b)
         fmt.Printf("a: %T %[1]v\n", a)
}
```

### Output 4:

```
a: int 2
b: float64 3.1
a: int 3
```

Now `a`'s value is `3`

When you go from a float to an int, the fractional part will be removed.

If you were to assign `b` variable back to the type of `float64` afterwards and print `b` again afterwards:

```
package main

import (
       "fmt"
)

func main() {
         a := 2
         b := 3.1
         
         fmt.Printf("a: %T %[1]v\n", a)
         fmt.Printf("b: %T %[1]v\n", b)

         a = int(b)
         fmt.Printf("a: %T %[1]v\n", a)
         b = float64(a)
         fmt.Printf("b: %T %[1]v\n", b)

}
```
### Output 5:

```
a: int 2
b: float64 3.1
a: int 3
b: float64 3
```

`b` still has the value 3 because once you truncated the fractional part upon conversion, converting it back does not change the truncated value. The fractional part has gone and is never coming back.

