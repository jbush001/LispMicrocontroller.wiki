Ideas for stuff that could be implemented

## Array support

- Switch to a Cheney style allocator/gc to allow variable sized allocations.

## (list) call

Usually a macro, but we cannot do it that way because macros do not currently support variable arguments.  Could either try to extend macro system or simply add this as a built-in type in the compiler.

## Dead function stripping

A lot of basic functions are implemented in runtime.l.  Since many may be unused, they should be stripped.  Currently, if a function is not referenced at all, it will be stripped, but if it is called by a dead function, it will still be emitted.  This is not uncommon.

## Run-time type checking

Currently performing operations on invalid object types will have undefined behavior.  Should probably check pointers.

 * first and rest should check that pointer is list node
 * Should verify that function pointer is valid before jumping to it
 * Should also probably check pointer arithmetic (but need to be careful to avoid breaking runtime routines that do pointer arithmetic with store/load)
 * Check the number of arguments to a function (hard because this is currently implicit)

Checking is relatively easy to do in hardware routines (and can be done with no performance penalty), but need to figure out what to do when a check fails.  At very least, may want to flag an error and stop running.  Some LISP implementations use a conditions/restarts, which would be more complicated.


## Closures

Currently, 'function' is a fundamental tagged type.  However, the data portion of a function is simply a pointer to the code block.  When the function is invoked, the processor jumps directly to that address.

In order to create a proper closure, we need an environment associated with the function pointer. Because this is a stack based architecture, the environment will be invalid after a function returns.  We don't want to give up the convenience and performance of the stack based architecture, so we must dynamically allocate space for closure variables when they are needed and copy into them.

### Proposal

_Note that this only supports variable capture and not sharing of variables among multiple closure instances or persistence of data across multiple function calls, both of which can be useful constructs for creating data structures._

The following code will be used as an example:

    (function gen-greater (x) (lambda (y) (> y x)))

This is going to implicitly generate two functions: the inner anonymous lambda and the named function gen-greater. 

This requires another code pass, because we need to mark outer funarg appropriately, and we won't know that when we first see it.

1. Whenever we see a variable access inside a lambda for a variable that is declared externally, we need to create a new symbol and record some state:
<ul>
  <li>Mark the outer symbol as a closure variable.  if the outer symbol is a parameter, we need to allocate a new local variable.  In this case, the parameter <i>x</i> to gen-greater will have a new local version.
  <li>Mark the inner symbol as a closure variable and put a reference to the outer symbol in it.  Note that this one will have stack slots reserved in the activation frame, just like any other local variable
</ul>
Note that both the inner and outer symbols will have .  So we have two copies of the symbol _x_.  One is the parameter to gen-greater

2. After we have the first pass of the function complete, insert some code at the beginning of the outer function that heap allocates the variable values and copies them into the local variable slots.  If this is a parameter, additionally copy the parameter value into the cell.  Note that these have normal stack slots reserved for them.  The type of these elements will be 'cell'.
<pre>
    (setlocal -1 (cons 0 0))
</pre>
3. Whenever we see a closure variable being dereferenced, we generate special code for it.  Here is how we load:
<pre>
    getlocal &lt;index&gt;
    load
</pre>
And store
<pre>
    getlocal &lt;index&gt;
    store
</pre>

4. When we create a new lambda _and_ it has closure variables, we will set up the environment.  First, we allocate a cell that will have two pointers: a code address and a pointer to the environment list.  We mark this with the tag 'closure'

5. Walk through all of the inner closure variables for the lambda and create code that copies the address of the code block into a list node (note that we will do this in a specific order that will be used later).

6. When we invoke a function with the 'call' instruction, check the tag.  If it is a bare function, we can branch directly to the address.  If it is a closure, we do a few extra steps:
<ul>
   <li>Do a load from the first part of the cell to determine the actual function address
   <li>Load the pointer from the second part of the cell and push a hidden parameter on the stack (environment)
</ul>

7. In the prolog of a new [inner] function, we need to set up the local variables.  Note that these will already have stack slots reserved, so we simply need to walk the linked list and copy the pointers into the appropriate stack slot.

8. When running the mark phase of garbage collection, we specifically detect a closure type and then walk the environment list of a cell marked as such.  Since this looks like a normal list, the existing recursive mark code will do the rest.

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
