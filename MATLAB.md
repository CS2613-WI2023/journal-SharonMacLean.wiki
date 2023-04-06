# Name Meaning

The name MATLAB originates from Matrix Laboratory [MATLAB Wikipedia](https://en.wikipedia.org/wiki/MATLAB#:~:text=MATLAB%20(an%20abbreviation%20of%20%22MATrix,computing%20environment%20developed%20by%20MathWorks.).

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

## Resetting

MATLAB retains variable values from previous executions until a new execution overwrites them. The keyword `clear` removes all variables in the current workspace.  

The keyword `clc` clears output in the Command Window.

Reference: 
* [Mathworks clear](https://www.mathworks.com/help/matlab/ref/clear.html)
* [Mathworks clc](https://www.mathworks.com/help/matlab/ref/clc.html)

# Supported Paradigms

## Programming Paradigms:

MATLAB supports multiple paradigms.

Declarative:
1. Functional Programming
    * code based on small functions
Imperative:
1. Procedural Programming
2. Object Oriented Programming
    * code based on objects classes/instances
    * single inheritance and multiple inheritance
    
Reference: [CDSLab](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html)

## Types:

MATLAB is a weakly dynamically typed language.
* Dynamically typed: The programmer does not need to declare a type when creating a variable. The variable type is determined at run time by the type of the value assigned to it. The variable type can also change. When a new value is assigned to a variable, the memory allocated to the variable is adjusted if necessary.

All variables are an array in MATLAB.

References:
* [Mathworks MATLAB vs Other OO languages](https://www.mathworks.com/help/matlab/matlab_oop/matlab-vs-other-oo-languages.html)
* [Princeton MATLAB](https://introcs.cs.princeton.edu/java/11matlab/)

## Passing variables:

Function arguments are passed by value. Changes to an argument does not change the parameter's original value. 

Handle objects/classes acts like they are passed by reference.

References: 
* [Mathworks Data Copies](https://www.mathworks.com/help/matlab/matlab_prog/avoid-unnecessary-copies-of-data.html)
* [Mathworks Answers](https://www.mathworks.com/matlabcentral/answers/96960-does-matlab-pass-parameters-using-call-by-value-or-call-by-reference)
* [Princeton MATLAB](https://introcs.cs.princeton.edu/java/11matlab/)

# Under the Hood

## Interpreted or Compiled?

MATLAB is interpreted by default. 

A compiler toolkit is available for compiling MATLAB code, the code can later be run on a device without MATLAB.

Reference: [CDS Lab](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html)

## Script or Program?

MATLAB is primarily a scripting language. As stated above, it doesn't need compilation.

Reference: [Stack Overflow](https://stackoverflow.com/questions/17253545/scripting-language-vs-programming-language)

## Memory

MATLAB does not provide direct access to memory. 

MATLAB stores arrays in memory contiguously. If there is not enough space for a larger array at the original memory location, MATLAB finds a new memory location that can fit the array contiguously and stores it there.

MATLAB uses copy on write for efficiency. At first, only the array reference is copied. When either array is modified, then MATLAB allocates, copies and modifies the new array. More detail can be found here: [Mathworks Memory Allocation](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html)

## Interfacing 

MATLAB can easily integrate with other languages, such as C, JAva, Python, and .NET. 

References:
* [Mathworks Calling Mathworks from Another Language](https://www.mathworks.com/products/matlab/matlab-and-other-programming-languages.html)
* [Mathworks Integrate with External Languages](https://www.mathworks.com/help/matlab/matlab_external/integrate-matlab-with-external-programming-languages-and-systems.html)

MATLAB interfaces well with hardware. Add on packages are available for working with Arduino, Bluetooth, etc ([Mathworks Hardware](https://www.mathworks.com/company/newsletters/articles/configuring-and-controlling-external-hardware-in-matlab.html), [Mathworks Hardware Comm.](https://www.mathworks.com/help/matlab/hardware-network-comm.html)). 

