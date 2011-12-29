# Overview

## Language

The language used is a lexically scoped LISP dialect.  Three basic types are supported:

- List nodes (cells)
- Integers (16 bits)
- Functions

Strings are not natively supported, but the compiler will convert them automatically into lists of characters.  This isn't totally space efficient, but simplifies the allocator, since all allocated elements are the same size (a two element list).

The compiler supports a simple LISP macro processor.  When a macro is invoked, the LISP expression is evaluated and the result is inserted into the code.  It also supports the backquote(`) prefix, which will copy the contents of a list verbatim except for elements that are preceded by a comma.  For example, the if macro is implemented as follows:

    (defmacro if (a b c)
        `(cond 
            (,a ,b)
            (1 ,c)
        )
    )

There are a number of built-in functions:

  - (first _expr_) Returns the first element of a list.  Same as car function in other LISP implementations.
  - (rest _expr_) Returns remainder of list without first element.  Same as cdr function in other LISP implementations.
  - (cons _first_ _rest_) Allocates a new list element.  Takes two arguments, which are the first and rest pointers respectively.
  - (cond (_test1_ _predicate1_) (_test2_ _predicate2_)...) Conditional. For each pair in the list, the first expression is evaluated.  If it is true, the second expression is evaluated and the remaining elements are skipped.
  - (lambda (_arg1_ _arg2_...) _expr_) Creates a new function object.  The second parameter is a list of arguments, and the third is an expression to evaluate.
  - (let ((_var1_ _initial value1_) (_var2_ _initial value2_)...) expr expr expr) Creates local variables in a new scope.  Note that, unlike some other forms, this one allows a sequence of multiple expressions.
  - (begin _expr_ _expr_...) Create a block of expressions.  The value of this expression will be the value of the last expression in the block
  - (while _loop cond_  _expr_ _expr_...) Basic loop construct.  Execute until a condition is false.
  - (break [_expr_]) Break out of a loop, with an optional value 
  - (assign _atom_ _expr_) Assign a value to a variable.  If the variable is not in a local scope, it is assumed to be global.

## Implementation

The compiler converts the LISP code into bytecode, which is then executed by a multi-cycle, random-logic processor core.  The processor is a hardware stack machine, which uses stack based operands.  The top stack element is cached in a register, which allows even binary operations to execute with only a single memory reference.

Internally, memory is addressed as an array of 20-bit words.  Operands such as pointers and integers use the low 16 bits of a word.  The upper 4 bits are reserved as a tag which is used for garbage collection and also to denote the type of an element.  
