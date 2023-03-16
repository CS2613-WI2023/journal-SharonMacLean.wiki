# Racket

# What is Racket?

Racket is a dialect of List and Scheme. Racket refers to a family of languages. The use of the following will select The Racket Language:

```
#lang racket
```

The following will select slideshow:

```
#lang slideshow
```

References: [Waterloo](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/)

# Syntax & Semantics

Racket is case sensitive. 

Hyphens are used to separate words in variable and function identifiers instead of camelCase, ex: ``` function-name-example ```

## Comments

Single line comments are created with: ``` ; text ```. Multi-line comments are created with:

```
#| text ...
   text ...
|#
```

## Variable Definition:

The following definition form binds a name to a value. 

```
(define x 3)
```

The following definition form binds a function to a value.

```
(define (square x) 
    (* x x))
```

## Changing a variable value

The value of a variable can be changed using set! The result of the expression is stored in the variable.

```
(set! id expr)
(set! petAge (* 365 15))
```

## Print output:

The display function can be used to print output to the terminal:

```
(display 0.5)
```

## Expression Structure

Racket uses parentheses to separate expressions. 

## Order of terms:

Operators must be written before their operands. This is called prefix notation. Most other popular languages use infix notation, where the operator is placed between the operands.

Racket prefix notation is shown below:

```
(+ 10 5)
(/ 10 5)
```

Reference: [CS Wellesley](https://cs.wellesley.edu/~cs251/s20/topics/racket.html)

## Function Return Value:

The last expression in a function is the return value from a function.

## Conditional Evaluation: 

Racket implements the if-else structure with the following syntax:

```
(if test-expr then-expr else-expr)
```

Both the then-expr and else-expr are mandatory. A missing expression results in a compile expression.

If you only want one conditional expression or multiple conditional expressions, then the cond syntax is more suitable. The cond expression allows 1:M expressions so is more flexible.

```
(cond 
    [test-expr then-body ...+]
    [else then-body ...+])
```

To include multiple expressions in a conditional expression, they must be wrapped in a begin or let statement. 

```
(begin
    (define x 10)
    x)
```

## Switch Case

A switch case can be implemented with the following syntax:

```
(case testVal
  [(val1) expr1]
  [(val2) expr2]
  [else expr]
```

References: 
* [Waterloo](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/Basics.html#%28part._.Getting_started%29)
* [Racket Doc: Conditionals](https://docs.racket-lang.org/reference/if.html)
* [Racket Doc: Begin](https://docs.racket-lang.org/reference/begin.html)

# Data Structures and Libraries

## Data Structures

### Pairs

A pair is a data structure that contains two values.

### Lists

A list is a sequence of pairs that is recursively defined. A list is an ordered data structure that can hold zero to multiple items. Lists in racket are made from linked pairs. The items do not have to be unique and do not have to be the same type. The item can be another list to create multiple dimensional lists.

The index begins at 0.

Array initialization: The list function causes a list to be evaluated as data instead of code.

```
(define empty-list '())
(define number-list (list 1 2 3 4))
```
Some built-in array methods:

```
(length testList)         ; length of list
(list-ref testList pos)   ; returns element at index pos of list
(append list1 list2)      ; combines the two lists
```

Some list iteration options:
```
(map proc testList)       ; applies proc to all elements of testList
(filter proc testList)    ; returns list where elements with negative proc result are excluded.
```
## Libraries

### File input

A file can be read as input using the following syntax:

```
(define input (open-input-file "exampleFile.txt"))
(define firstLine (read input))
```

References:
* [Racket Doc: Lists](https://docs.racket-lang.org/reference/pairs.html)
* [Beautiful Racket: Lists](https://beautifulracket.com/explainer/lists.html)

# Supported Paradigms

## Programming Paradigms:

Racket is a functional programming language (code is based on small functions). 

While not explored in this course, Racket also supports object-oriented programming.

References: [Felleisen](https://felleisen.org/matthias/Class/programming-with-class/#:~:text=While%20Racket%20originated%20in%20the,%2C%20object%2Doriented%20programming%20language.)

## Types:

Racket is dynamically typed and strongly typed.

* Dynamically typed: The programmer does not need to declare a type when creating a variable. The variable type is determined at run time by the type of the value assigned to it. If there is a type issue, it results in a run-time error.
* Strongly typed: Operations can only be performed on certain variable types.

Reference: [Simon Fraser University](https://www2.cs.sfu.ca/CourseCentral/383/tjd/racket_more.html)

## Scope of Variables:

Racket is a statically (aka lexically) scoped/ The variable scope can be determined by examining the code and bindings are determined before runtime

Reference: [Simon Fraser University](https://www2.cs.sfu.ca/CourseCentral/383/tjd/racket_more.html)