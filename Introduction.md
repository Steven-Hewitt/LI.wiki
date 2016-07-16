# 1. So, what is this "LI" thing?

LI is a (mostly) functional programming language primarily based off of LISP, particularly built for code golfing.   It's currently in extreme infancy, and the interpreter will probably migrate languages.

LI programs are understood by the interpreter as lambda expressions with one input of some form called `i`.  (Additional inputs can be passed to LI programs by packaging the inputs into lists of input expressions.)  Every function in LI has a fixed arity, which eliminates the need for explicitly-defined lists;  this allows for some commands to change or extend lists at runtime, particularly the duplicate and triplicate operators (`.` and `:` respectively).

## 1.2 List of functions

Each function noted here is one character, followed by the accepted parameters in parenthesis, followed by a dash `-` and its use.  As this is a preliminary list, objects are subject to change.


1. `*...*` - values (returns the values it was given as multiple arguments, in order to extend arity of certain functions)

1. `a` (pair) - car (aka first)
1. `b` (any*...) - build list
1. `c` (any any) - cons
1. `C` (int) - cast to character
1. `C` (list) - Combination of 2 (in order)
1. `d` (pair) - cdr (aka rest)
1. `d` (int) - digits (returns list of single numbers)
1. `D` (list) - duplicate (mλh*chhi)
1. `e` (string any) - eval w/ input  (explicit string literal/expression needed)
1. `E` (string) - eval (implicit i as input)
1. `f` (list) - flatten
1. `f` (number) - floor (casts to int)
1. `F` (func list*...) - foldl
1. `i` - input variable (implicitly fills end of string if extra parameters are needed)
1. `I` (list) - condense (returns a number that contains the numbers from the list's digits in the same order)
1. `j` - returns the input variable for implicit inner lambdas
1. `l` () - empty list
1. `λ` (i*func)- lambda 
1. `L` (func func any*...) - loop (runs the first func with the parameter(s) at the end/the return value(s) from the last iteration until the second func returns false when given the output from the first func.  If the second parameter is not a function, loops infinitely.)
1. `m` (func list*...) - map
1. `M` (number number*...) - multiply
1. `M` (list list) - Cartesian product (list of lists)
1. `M` (list number) -  Repetition
1. `n` (number) - random number between 0 and argument (float)
1. `N` (int) - random integer between 0 and argument
1. `p` (int) - primality (returns boolean)
1. `P` (any) - print-return (as p in Pyth)
1. `q` () - quine (returns the source code for the top-level λ)
1. `r` (string string) - regex match (returns truthy regresult if matched, or false if not)
1. `r` (list int) - value at int position in list (because of implicit casting, works for strings as well)
1. `R` (any*...) - recurse (call current lambda function with these parameters.  If more than one argument, implicit build-list the arguments.)
1. `s` (list func*func) - sort (list sorted by func which takes two arguments and outputs truthy falsy value, may have two functions in which case the second one outputs a key to use) 
1. `S` (string string) - split arg2 on arg1
1. `T` () - current time (as a list of year, month, day, hours, minutes, seconds)
1. `u` (*...) - null (always returns no value and is equal to no value)
1. `w` (number) - wait argument milliseconds
1. `W` () - current weekday (integer from 0 to 6)
1. `X` (int) - range
1. `y` (number) - decrement
1. `Y` (number) - increment
1. `+` (number number*...) - sum
1. `+` (list list*...) - append
1. `.` (any) - duplicate (.x is equivalent to *xx*)
1. `:` (any) - triplicate (:x is equivalent to *xxx*)
1. `,` (list) - params from list
1. `-` (number number*...) - difference
1. `_` (boolean) - negate
1. `_` (list) - empty?
1. `_` (number) - zero?
1. `=` (any any) - equal?
1. `/` (number number*...) - divide
1. `/` (list list) - intersection
1. `/` (number list) - n-step
1. `%` (number number) - modulus
1. `^` (number number) - power
1. `&` (bool bool*...) - and
1. `|` (bool bool*...) - or
1. `$` (regresult string) - regex replace (returns original string if regresult is falsy)
1. `#` (list) - length
1. `!` (integer) - factorial
1. `!` (list (of list)) - transpose
1. `[`  (list*...) - any
1. `]`  (list*...) - all ([ and ] change the current lambda's output type by wrapping it with another lambda, replacing the [] itself (and its argument) with an input variable, and then calling the current lambda with each of the data in the list argument to [].  More than one in a single lambda is a compiler error.)
1. `{` (any list*...) - in
1. `}` (any list*...) - not in
1. `>` (number number) - greater than
1. `>` (string string) - greater than (length, then character-by-character)
1. `>` (number string) - greater than (implicit length)
1. `<` (number number) - lesser than
1. `<` (string string) - lesser than (length, then character-by-character)
1. `<` (number string) - lesser than (implicit length)
1. `)` (func list (of list)*...) - maximum-map-from-list
1. `(` (func list (of list)*...) - minimum-map-from-list
1. `~` (list) - reverse
1. `\` (*) - character literal 
1. `"..."` - string literal (\" for double quotes inside strings and other escape sequences are as usual. Implicitly ends string if needed)
1. `'...'` - number literal (longer than one digit)
1. `?` (boolean any any) - if-else
1. `@` (any any) - if-else with implied input as boolean.
1. `0` (...) - always returns 0
1. `1` (...) - always returns 1
1. `2` (...) - always returns 2
1. `3` (...) - always returns 3
1. `4` (...) - always returns 4
1. `5` (...) - always returns 5
1. `6` (...) - always returns 6
1. `7` (...) - always returns 7
1. `8` (...) - always returns 8
1. `9` (...) - literal 9
