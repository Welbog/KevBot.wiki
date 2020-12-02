# Math parsing

KevBot can do a lot of math. Let's start with the basic operations:

* **Addition** - `A + B`
* **Subtraction** - `A - B`
* **Multiplication** - `A * B`
* **Division** - `A / B`
* **Remainder/modulus** - `A % B`
* **Unary minus** - `-A`
* **Exponentiation** - `A ^ B`
* **Factorial** - `A!`
* **Dice** - `AdB`
* **Exploding dice** - `AxB` (where a top roll of a die adds another die)
* **Subexpressions** - `(A)`
* **Implicit multiplication** - `(A)(B)`, `A(B)`, `$A$B`, etc.

KevBot also has constants and variables:

* **e** - Euler's number
* **pi** - Pi
* **$_last** - Whatever the previous evaluation's value was.
* **$var** - access a variable named "var", print its value.
* `$var=4` - set "var" to 4
* `$var+=4` - set "var" to be 4 higher than it was before. Other shorthand assignment operations exist, such as `*=`, `/=`, etc.
* `$var+4` - print the value 4 higher than "var".
* `$var=3^2` - calculate the expression `3^2` and assign the result to "var".
* `@word` - access the karma of a given word. Karma can only be read, not written to, but otherwise behaves as a variable.

KevBot also has functions:

* **Trigonometric functions** - `sin(4)`, cos, tan.
* **Arithmetic functions** - `abs(4)`, also sign, floor, ceiling, round.
* **Logarithmic functions** - `log(4)`, base 10. Also ln (base e), lg (base 2) and `log(X, Y)` (base Y).
* **Random functions** - `rand(5)`, return a decimal number between 0 and 5.
* **Logic functions** - `if(condition, nonzero, zero)`, if `condition` is 0, evaluate `zero`. If `condition` is nonzero, evaluate `nonzero`. An example: `$triangle($n) = $if($n-1,$n+$triangle($n-1),1)`. This is read as "if n is 1, return 1, otherwise return n + triangle(n-1).
* **User-defined functions** - `$function($a, $b) = $a * $b`, defines a function named "function" taking two parameters and multiplies them. They can be nested, such as `$function(4,$function(5,6))`, which returns 120.

Variables and functions are persistent and can always be overwritten by re-assigning them.

Inline math:

* `An otherwise normal sentence [2+5] with some inline math [2d6].` prints `7.0, 5.0`. This allows users to invoke arithmetic when having other thoughts.

Math can be used within recursive factoids, to allow persistent numbers. See [[factoids]] for examples.