Many features of DreamBerd have not been implemented in order to keep this interpreter blazing fast. However, some non-standard behaviors are listed below. Note the choice of the OCaml language. It allows to use no loop in the interpreter, according to the standards of modern programming. Moreover, it may bring happiness to some French CPGE students.

## Conditional statements

`else` is interpreted as `elif (true)`, therefore you can use as many `elif` and `else` statements in the order of your choice (provided that they follow a `if`) without raising an error, but after the first `else` they are just useless.

## Booleans

Booleans should be `true`, `false` or `maybe`. However, in order to save half a bit in memory, the `maybe` value was removed.

## Naming

Any string can be used, except strings containing `'`. However, function names from the whole file are prioritized over any other content (except strings). Therefore, the following example outputs `4`.

```
const const 3 = 4!
print(3)!
```

Note that a variable must be declared before it is used _when the code is read from top to bottom_. It should not be because of the `reverse` keyword, but c'est la vie ! You are strongly advised to declare all your variables at the beginning of your program.

## Next

Since crystal balls manufacturers have not yet provided stable drivers for all platforms, the `next` keyword couldn't be implemented.

## Immutable data and deletion

These features are too powerful for mere humans. They were disabled due to safety concerns.

## Arrays

Unhappily, indexes must be integers within the right range.

## Indents

Although indents must be in $3 \mathbb Z$, they are not read by the interpreter and no error shall be raised if this rule is bent. However, offenders should be ashamed of their reckless deeds and other developers may stop collaborating with them.

## String interpolation

Too many `$` are used in string interpolations. Because of the nonprofit nature of this project, string interpolation is unavailable.

## Types

In DreamBerd Lite, a variable's type can be changed by reassignment and an array can hold data of different types. Moreover, since type annotations don't do anything, they are not implemented and raise an error.

## Functions

Functions can edit arrays passed as arguments but cannot access variables from outside their definition. Moreover they always start at their first line, from top to bottom, and `reverse` in a function does not affect the main program.

Functions can be declared anywhere in any order. For example,

```
unction f(x) => {
   return g(x)!
}

g(0)!

ftn g(x) => {
   return f(x)!
}
```

is fine (but it might make your computer a bit hot).

## Standard library

As of August 2024, the standard library contains only four functions : `print`, `len`, `exp` and `sqrt`.

## Debugging

Debugging is pretty limited. Indeed, as the interpreter reads the whole file once to transform strings to a higher level of abstraction, line numbers as well as functions and variables names are forgotten. The only information available is the kind of error.

## Testing

This interpreter has barely been tested on a few simple programs. Use it at your own risks and feel free to tell me if you find a bug.

## Installation

This is not a very organized project. When DreamBerd Lite is installed, it comes with a useless library containing undocumented functions. This can be ignored, or, as a workaround, you can simply grab the main executable from the build directory and put it wherever you want.