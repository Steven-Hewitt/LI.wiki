# 1. So, what is this "LI" thing?

LI is a (mostly) functional programming language based off of LISP, particularly built for code golfing.   It's currently in extreme infancy, and the interpreter will probably migrate languages.

LI programs are understood by the interpreter as lambda expressions with one input of some form called `i`.  (Additional inputs can be passed to LI programs by packaging the inputs into lists of input expressions.)  Every function in LI has a fixed arity, which eliminates the need for explicitly-defined lists;  this allows for some commands to change or extend lists at runtime, particularly the duplicate and triplicate operators (`.` and `:` respectively).

## 1.1 I'm interested!  How do I start?

Great! Let's go through a couple of examples of LI programs and walk through what they do.  The obvious place to start is with "Hello, World!", as that's the first program many programmers create as their first language.

### 1.1.1 Hello, World!

    "Hello, World!

That's it.  To some who have studied other golfing languages (such as Pyth), this may look familiar.  LI automatically fills in missing arguments for you with a default argument, and the function `"` must be ended with another `"`, so LI automatically fills that argument in.   In addition, the result of the function is returned by the implied lambda surrounding an LI program, which prints such output to the standard output stream.

Now let's try out some math.

### 1.1.2    

