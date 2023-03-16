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

## Print output:

The display function can be used to print output to the terminal:

```
(display 0.5)
```

## Function Return Value:

The last expression in a function is the return value from a function.

Conditional Evaluation: 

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

References: 
* [Waterloo](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/Basics.html#%28part._.Getting_started%29)
* [Racket Doc: Conditionals](https://docs.racket-lang.org/reference/if.html)
* [Racket Doc: Begin](https://docs.racket-lang.org/reference/begin.html)


# Supported Paradigms

## Types:

Racket is dynamically typed and strongly typed.

* Dynamically typed: The programmer does not need to declare a type when creating a variable. The variable type is determined at run time by the type of the value assigned to it. If there is a type issue, it results in a run-time error.
* Strongly typed: Operations can only be performed on certain variable types.

Reference: [Simon Fraser University](https://www2.cs.sfu.ca/CourseCentral/383/tjd/racket_more.html)

## Scope of Variables:

Racket is a statically (aka lexically) scoped/ The variable scope can be determined by examining the code and bindings are determined before runtime

Reference: [Simon Fraser University](https://www2.cs.sfu.ca/CourseCentral/383/tjd/racket_more.html)