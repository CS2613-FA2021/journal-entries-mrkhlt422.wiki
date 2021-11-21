# Contents:

* [Syntax and Semantics](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Racket#syntax-and-semantics)
* [Supported Paradigms](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Racket#supported-paradigms)
* [Data Structures and Libraries](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Racket#data-structures-and-libraries)
* [Under-the-hood](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Racket#under-the-hood)
* [My Thoughts](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Racket#my-thoughts)
* [References](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Racket#references)

## Syntax and Semantics
1. LISP 
> Racket is a LISP-based language, so everything is a list. Function definitions are a list, function calls are a list, and even the null value is a list ```'()```. Since everything is a list, there are no line-ending characters like the semicolon in Java, it knows when to end a line because it can just read the last bracket.
2. Function Calls
> In a language like Python or Java the function/method is called it outside of the brackets that contain its arguments ```print(arg)```, but in Racket, the function call goes inside the brackets with the arguments: ```(print arg)```
3. Function and Variable Definition:
> Functions and variables are defined using the same keyword, define. Variables are defined like ```(define variable variable-data)```, and functions are defined like ```(define (function-name arg1 arg2) function-logic)```. They are defined the same way because functions can and often are passed along as arguments into other functions. In fact, the function definition above is shorthand for ```(define function-name (lambda (arg1 arg2) function-logic))```, so in reality they are defined exactly the same way.
4. Variable Number of Arguments
> Racket allows a variable number of arguments to be passed into a function if the function is defined the right way. For example, this function func: ```(define (func . args) (apply + args))``` will take in a variable number of arguments and sum them. By using the ```. args``` the function will take all the arguments that it receives and put them into a list called args.
5. REPL
> Racket has a REPL or Read-Eval-Print-Loop that allows functions or data to be tested as they are written. After a function is written, all you need to do is load the changes into the REPL and then you can test functions with any data you feel like at the time. This dramatically speeds up development because you don't need to run the entire program to test one function, you can just test the one function you want to test.

## Supported Paradigms
1. Functional
> The obvious paradigm for Racket is the functional paradigm. The fact that all functions are lambdas and can be passed around as arguments is what really makes it functional. There is pretty much nothing sequential when it comes to Racket, a Racket program is essentially a giant list of nested functions. The only real sequential part is how the file is read from the top line to the bottom line as it is compiled.
2. Object-Oriented
> This was surprising to me, but Racket can be programmed in an object-oriented way. You can make classes and interfaces, and even use inheritance. I have not done any object-oriented programming with Racket, but I think it would safe to assume it would be much easier to do in another language like Java.
3. Declarative
> Racket is largely a declarative language. A Racket program is mostly nested function calls, so you are pretty much always declaring what you want to happen. There are not many cases where you tell the program step by step how to do something, so it is not very imperative.

## Data Structures and Libraries
### Basic Data Types
1. Numbers
> Racket has 2 kinds of numbers, exact numbers and inexact numbers. An exact number is something like an integer ```11``` or a ratio of integers ```1/3```. An inexact number is a floating-point number ```1.0```. The two prefixes ```#e``` and ```#i``` force a number to be considered as an exact number or inexact number respectively. What I find the most interesting about numbers is that they can have imaginary parts. For example, ```1+3i``` is a valid exact number, and ```(* 1+3i 2)``` will return ```2+6i```. each part of an imaginary number can have an exact or inexact part, but if one part is inexact then the entire number is inexact. 
2. Booleans
> There are two options for booleans in Racket, #t and #f or #T and #F. Both are parsed as equals, but the lowercase options are preferred.
3. Characters and Strings
> Characters are defined by ```#\```, so T would be ```#\T```. Strings are defined using double quotes, ```""```, like in Java. Strings declared using double quotes are immutable, meaning they can not be altered. To get a mutable string one can use the make-string function: ```(make-string 5 #\:)``` will make a mutable string: ```":::::"```, which can be altered using the string-set! function.
### Data Collections
1. Pairs and Lists
> A pair is any two ordered arbitrary elements: ```'(1 2)``` or ```'('(1 2) '(3 4))```. A list is just a combination of pairs, where the first element is arbitrary and the second element is another list. Since lists are pairs, calling ```(pair? '(1 2 3))``` will actually return true even though there are more than two elements in the list. Lists are also immutable, so they can not be altered once they are created, which means that appending to a list will actually create a new list instead of altering the original. The value null is also an empty list: ```'()```.
2. Vectors
> Vectors are a fixed-length array and are defined using ```#```, so ```#(1 2 3 4 5)```. One difference between vectors and lists is that like strings, vectors can be immutable or mutable. When a vector is written directly as an expression is immutable.
3. Hash Tables
> Hash tables map keys to values, like dictionaries in Python. There are 3 ways to make a hash table, using ```make-hash```, ```make-hasheqv``` or ```make-hasheq```. Each uses a different function to compare keys. The function ```hash-set!``` can be used to add or change a hash table, and the function ```hash-ref``` can be used to reference a key's value.
### Libraries
1. racket/gui
> This is a library that provides things like windows, and buttons for making GUI's.
2. XML
> This is a library that allows you to read and easily parse XML files.

## Under-the-Hood
1. Compiled not interpreted
> Racket code is compiled into bytecode. There are two implementations of Racket, CS, and BC, and each compiles into different bytecode. CS bytecode is not machine portable, and BC bytecode is machine portable. This means that CS bytecode does not need to be compiled any further, but BC bytecode needs a JIT or just-in-time compiler to compile the bytecode into machine code.
2. Memory Management
> There is some documentation on functions and data types that allow memory management. Some of the data types are weak boxes, ephemerons and phantom bytes, but the documentation on them is either limited or not helpful. There is also a built-in garbage collector, and it has functions that can be called at any time that will force a garbage collection. This all could be useful, but I don't think there is enough good documentation for me to use any of it right now.


## My Thoughts
I did not have any trouble with this language since I have used a similar language before. I enjoyed doing the assignment questions, and even wish there were more of them. Even though I did like this language, I would prefer to use Clojure. Racket and Clojure are almost identical languages, they are both LISP-based functional languages and have almost the exact same syntax. The main thing that makes me want to use Clojure is the maps that it has. A map in Clojure is like a hash table in Racket, but it is much easier to use. They are declared using ```{}``` instead of a function call and are much easier to access. 




## References
1. https://docs.racket-lang.org/guide/define.html
2. https://docs.racket-lang.org/reference/mzlib_class.html
3. https://docs.racket-lang.org/guide/datatypes.html
4. https://docs.racket-lang.org/guide/performance.html?q=compiler#%28part._.J.I.T%29