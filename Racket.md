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

References: [Waterloo](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/Basics.html#%28part._.Getting_started%29)

# Supported Paradigms

## Types:

Racket is dynamically typed and strongly typed.

* Dynamically typed: The programmer does not need to declare a type when creating a variable. The variable type is determined at run time by the type of the value assigned to it. If there is a type issue, it results in a run-time error.
* Strongly typed: Operations can only be performed on certain variable types.

Reference: [Simon Fraser University](https://www2.cs.sfu.ca/CourseCentral/383/tjd/racket_more.html)

## Scope of Variables:

Racket is a statically (aka lexically) scoped/ The variable scope can be determined by examining the code and bindings are determined before runtime

Reference: [Simon Fraser University](https://www2.cs.sfu.ca/CourseCentral/383/tjd/racket_more.html)