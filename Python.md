# Contents:

* [Syntax and Semantics](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Pyhton#syntax-and-semantics)
* [Supported Paradigms](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Pyhton#supported-paradigms)
* [Data Structures and Libraries](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Pyhton#data-structures-and-libraries)
* [Under-the-hood](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Pyhton#under-the-hood)


## Syntax and Semantics
* Tab spacing to separate scopes rather than curly braces in Java
* No line ending characters
* Colons at the end of a line to define a new scope, for example:
> 1. if statements
> 2. while and for loops
> 3. method declarations (def)
* No return type
* Possible to return multiple values


## Supported Paradigms
* Object-Oriented
> * You _can_ do object-oriented programming in python, but it doesn't feel right when you do.
* Procedural
> * Python seems much more suited to procedural programming than object-oriented programming.
* Functional
> * Lamdas or anonymous functions make it possible to use Python as a functional language as well.


## Data Structures and Libraries
Basic Types:
> 1. Integers and Floats
> > * There are no doubles in python since floats use double precision.
> > * Basic operators include +, -, *, /, %, ** (power, 2**3 = 8) and // (floor division, 10//4 = 2)
> 2. Characters and Strings
> > * Characters are treated as a string of length 1 in python
> > * Concatenation can be done using +
> > * String slicing acts the same as list slicing (see below)
> > * Can use negative indexing, a[-1] is the last element of a
> 3. Booleans

Data Storage:
> 1. Lists
> > * Concatenation can be done using +
> > * No set size
> > * Lists can be sliced, for example if a = [1, 2, 3, 4, 5], then a[1:3] = [2, 3]
> > * Can use negative indexing, a[-2] is the second last element of a
> > * Can hold any type regardless of current contents
> 2. Tuples
> > * Similar to a list in that it holds an ordered collection of elements
> > * Immutable, can not be altered after it is created
> > * Can be deconstructed, for example a, b = (10, 20) will set a = 10 and b = 20
> > * Is what is actually returned when multiple values are returned
> > * No set size
> > * Can hold any type of object or variable
> 3. Dictionaries
> > * Contains key-value pairs, dictionary[key] will give the value corresponding to the key
> > * Throws an error if the key is not in the dictionary

## Under the Hood
* Interpreted rather than compiled
> * This means that larger programs can take longer to run when compared to languages like C and Java
