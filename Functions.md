# 2. List of functions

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
1. `g` (func) - force execution (executes the function with its arguments even when the function literal would have been returned)
1. `G` (func) - force function literal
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
1. `U` (list any) - search (returns first list index that contains the second parameter or boolean "False")
1. `w` (number) - wait argument milliseconds
1. `W` () - current weekday (integer from `0` to `6`)
1. `X` (int) - range (`0` to `int - 1`)
1. `y` (number) - decrement
1. `Y` (number) - increment
1. `z` (sequence integer) - first integer values from the given sequence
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
1. `~` (int) - invert (equivalent to `-0`)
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

#2-byte functions

1. `ǀ` (number number) [U+01C0] - Custom Fibonacci Sequence
1. `ǁ` [U+01C1] - 1, 1 Fibonacci Sequence
1. `ǂ` [U+01C2] - Triangular Numbers
1. `ǃ` (int) [U+01C3] - Collatz List (for a given starting point)
1. `Ǆ` [U+01C4] - Collatz Steps sequence
1. `ǅ` (int) [U+01C5] - Regular n-polygonal numbers 
1. `ǆ` (int) [U+01C6] - Regular n-pyramidal numbers
1. `Ǉ` [U+01C7] - [Number of divisors sequence](http://oeis.org/A000005)
1. `ǈ` [U+01C8] - Prime numbers sequence
1. `ǉ` [U+01C9] - [`mfmλj*^j2ǈ`](http://oeis.org/A000006)

Ǌ 	LATIN CAPITAL LETTER NJ (U+01CA) 	c78a

ǋ 	LATIN CAPITAL LETTER N WITH SMALL LETTER J (U+01CB) 	c78b

ǌ 	LATIN SMALL LETTER NJ (U+01CC) 	c78c

Ǎ 	LATIN CAPITAL LETTER A WITH CARON (U+01CD) 	c78d

ǎ 	LATIN SMALL LETTER A WITH CARON (U+01CE) 	c78e

Ǐ 	LATIN CAPITAL LETTER I WITH CARON (U+01CF) 	c78f

ǐ 	LATIN SMALL LETTER I WITH CARON (U+01D0) 	c790

Ǒ 	LATIN CAPITAL LETTER O WITH CARON (U+01D1) 	c791

ǒ 	LATIN SMALL LETTER O WITH CARON (U+01D2) 	c792

Ǔ 	LATIN CAPITAL LETTER U WITH CARON (U+01D3) 	c793

ǔ 	LATIN SMALL LETTER U WITH CARON (U+01D4) 	c794

Ǖ 	LATIN CAPITAL LETTER U WITH DIAERESIS AND MACRON (U+01D5) 	c795

ǖ 	LATIN SMALL LETTER U WITH DIAERESIS AND MACRON (U+01D6) 	c796

Ǘ 	LATIN CAPITAL LETTER U WITH DIAERESIS AND ACUTE (U+01D7) 	c797

ǘ 	LATIN SMALL LETTER U WITH DIAERESIS AND ACUTE (U+01D8) 	c798

Ǚ 	LATIN CAPITAL LETTER U WITH DIAERESIS AND CARON (U+01D9) 	c799

ǚ 	LATIN SMALL LETTER U WITH DIAERESIS AND CARON (U+01DA) 	c79a

Ǜ 	LATIN CAPITAL LETTER U WITH DIAERESIS AND GRAVE (U+01DB) 	c79b

ǜ 	LATIN SMALL LETTER U WITH DIAERESIS AND GRAVE (U+01DC) 	c79c

ǝ 	LATIN SMALL LETTER TURNED E (U+01DD) 	c79d

Ǟ 	LATIN CAPITAL LETTER A WITH DIAERESIS AND MACRON (U+01DE) 	c79e

ǟ 	LATIN SMALL LETTER A WITH DIAERESIS AND MACRON (U+01DF) 	c79f

Ǡ 	LATIN CAPITAL LETTER A WITH DOT ABOVE AND MACRON (U+01E0) 	c7a0

ǡ 	LATIN SMALL LETTER A WITH DOT ABOVE AND MACRON (U+01E1) 	c7a1

Ǣ 	LATIN CAPITAL LETTER AE WITH MACRON (U+01E2) 	c7a2

ǣ 	LATIN SMALL LETTER AE WITH MACRON (U+01E3) 	c7a3

Ǥ 	LATIN CAPITAL LETTER G WITH STROKE (U+01E4) 	c7a4

ǥ 	LATIN SMALL LETTER G WITH STROKE (U+01E5) 	c7a5

Ǧ 	LATIN CAPITAL LETTER G WITH CARON (U+01E6) 	c7a6

ǧ 	LATIN SMALL LETTER G WITH CARON (U+01E7) 	c7a7

Ǩ 	LATIN CAPITAL LETTER K WITH CARON (U+01E8) 	c7a8

ǩ 	LATIN SMALL LETTER K WITH CARON (U+01E9) 	c7a9

Ǫ 	LATIN CAPITAL LETTER O WITH OGONEK (U+01EA) 	c7aa

ǫ 	LATIN SMALL LETTER O WITH OGONEK (U+01EB) 	c7ab

Ǭ 	LATIN CAPITAL LETTER O WITH OGONEK AND MACRON (U+01EC) 	c7ac

ǭ 	LATIN SMALL LETTER O WITH OGONEK AND MACRON (U+01ED) 	c7ad

Ǯ 	LATIN CAPITAL LETTER EZH WITH CARON (U+01EE) 	c7ae

ǯ 	LATIN SMALL LETTER EZH WITH CARON (U+01EF) 	c7af

ǰ 	LATIN SMALL LETTER J WITH CARON (U+01F0) 	c7b0

Ǳ 	LATIN CAPITAL LETTER DZ (U+01F1) 	c7b1

ǲ 	LATIN CAPITAL LETTER D WITH SMALL LETTER Z (U+01F2) 	c7b2

ǳ 	LATIN SMALL LETTER DZ (U+01F3) 	c7b3

Ǵ 	LATIN CAPITAL LETTER G WITH ACUTE (U+01F4) 	c7b4

ǵ 	LATIN SMALL LETTER G WITH ACUTE (U+01F5) 	c7b5

Ƕ 	LATIN CAPITAL LETTER HWAIR (U+01F6) 	c7b6

Ƿ 	LATIN CAPITAL LETTER WYNN (U+01F7) 	c7b7

Ǹ 	LATIN CAPITAL LETTER N WITH GRAVE (U+01F8) 	c7b8

ǹ 	LATIN SMALL LETTER N WITH GRAVE (U+01F9) 	c7b9

Ǻ 	LATIN CAPITAL LETTER A WITH RING ABOVE AND ACUTE (U+01FA) 	c7ba

ǻ 	LATIN SMALL LETTER A WITH RING ABOVE AND ACUTE (U+01FB) 	c7bb

Ǽ 	LATIN CAPITAL LETTER AE WITH ACUTE (U+01FC) 	c7bc

ǽ 	LATIN SMALL LETTER AE WITH ACUTE (U+01FD) 	c7bd

Ǿ 	LATIN CAPITAL LETTER O WITH STROKE AND ACUTE (U+01FE) 	c7be

ǿ 	LATIN SMALL LETTER O WITH STROKE AND ACUTE (U+01FF) 	c7bf
