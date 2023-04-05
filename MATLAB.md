# Popularity

MATLAB was used by 5.8% of respondents on the Most Popular Technologies survey conducted by StackOverflow  ([StackOverflow Survey](https://insights.stackoverflow.com/survey/2018/)).

# Use Cases

MATLAB has extensive built-in support for matrix mathematics. It is commonly used by engineers and scientists due to it's low learning curve and extensive libraries. Included MATLAB libraries and packages cover topics such as robotics, signal processing, controls, machine learning and aircraft design. 

# Syntax & Semantics

## Semicolons

Semicolons at the end of a statement are optional. The result of a statement is output to the Command Window when there is no semicolon at the end. Adding a semicolon at the end hides this output.

Reference: [Mathworks Semicolons](https://www.tutorialspoint.com/matlab/matlab_syntax.htm)

## Comments:

Single line comments are created with the % character: `% text`.

Multi line comments are created with %{ and %}. 
```MATLAB
%{
   text....
   text...
}%
```

Reference: [Mathworks Comments](https://www.mathworks.com/help/matlab/matlab_prog/comments.html)

## Naming Conventions

MATLAB is case sensitive. 

Variable names must begin with a letter. They can contain digits and underscores. The recommend naming convention for variables is camelCase.

However, constants should be in all caps with underscores for separation.

Variable names have higher precedence than function names.

Variables that hold a count of items should start with the letter n (eg. nApples).

Function names should be lowercase.

References: 
* [Mathworks Variable Names](https://www.mathworks.com/help/matlab/matlab_prog/variable-names.html)
* [Google MATLAB Naming Conventions](https://sites.google.com/site/matlabstyleguidelines/naming-conventions/variables)

## Variables

All variables are an array or matrix. 

Variables are initialized and reassigned values using "=".

```
   x = 4   % initialize, x is a 1x1 matrix holding a double
   x = 10  % reassign value
```

Reference: [Tutorials Point Variables](https://www.tutorialspoint.com/matlab/matlab_variables.htm)

## Functions:

MATLAB functions can take many 0 to many input arguments and can return 0 to many output arguments.

```
  function [out1,out2, ..., outN] = myfun(in1,in2,in3, ..., inN)
```

The function can be called as shown:
```
myfun(in1,in2,in3, ..., inN)    % result is stored in the reserved ans variable
[out1,out2, ..., outN] = myfun(in1,in2,in3, ..., inN)  % function results are saved to local variables
```

Reference: [TutorialsPoint Functions](https://www.tutorialspoint.com/matlab/matlab_functions.htm)

## Sections:

MATLAB files can be broken into sections using %%. The entire file can be executed at once, or a single section can be executed.

Reference: [Mathworks Sections](https://www.mathworks.com/help/matlab/matlab_prog/create-and-run-sections.html)

# Resetting

MATLAB retains variable values from previous executions until a new execution overwrites them. The keyword `clear` removes all variables in the current workspace.  

The keyword `clc` clears output in the Command Window.

Reference: 
* [Mathworks clear](https://www.mathworks.com/help/matlab/ref/clear.html)
* [Mathworks clc](https://www.mathworks.com/help/matlab/ref/clc.html)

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