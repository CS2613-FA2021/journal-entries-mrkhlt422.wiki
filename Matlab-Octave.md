# Contents:

* [Syntax and Semantics](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Matlab-Octave#syntax-and-semantics)
* [Supported Paradigms](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Matlab-Octave#supported-paradigms)
* [Data Structures and Libraries](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Matlab-Octave#data-structures-and-libraries)
* [Under-the-hood](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Matlab-Octave#under-the-hood)
* [My Thoughts](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Matlab-Octave#my-thoughts)
* [References](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/Matlab-Octave#references)

## Syntax and Semantics
1. Semicolons
> In Matlab semicolons are optional, but depending on whether they are there or not the program runs differently. If a line ends with a semicolon it runs as normal, but if a line does not end with a semicolon it will print out the result of the line after it runs it. This is very useful for debugging since you don't have to add and remove print statements to see what a variable is.
2. Scope
> Matlab only has 1 scope. If a variable is declared in a for-loop it is accessible outside of the for-loop. This is because after a program runs it saves the values of all the variables, so the user can look at the variables to make sure they all look right afterward.
3. Loops and Conditionals
> Loops and conditional statements use the "end" keyword to close their statements. I am not sure if I am a fan of this yet, It is pretty simple but I am used to using curly braces in Java to do the same thing.

## Supported Paradigms
1. Procedural
> Matlab seems to be a largely procedural language, and I have only used it in a procedural way. It runs line-by-line and most lines set a variable as a new value. I don't think I ran into any objects so all of my code was based on manipulating data structures.
2. Object-Oriented
> Matlab can be programmed in an Object-Oriented way as well. Classes are defined in class definition files and have properties, methods, and constructors. The main difference seems to be that rather than calling a method like ```instance.method()``` like in other languages methods are called with the instance as one of the arguments: ```method(instance)```. Matlab classes also allow inheritance and method overloading.

## Data Structures and Libraries
### Basic Data Types
1. Numerical Types
> Matlab has integers and floating point numbers. Ingegers can be 1, 2, 4, or 8 bytes depending on how much memory the programmer needs. Floating point numbers can use either single or double percision, but double is the default. Matlab also supports complex numbers, which I think other popular languages should also support.
2. Logicals
> In Matlab booleans are called logicals. They use ```true``` and ```false``` or 1 and 0 respectively. There are more logical operators than a language like Java. There are ```&``` and ```|``` for "and" and "or" respectively, but there is also ```all``` and '''any''', which check a vector of values. ```all``` will check if all values are true, and ```any``` will check if at least one value is true. 
3. Characters and Strings
> Matlab has character arrays and string arrays. Character arrays are usually used to store shorter text and use single quotes: ```'short text'```
. String arrays are usually used to store longer text, and have functions that allow them to be manipualkted like other data. String arrays use double quotes: ```"This is longer text"```.
### Data Collections
1.


## References
1. https://www.mathworks.com/company/newsletters/articles/introduction-to-object-oriented-programming-in-matlab.html
2. https://www.mathworks.com/help/matlab/data-types.html