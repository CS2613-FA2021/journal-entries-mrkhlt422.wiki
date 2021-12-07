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
> Matlab has integers and floating-point numbers. Integers can be 1, 2, 4, or 8 bytes depending on how much memory the programmer needs. Floating point numbers can use either single or double percision, but double is the default. Matlab also supports complex numbers, which I think other popular languages should also support.
2. Logicals
> In Matlab booleans are called logicals. They use ```true``` and ```false```, or 1 and 0 respectively. There are more logical operators than a language like Java. There are ```&``` and ```|``` for "and" and "or" respectively, but there is also ```all``` and ```any```, which check a vector of values. ```all``` will check if all values are true, and ```any``` will check if at least one value is true. 
3. Characters and Strings
> Matlab has character arrays and string arrays. Character arrays are usually used to store shorter text and use single quotes: ```'short text'```
. String arrays are usually used to store longer text, and have functions that allow them to be manipulated like other data. String arrays use double quotes: ```"This is longer text"```.
### Data Collections
1. Arrays and Matrices
> Matlab was designed to operate on matrices and arrays, so all of its variables are actually multidimensional arrays. Arrays and matrices are defined using square brackets. They both use commas to separate values, but matrices also use semicolons to separate lines: 4x1 array: ```[1, 2, 3, 4]``` 2x2 matrix: ```[1, 2; 3 4]```. Matlab has made manipulating these matrices quite simple. If you want to increment all values of an array by n all you need to do is ```aMatrix + n```. You can also use mathematical functions like sin on an array the same way: ```sin(aMatrix)```. There are two things that I find quite annoying about matrices in this language though. The first is that their elements are accessed using round brackets instead of square brackets: ```aMatrix(2, 7)```, and the second is that indexing starts at 1 instead of 0.
2. Cell Arrays
> A cell array is similar to a matrix except it can hold any type of data, not just numbers. Each element of a cell array is a cell, end each cell can hold any data type. They are created using curly braces and accessed using curly braces: creation: ```a = {1, '2', 3.0}```, access: ```a{i, j}```. Indexing also starts at zero for these. 
3. Tables
> A table is similar to a matrix, but each column can only have one data type and each row must have the same number of elements. A table technically does not have columns, it has variables. Each variable can have multiple values or columns. There is a great example of this on the Matlab help center [here](https://www.mathworks.com/help/matlab/matlab_prog/create-a-table.html). Tables are created using the ```table``` function. Most of the time you won't use this function though, you will read in a table from a CSV file or excel file to make a table: ```readtable("file.csv")```. To access data in a table you use curly braces: ```table{3, 5}```. Indexing also starts at zero for these.
### Add-Ons
1. Curve Fitting Toolbox
> This add-on allows the user to find a curve that best fits their data. The user can specify different types of curves that they want to try and fit their data to.
2. Datafeed Toolbox
> This was surprising to me, but Matlab has an add-on that allows the user to access pricing data for financial markets.

## Under-the-hood
1. Interpreted not Compiled
> Matlab code is interpreted rather than compiled. This means that it will likely run slower than code in a compiled language like Java or C since Matlab has to translate each line as it reads it, rather than already having a complete translation in the form of compiled code. I don't think the case where you need to decide between Matlab and another language will really come up though, since Matlab has pretty specific use cases.
2. External Language Interfaces
> Matlab is capable of interfacing with other languages in both directions. For example, programmers have the ability to access any Java class in the Matlab workspace, including classes that are user-developed. Java classes can also have access to the computations that Matlab can perform through the Matlab Engine API for Java.

## My Thoughts
I was not a fan of Matlab, but I can see that it does have some uses. It seems to be useful for any complex calculations that involve matrices or plotting data, but other than that I don't think I would use this language. I found that the documentation and questions forums on the MathWorks website were not very helpful. Most languages have helpful stuff on websites like stack overflow, but it felt like all of the information for this language was only on the MathWorks website. I mentioned these earlier, but the two parts of the language that I dislike the most were the indexing and the data access. Indexing starts at 1 in this language, unlike every other language I can think of, and accessing data is not consistent. Some data structures are accessed with round brackets and some are accessed with curly braces.




## References
1. https://www.mathworks.com/company/newsletters/articles/introduction-to-object-oriented-programming-in-matlab.html
2. https://www.mathworks.com/help/matlab/data-types.html
3. https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html
4. https://www.mathworks.com/help/matlab/external-language-interfaces.html