Ideas for stuff that could be implemented

## (list) call

Usually a macro, but we cannot do it that way because macros do not currently support variable arguments.  Could either try to extend macro system or simply add this as a built-in type in the compiler.

## Dead function stripping

A lot of basic functions are implemented in runtime.l.  Since many may be unused, they should be stripped.  Currently, if a function is not referenced at all, it will be stripped, but if it is called by a dead function, it will still be emitted.  This is not uncommon.

## More compact code

Add another intermediate code representation to compiler so multiple passes can be done to determine the length of instructions (which are all variable).

## Run-time type checking

Currently performing operations on invalid object types will have undefined behavior.  Should probably check pointers.

 * first and rest should check that pointer is list node
 * Should verify that function pointer is valid before jumping to it
 * Should also probably check pointer arithmetic (but need to be careful to avoid breaking runtime routines that do pointer arithmetic with store/load)
 * Check the number of arguments to a function (hard because this is currently implicit)

Checking is relatively easy to do in hardware routines (and can be done with no performance penalty), but need to figure out what to do when a check fails.  At very least, may want to flag an error and stop running.  Some LISP implementations use a conditions/restarts, which would be more complicated.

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

Currently, 'function' is a fundamental tagged type.  However, the data portion of a function is simply a pointer to the code block.  When the function is invoked, the processor jumps directly to that address.

In order to create a proper closure, we need an environment associated with the function pointer. Because this is a stack based architecture, the environment will be invalid after a function returns.  We don't want to give up the convenience and performance of the stack based architecture, so we must dynamically allocate space for closure variables when they are needed and copy into them.

Consider the following block of code:

    (function gen-greater (x) (lambda (y) (> y x)))

This is going to implicitly generate two functions: the inner anonymous lambda and the named function gen-greater.  While we are generating the inner lambda, we need to detect that something is an upvalue.  The environment is a stack of lambda contexts, each of which is a stack of scopes.  In the current implementation, when we walk to the outermost scope, we then search global variables.  With a closure implementation, we would walk to the next lambda out.  We would presumably allocate a new symbol in the outermost scope, but we would mark it specially to indicate that it is a part of the closure environment and put a reference to the original variable.

When we are creating the code for gen-greater, we must allocate a new environment, then copy the value of x into the environment for the new function.

### Proposal

1. When an upvalue is referenced in a lambda, we will create a new symbol of type 'upvalue'.  This will have a reference to the enclosing variable.  We must record a list of all upvalues in the current function.

2. References to the upvalues will be passed as hidden parameters, which will be stored after the regular parameters.  Assign indices after parameters.

3. A new fundamental type 'closure' will be created.  The first element will be a pointer to the code, and the second element will be a pointer to a cons list.

4. When a lambda is created, allocate a new cons cell for the closure and fill in the first pointer with the address of the code for the function.  Now allocate a separate cell to hold the value of each variable in the list.  Finally, create a list of cons cells where the first pointer in each one points to the allocated cell.  Stick this list in the second part of the cons ptr.  The closure structure looks like this:

<pre>
    +------------+
    | Code Addr  |
    +------------+         +------------+         +------------+
    |   Env      |  ---->  |   Ptr      |  -----> |   Value    |
    +------------+         +------------+         +------------+
                           |    Next    |         |   Unused   |
                           +------------+         +------------+
                                 |
                                 V
                           +------------+         +------------+
                           |    Ptr     |  -----> |   Value    |
                           +------------+         +------------+
                           |    Next    |         |   Unused   |
                           +------------+         +------------+
                                 |
                                 V
                                Null
</pre>

5. When a call is made to a closure, we need to first compute the formal parameters, then push the list of upvalue addresses. The code will walk the list and push the car of each one.  The stack will look like:

<pre>
    +-------------+
    |   Param n   |
    +-------------+
          ...
    +-------------+
    |   Param 1   |
    +-------------+
    | upval2 addr |
    +-------------+
    | upval1 addr |
    +-------------+
    |  Func Addr  |
    +-------------+
</pre>

6. When an upvalue is referenced, the code will need to first grab the local address, then use a store or load to dereference it like when a global variable is accessed:

<pre>
    getlocal 1
    load
</pre>

or

    getlocal 1
    store 

## Threads

Since this is a stack machine, switching contexts is relatively easy: the stack pointer and instruction pointers needs to be changed.  The top of stack register also needs to be saved.

## Macro processor improvements

* Ability to call functions (since we now have the function construct, just build those into a list that the macro processor can use)
* loops

## Interrupts

Interrupts could invoke a function routine directly.  Basically, in the DECODE state, logic would check the interrupt pending flag and switch to a new state that sets up the interrupt.  The same function activation frame could be used, probably setting the highest bit to indicate that return should have additional side effects to restore the old state.  

There would need to be a way of indicating to the hardware which function should be invoked when an interrupt is taken.  There could be a special instruction to set an internal register, or it could jump to a fixed address.

This may also require the ability for sensitive code to be able to disable interrupts.  Code in an interrupt handler could not make any calls that allocate memory.  

Imagine a serial driver that stores characters in a list structure:

    (assign free-buffer-queue '(0 0 0 0 0 0))    ; create some dummy nodes to use
    (assign char-buffer-queue 0)

    (function handle-interrupt ()
        (let ((buf (car free-buffer-queue)))
            (assign free-buffer-queue (cdr free-buffer-queue))
            (setcdr buf char-buffer-queue)
            (setcar buf (read-register $serial))
            (assign char-buffer-queue buf)
        )
    )

    (function poll-char ()
        (if (= char-buffer-queue 0)
            0  ; nothing ready

           ; grab a character
            (let ((node 0))
                ($disable-interrupts)
                (assign node (last-element char-buffer-queue))
                (assign char-buffer-queue (cdr node))
                ($enable-interrupts)
                node
            )
        )
    )
