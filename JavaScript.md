# Contents:

* [Syntax and Semantics](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/JavaScript#syntax-and-semantics)
* [Supported Paradigms](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/JavaScript#supported-paradigms)
* [Data Structures and Libraries](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/JavaScript#data-structures-and-libraries)
* [Under-the-hood](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/JavaScript#under-the-hood)
* [References](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/JavaScript#references)

##  Syntax and Semantics
1. ASI or Automatic Semicolon Insertion
> Semicolons are added in at the end of each line automatically when compiled so there is no need to put them at the end of each line, but it is common practice to add them manually when programming.
2. Function Definition
> Functions are defined using the "function" keyword, and like Python, they have no specific return type: `function foo(bar) {...}`

## Supported Paradigms
1. Object-Oriented
> Classes are described using the class keyword: `class Dog {...}`. Like in Java objects can inherit from other objects using the extends keyword: `class SmallDog extends Dog{...}` The constructor of the parent class can be called using super: `constructor(a, b, c){
super(a, b, c)}`
2. Functional Programming
> lambda expressions allow you to use javascript as a functional language.
> `[1,2,3,4].filter(value => value % 2 === 0);` The parameter passed into filter is an anonymous function, or lambda, that checks if a value is divisible by 2. This would return the array [2, 4]

## Data Structures and Libraries
### Basic Data Types:
1. Numbers
> JavaScript only has one type to define numbers, the Number. This is always stored with 64 bits and can represent an integer or a floating-point number. The Number can also represent positive or negative Infinity. These don't behave like normal numbers so using them in arithmetic can lead to NaN or not a number.
2. Booleans
> true or false, uses the same operators as Java, so 'and' = && and 'or' = ||
3. Strings
> There are 3 types of quotes in Javascript: single quotes, double quotes, and backticks. If you use the backticks, you can embed values into a string: `` `This number is 2: ${4 / 2}` ``. This will embed the value 4/2 or 2 into the string instead of the ${4 / 2}. Strings can be concatenated using the + operator, just like in java.
### Data Collections:
1. Array
> Arrays in Javascript act more like a list in Python than an array in Java. They can hold more than one type and have no set size. They are instantiated the usual way, using square brackets: `[1, 2, "3", true]`
2. Object Type
> This acts exactly like a dictionary in Python, it has a list of keys each with a corresponding value. They can be instantiated by calling the object constructor, `new Object()` or just by curly braces: `{}`.
3. Java Script Object Notation or JSON
> By combining the Array and Object you get JSON. This is what is passed around in most API requests. It is one of the most versatile ways to represent data and can represent about anything you can think of. During my last work term I worked exclusively in Clojure, a functional language without custom objects, so everything was represented using "Objects" and "Arrays" and you could do just as much using them as you could with custom objects. 

## Under-the-hood
1. ASI or Automatic Semicolon Insertion
> As mentioned before, JavaScript requires semicolons at the end of each line, but it automatically inserts them at the end of each line when compiled.
2. Asynchronous Programming
> Javascript allows asynchronous programming using Promises. It seems to be almost as annoying as asynchronous programming in C, but lacks the freedom that C gives you.
3. Used Mostly for Web Development
> Javascript is by far the most popular language used in web development.

## References
> https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes
> https://eloquentjavascript.net/