## Run-time type checking

Currently performing operations on invalid object types will have undefined behavior.  Should probably check pointers.

 * first and rest should check that pointer is list node
 * Should verify that function pointer is valid before jumping to it
 * Should also probably check pointer arithmetic (but need to be careful to avoid breaking runtime routines that do pointer arithmetic with store/load)

Checking is relatively easy to do in hardware routines (and can be done with no performance penalty), but need to figure out what to do when a check fails.  At very least, may want to flag an error and stop running.  Some LISP implementations use a conditions/restarts, which would be more complicated.

## Interrupts

Interrupts could invoke a function routine.  Could use same activation frame format, but perhaps use top bit to indicate that return should take a different path.

## Tail Recursion Optimization

Currently, tail recursive routines are not turned into loops.  Probably need to detect this at compile time. 

A tail call can be detected relatively easily from LISP forms.  Generally, functions are called from inner to outer.  For example, in the expression 

    (foo (bar a) (baz b))

the functions will be called in the order baz, bar, foo.  Sequences are a bit different: the last function in a sequence may be a tail call. Special forms like if, while, etc are not actually calls and can be ignored.

This can be implemented by adding an additional parameter to all evaluation functions called 'tailCall'.  This is set to 'true' when we begin compiling a lambda form.  Whenever we begin evaluating a function argument or initial arguments in a sequence, set the flag to false.

When a tail call is encountered, we want to replace the arguments of the current activation record with the newly computed arguments, but leave the base pointer and return address intact.  In this fashion, the tail call does not actually grow the stack at all and behaves like a loop.

Note that we must compute all of the new values of the arguments and store them separately before invoking the function call.  For example, consider:

    (function recurse (a b)
        (if (> a b)
            (recurse (- a b) (- b 1))
            b
        )
    )

When we compute the value of the second parameter to the tailcall, we'd be tempted to simply store it in the parameter slot.  However, we can't because 'b' will be dereferenced when computing the first function value.

Finally, it probably makes sense to explicitly detect tail recursion rather than optimizing all tail calls, because otherwise we need to deal with complexities of rearranging the frame (because there may be different numbers of parameters).  The compiler will see that a function is calling itself and insert code to copy the elements on the top of the stack back into the parameters in the current frame.  It will reset the stack pointer and then jump to the beginning of the function.

## Closures

It is relatively easy to detect when a closure should be used.  The environment is a stack of lambda contexts, each of which is a stack of scopes.  In the current implementation, when we walk to the outermost scope, we then search global variables*.  With a closure implementation, we would simply walk to the next lambda out.  The found symbol would need to have a flag set to indicate it is a closure.

The current one-pass compiler architecture is a bit tricky, because all of the code that accesses the variable may already be assuming it is a normal stack variable.  A closure would need to be allocated separately and thus has different access semantics.  Implementing closures would probably require another pass, where intermediate code that only has the symbol encoded is generated, and then we build the actual machine codes after we know how variables are treated.

Another complication of closures is that space needs to be dynamically allocated and freed when the function object is no longer referenced.  Currently, we cheat and just pass a pointer to the address of a function.  We would need a dynamic instance in the heap that also has a list of closures that is somehow referenced in a fashion that can be tracked by the garbage collector.  This would also potentially make function calls more complex, because another memory reference may be required for the intermediate object.

* _Global variables could have been implemented as an outer scope, but, since they are referenced explicitly in a number of places, it seemed more straightforward to treat them as a separate variable._