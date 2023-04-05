# Popularity

MATLAB was used by 5.8% of respondents on the Most Popular Technologies survey conducted by StackOverflow  ([StackOverflow Survey](https://insights.stackoverflow.com/survey/2018/)).

# Use Cases

MATLAB has extensive built-in support for matrix mathematics. It is commonly used by engineers and scientists due to it's low learning curve and extensive libraries. Included MATLAB libraries and packages cover topics such as robotics, signal processing, controls, machine learning and aircraft design. 

# Syntax & Semantics

## Comments:

Single line comments are created with: `% text`.

Multi line comments are created with %{ and %}. 
```MATLAB
%{
   text....
   text...
}%
```

Reference: [Mathworks Comments](https://www.mathworks.com/help/matlab/matlab_prog/comments.html)

## Sections:

MATLAB files can be broken into sections using %%. The entire file can be executed at once, or a single section can be executed.

Reference: [Mathworks Sections](https://www.mathworks.com/help/matlab/matlab_prog/create-and-run-sections.html)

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