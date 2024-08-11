# Supported syntaxes

This page lists all available syntaxes in DreamBerd Lite.

## Exclamation Marks!

Be bold! End every statement with an exclamation mark!

```python
print("Hello world")!
```

If you're feeling extra-bold, you can use even more!!!

```python
print("Hello world")!!!
```

## Conditionnal statements

The syntax is

```python
if (condition) {
   ...
} elif (condition) {
   ...
} else {
   ...
}
```

where each condition is a boolean. You can use any number of `elif` you want, including zero, and `else` may be omitted.

## Arithmetic

The common operators, such as `+`, `-`, `*`, `/`, `%` are fully supported. Be aware the the division of two integers is the Euclidean division.
DreamBerd has significant whitespace. Use spacing to specify the order of arithmetic operations. Hence `1 + 2*3` is `7` but `1+2 * 3` is `9`. You can also use parentheses. 

## Booleans

A boolean may be `true` or `false`. Because the value `maybe` would increase the size of booleans to one-and-a-half bits, it was decided to remove this feature.
The operators `or` and `and` are available.
You might be wondering what DreamBerd uses for the 'not' operator, which is an exclamation mark in most other languages. That's simple - the 'not' operator is a semi-colon instead.

```python
if (;false) {
   print("Hello world")!
}
```

## Declarations

There are four types of declaration. Constant constants can't be changed in any way.

```python
const const name = "Luke"!
```

Constant variables can be edited, but not re-assigned.

```python
const var digits = [0, 1, 2, 3]!
digits[0] = 5!
```

Variable constants can be re-assigned, but not edited.

```python
const var digits = [0, 1, 2, 3]!
digits = [0, 5, 2, 3]!
```

Variable variables can be re-assigned and edited.

```python
const var digits = [0, 1, 2, 3]!
digits = [0, 6, 2, 3]!
digits[0] = 5!
```

Note that the only way to edit a variable is to modify an array's element. Any other operation is considered reassignment.

Other ways to modify a variable are the following:
- `variable = ...` to reassign a new content to the variable.
- `variable <operator>= ...` is the same as `variable = variable <operator> ...` where `<operator>` is an arithmetic operator.

## Naming

Both variables and constants can be named with any Unicode character or string.

```python
const const letter = 'A'!
var const 👍 = True!
var var 1️⃣ = 1!
```

This includes numbers, and other language constructs.

```python
const const 5 = 4!
print(2 + 2 === 5)! //true
```

## Arrays

Arrays can be created with a comma-separated list of elements within brackets : `[0, 1, 2, 3]`.
They can be concatenated using the `+` operator, and concatenation of `n` copies of an array `a` is available with `n*a` or `a*n`.
The element indexed `i` of array `a` can be accessed using `a[i]` and modified using `a[i] = ...`.

Some languages start arrays at `0`, which can be unintuitive for beginners. Some languages start arrays at `1`, which isn't representative of how the code actually works. DreamBerd does the best of both worlds: Arrays start at `-1`.

```python
const const scores = [3, 2, 5]!
print(scores[-1])!
print(scores[0])!
print(scores[1])!
```

This program outputs `325`.

## Loops

Loops are a complicated relic of archaic programming languages. In DreamBerd, there are no loops.

## Indents

When it comes to indentation, DreamBerd strikes a happy medium that can be enjoyed by everyone: All indents must be 3 spaces long.

```python
function main() => {
   print("DreamBerd is the future")!
}
```

-3 spaces is also allowed.

```python
   function main() => {
print("DreamBerd is the future")!
   }
```

## Equality

JavaScript lets you do different levels of comparison. `==` for loose comparison, and `===` for a more precise check. DreamBerd takes this to another level. However, DreamBerd Lite is too lazy for this.

You can use `=` to do a loose check and `==` to do a more precise check. `==` checks if both sides have the same type and value. In the case of numbers, if their nearest integers are the same then `=` returns `true`.
`4==4.3` is `false` whereas `4=4.3` is true.

## Functions

To declare a function, you can use any letters from the word `function` (as long as they're in order):

```python
function add(a, b) => {return a + b!}
func multiply(a, b) => {return a * b!}
fun subtract(a, b) => {return a - b!}
fn divide(a, b) => {return a / b!}
f inverse(a) => {return 1/a!}
```

The syntax is as below. You can optionnaly use the `return` keyword to return. Calls to any function are allowed within a function definition, but nested functions are ignored.

'''python
f?u?n?c?t?i?o?n? function_name(argument1, argument2, ...) {
   ...
   return 0!
}
```

## Dividing by Zero

Dividing by `0` raises an error but dividing by `0.` returns a special float depending on the sign of the other number:
- `1. / 0.` is `infinity`
- `(-1.) / 0.` is `neg_infinity`
- `0. / 0.` is `nan`
this is part of the OCaml specification, and therefore — out of our control.

## Strings

To keep string declarations as light as possible, only single quotes are allowed

```python
const const name = 'Luke'!

## Previous

The `previous` keyword lets you see into the past.<br>
Use it to get the previous value of a variable.

```python
var const score = 5!
score += 1!
score += 1!
```
After this code has been executed, `previous score` is `6` and `previous previous score` is `5`.

Additionally, the `current` keyword lets you see into the present: `score`, `current score`, `current ... current score` are all `7`.

## File Structure

There is no way to use files in DreamBerd Lite. This removes the need for multiple files or any build process.

## Overloading

You can overload variables. The most recently defined variable gets used.

```python
const const name = 'Luke'!
const const name = 'Lu'!
```
Here, `name` is `'Lu'`.

Variables with more exclamation marks get prioritised.

```python
const const name = 'Lu'!!
const const name = 'Luke'!
```

`name` is `'Lu'` again.

## Reversing

You can reverse the direction of your code.

```python
const const message = 'Hello'!
print(message)!
const const message = ' world'!
reverse!
```