# Background

## Popularity

StackOverflow states that Javascript is the most commonly used programming language at 69.8% ([StackOverflow Survey](https://insights.stackoverflow.com/survey/2018/)).

## Uses

Use cases ([HackReactor](https://www.hackreactor.com/blog/what-is-javascript-used-for)):
1. Websites: 
    * This is the main use case. Javascript adds interactivity to web pages
2. Web servers:
    * Node.js
3. Game development

Javascript can run in your browser (client side) or on a server using Node.js. Client side is the most common use case [Springboard](https://www.springboard.com/blog/data-science/history-of-javascript/).


Javascript applications can run on all devices, cross platform (https://web.stanford.edu/class/cs98si/slides/overview.html#:~:text=JavaScript%20is%20an%20interpreted%20language,machine%20understands%20and%20can%20execute.).

# Syntax & Semantics

Javascript uses semicolons to separate statements. Semicolons can technically be omitted when a statement is on it's own line, however semicolons are always recommended for clarity. 

It is case sensitive.

Braces are used to group statements into code blocks:

```javascript
if (3 > 5) {
    console.log("Yes);
}
```

Reference: https://www.javascripttutorial.net/javascript-syntax/

## Comments:

Single line comments are created with: `// text`.
Multi line comments are created with:
```javascript
/* text....
   text...
*/
```

Reference: [TutorialsPoint](https://www.tutorialspoint.com/javascript/javascript_syntax.htm)

## Variables:

Variable names should be written in camelCase ([Daniel JS Syntax](https://danielpuiatti.com/javascript-basics-syntax-semantics-and-best-practices/)).

The following keywords can be used to declare variables:
1. var
2. let
3. const

Variables declared with var and let can have their values updated. The var and let keywords differ in the following way:

Variables declared with var can be redeclared, the following is permissible:
```javascript
var fruit = 'tomato';
var fruit = 'banana';
```
let is preferred over var. Variables declared with let cannot be redeclared. The following would produce an error:
```javascript
let fruit = 'tomato';
let fruit = 'banana';
```

A variable declared with const cannot be updated  or redeclared. The only exception is objects declared with const, in that case the object properties can be updated (but a new object cannot be assigned).

Reference:
* https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/

## Print output

The function console.log can be used to print output to the terminal or browser console, depending on the use case.

```javascript
console.log("Hello World!);
```

## Arrow Functions:

Arrow functions allow for more concise code with shorter syntax.

![](https://user-images.githubusercontent.com/80274113/219245395-1dd7ec9c-1f7b-4b2f-906b-c497368e4d3e.png)

Reference: 
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions

## Asynchronous functionality

Asynchronous functions can be declared as shown below. Async functions return promises.

```javascript
async function asyncFunctionName(){
...
};
```

The keyword await can be used to wait for a promise to reach resolution or rejection. The keyword await can only be used in async functions.

```javascript
const val = await aysncfunctionName();
```

Multiple promises can be waited for using Promise.all:
```javascript
let results = await Promise.all([promise1, promise2, ... promiseN]);
```

Reference: https://javascript.info/async-await

# Data Structures and Libraries

## Data Structures

### Objects

Objects are a non-ordered data structure that can hold zero to multiple items. Objects used named string indexes to identify properties. The properties can hold any type of item. The properties are name value pairs. Objects can have get, set, constructor and custom methods. Methods are stored as a property of the object.

Object initialization:
```javascript
const testObj = {type: 'someString', price: 400, colors: []};
```

Accessing properties:
![](https://user-images.githubusercontent.com/80274113/219252019-06c74d81-e5c2-41ad-8ed8-d3befba384e9.png)

Calling an object method:
```javascript
testObj.methodToCall();
```

Reference: https://www.w3schools.com/js/js_objects.asp

### Classes

Classes can be used to define a reusable template for objects. The keyword this is used to refer to the instance of the class.

General Syntax:
```javascript
const obj = ClassName(arg1, arg2); // create object using class definition

class ClassName {
    
    constructor(arg1, arg2) {
        this.property1 = arg1;
        this.property2 = arg2;
    }
    
    method1() {
    };
    
    method2() {
    };
}

```

A class can inherit from another class using the extends keyword (([W3Schools JS Inheritance](https://www.w3schools.com/js/js_class_inheritance.asp)):
```javascript
class ClassName1 extends ClassName2 {
   ....
}
```

References:
* https://www.w3schools.com/js/js_classes.asp

### Arrays

Arrays are an ordered data structure that can hold zero to multiple items. Arrays are a special type of object with numbered indexes. The contents of an array can be changed after initialization. Since an array is ordered, the array items can be accessed by their index. The items do not have to be unique and do not have to be the same type. Objects can be stored in arrays.

The index begins at 0.

Array initialization:

```javascript
const empty_array = [];
const array = [4, car, "test"];   # array can hold items of various types
const array = new Array(4, car, "test");   # array can hold items of various types
```

Some built-in array methods:
```javascript
testArray.length;     // num of elements
testArray.push(element) // add new element to the end of the array
testArray.forEach();  // iterate over array
testArray.filter();   // filter the array elements
testArray.sort();     // sort the array
```
Reference: https://www.w3schools.com/js/js_arrays.asp

## Libraries

### File System Module

The file system module allows you to interact with files. An example is shown below:

![](https://user-images.githubusercontent.com/80274113/219254063-c526c5d9-7f99-4be1-901d-acd4a7d826a4.png)

Reference: https://nodejs.dev/en/learn/reading-files-with-nodejs/

### Prompt Sync Module

The prompt sync module can be installed through node.js. This module allows you to easily prompt users and collect user input.

![](https://user-images.githubusercontent.com/80274113/219254391-e6027b7f-949d-411f-88f5-874f59e8ba79.png)

Reference: https://www.codecademy.com/article/getting-user-input-in-node-js

### Axios Module

The axios client module can be installed through node.js. This module helps make HTTP requests. It uses promises to return results. It provides support query parameters, JSON, timeouts, etc (([Axio Docs](https://axios-http.com/docs/intro)).

Example from the [Google Translate API](https://rapidapi.com/googlecloud/api/google-translate1):

![](https://user-images.githubusercontent.com/80274113/219256171-f6347d26-35f6-490a-a969-1092ae420aad.png)

# Supported Paradigms

## Programming Paradigms:

Javascript supports multiple paradigms.

Declarative:
1. Functional Programming
    * code based on small functions
Imperative:
1. Procedural Programming
2. Object Oriented Programming
    * code based on objects classes/instances
    * single inheritance is supported ([Mozilla])(https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain).
         * objects can inherit from another object called a prototype. 
         * an object can only link to a single prototype object.
         * a prototype chain is formed when a prototype object links to another prototype object. The original object in the chain has a link value of null.
         * prototype links can change at runtime

References: 
* https://dev.to/alamin__yusuf/paradigms-in-javascript-1m31
* https://iq.js.org/questions/javascript/javascript-programming-paradigms

## Types:

Javascript is a weakly dynamically typed language.
* Dynamically typed: The programmer does not need to declare a type when creating a variable. The variable type is determined at run time by the type of the value assigned to it. The variable type can also change.

Typescript is a variation that is statically typed (data types are checked before program execution).

References:
* https://dev.to/kozlovzxc/js-interview-in-2-minutes-static-vs-dynamic-typing-2d5k

## Passing variables:

Function arguments are passed by value. Changes to an argument does not change the parameter's original value. 

Objects act like they are passed by reference. Changes to an object property change the property's original value.

References: 
* [w3schools](https://www.w3schools.com/js/js_function_parameters.asp)
https://www.javascripttutorial.net/javascript-pass-by-value/#:~:text=In%20JavaScript%2C%20all%20function%20arguments,variables%20outside%20of%20the%20function.

# Under the Hood

## Script or Program?

As the name indicates, it is a scripting language. It is interpreted into machine level code at runtime [Springboard](https://www.springboard.com/blog/data-science/history-of-javascript/). It is not compiled into bytecode before execution. However, modern browsers compile Javascript to bytecode using Just-In-Time compilation ([Stanford](https://web.stanford.edu/class/cs98si/slides/overview.html#:~:text=JavaScript%20is%20an%20interpreted%20language,machine%20understands%20and%20can%20execute.).

## Memory Management

how is memory managed
do you have direct access to memory

## How good is it at interfacing with other languages



