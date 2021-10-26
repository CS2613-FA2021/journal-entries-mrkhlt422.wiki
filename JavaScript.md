# Contents:

* [Syntax and Semantics](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/JavaScript#syntax-and-semantics)
* [Supported Paradigms](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/JavaScript#supported-paradigms)
* [Data Structures and Libraries](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/JavaScript#data-structures-and-libraries)
* [Under-the-hood](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/JavaScript#under-the-hood)
* [My Thoughts](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/JavaScript#my-thoughts)
* [References](https://github.com/CS2613-FA2021/journal-entries-mrkhlt422/wiki/JavaScript#references)

##  Syntax and Semantics
1. Dynamic Types
> Just like Python any variable can be assigned any type of data. This makes writing code quicker since you don't have to mess 
2. ASI or Automatic Semicolon Insertion
> Semicolons are added in at the end of each line automatically when interpreted so there is no need to put them at the end of each line, but it is common practice to add them manually when programming.
3. Function Definition
> Functions are defined using the "function" keyword, and like Python, they have no specific return type: `function foo(bar) {...}`
4. Variable Declaration
> Variables are similar to Python in that when they are declared they do not have a specific type. This makes smaller tasks or projects faster to write, but it makes overloading functions impossible since there are no argument types to differentiate between two or more functions.
5. Comparisons
> There are two main ways to compare to pieces of data in JavaScript, by using == and ===. == will convert the two into the same type and then compare them, while === will compare their types and value. From what I have seen, === is generally the better option since it really makes sure the two are the same.

## Supported Paradigms
1. Object-Oriented
> Classes are described using the class keyword: `class Dog {...}`. Like in Java, objects can inherit from other objects using the extends keyword: `class SmallDog extends Dog{...}` The constructor of the parent class can be called using super: `constructor(a, b, c){
super(a, b, c)}` The only time you can overload a function is when you are overloading an abstract function that you inherit from another class.
2. Functional Programming
> lambda expressions allow you to use javascript as a functional language.
```
[1,2,3,4].filter(value => value % 2 === 0);
```
> The parameter passed into filter is an anonymous function, or lambda, that checks if a value is divisible by 2. This would return the array [2, 4]

3. Imperative and Declarative
> Functions can be passed along as arguments, so JavaScript can be programmed in a declarative or imperative way. If you want to iterate over a list, you can use a standard for loop, or use the map function:
```javascript
//imperative
for(var i = 0; i < list.length; i++){
    newList[i] = doSomething(list[i]);
}
```
```javascript
//declarative
newList = list.map(doSomething);
```

## Data Structures and Libraries
### Basic Data Types:
1. Numbers
> JavaScript only has one type to define numbers, the Number. This is always stored with 64 bits and can represent an integer or a floating-point number. The Number can also represent positive or negative Infinity. These infinite numbers don't behave like normal numbers so using them in arithmetic can lead to NaN or not a number.
2. Booleans
> true or false, uses the same operators as Java, so 'and' = && and 'or' = ||. There isn't really that much to say about them.
3. Strings
> There are 3 types of quotes in Javascript: single quotes, double quotes, and backticks. If you use the backticks, you can embed values into a string: `` `This number is 2: ${4 / 2}` ``. This will embed the value 4/2 or 2 into the string instead of ${4 / 2}. Strings can be concatenated using the + operator, just like in java. As far as I am aware there are no characters in Javascript, just Strings of length 1.
### Data Collections:
1. Array
> Arrays in Javascript act more like a list in Python than an array in Java. They can hold more than one type and have no set size. They are instantiated the usual way, using square brackets: `[1, 2, "3", true]` and accessed the same way as the other languages: ```n = arr[2];```
2. Object Type
> This acts exactly like a dictionary in Python, it has a list of keys each with a corresponding value. They can be instantiated by calling the object constructor, `new Object()` or just with curly braces: `{}`. Items can be accessed the same way as python: ```n = dict["a"];```
3. Java Script Object Notation or JSON
> By combining the Array and Object you get JSON. This is what is passed around in most API requests. It is one of the most versatile ways to represent data and can represent about anything you can think of. During my last work term I worked exclusively in Clojure, a functional language without custom objects, so everything was represented using "Objects" and "Arrays" and you could do just as much using them as you could with custom objects.
### Libraries
1. XMLHTTPRequest
> This library is pretty self-explanatory. It is used to make HTTP requests to APIs. In comparison to the HTTP request libraries I have used in Python, I don't think it is harder to use, but it definitely takes more code to accomplish the same task. Api-docs: https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest
2. Promt-sync
> This library provides the user input functionality that JavaScript desperately needs. It lets you use the function `prompt()`, which acts just like `input()` in Python. Other libraries that allow user input seem quite complicated, and this is clearly not complicated. Tutorial here: https://www.npmjs.com/package/prompt-sync

## Under-the-hood
1. Interpreted, not Compiled
> Like Python and unlike Java, Javascript is interpreted. This means that the program will get a line of code, convert it to machine code, then run it, instead of having a file of only machine code and then running it. This means that if a line of code ends up not getting used it does not have to get compiled. This also means that a compiled language will usually run faster than an interpreted language.
2. ASI or Automatic Semicolon Insertion
> As mentioned before, JavaScript requires semicolons at the end of each line, but it automatically inserts them at the end of each line when it's being interpreted. Personally, I think you should put the semicolons at the end of each line on your own to make it clear when each line starts and ends too others who may look at your program.
3. Asynchronous Programming
> Javascript allows asynchronous programming using Promises and async functions. An async function returns a Promise, which is a value that is calculated after the async function finishes. Personally, I prefer asynchronous programming in C. It is harder to write an asynchronous C program, but it gives you much more control over what is going on. I found that Promises didn't work as I expected them to, especially when I used the await keyword. The await keyword waits for a promise to return a value, but I found that when I moved it around it acted different each time. For example when I tried to await before returning a value it still returned a promise sometimes, but it always worked when I awaite the output of a function: ```return await Promise.all(...)``` vs ```n = await foo();```
4. Web Development and Scripting
> Javascript was designed to be used for web development, and based on what I have seen on my work terms it is very good at it, but it makes it difficult to write a program like you would in another language. Using nodeJs you can use it as a scripting language like you would with a Java or Python program, but it does lack some things that the others have. I think that the best example of this is user input through the command line. In Java it is quite simple to create a scanner and accept user input, and in Python all you need is to use the input function, but in Javascript there are multiple ways to do it, and they each act differently. I prefer the prompt-sync library since it acts like the input function in Python. You can import it using ```const prompt = require('prompt-sync')();``` and then use it just like input in Python: ```name = prompt("What is your name: ");```

## My Thoughts
I personally did not like this language. It felt like a bad combination of Java and Python. By this I mean it felt like I was writing a python program, but I needed to do just as much writing as a Java program. It lacked the specificity that Java provides, and the short programs that Python provides. It is probably good for web development, but for "back-end" development like what we were doing this was not it. Everything seemed to be over-complicated for no apparent reason. For example, why do you need to install a library to do standard user input through the command line? One good thing about this language is JSON. I really like how anything can be represented using lists, maps, and basic data types. 

## References
1. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes
2. https://eloquentjavascript.net/
3. https://stackoverflow.com/questions/1784664/what-is-the-difference-between-declarative-and-imperative-paradigm-in-programmin