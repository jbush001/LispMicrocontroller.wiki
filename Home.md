## Background

A LISP machine natively executes the LISP language. Rather than directly
interpreting code in the form of list data structures, they usually compile the
code to an intermediate instruction set that is optimized for LISP execution.
In the mid 70s, a group of computer scientists built a LISP machine called
'CONS' at MIT. A few companies commercialized the technology in the 80s, but it
has since faded into obscurity.

http://www.textfiles.com/bitsavers/pdf/mit/cadr/Greenblatt-The_LISP_Machine-1975.pdf

The implementation of this core bears little resemblance to the original CONS
machine, but has the same basic design philosophy.

## Language

The language is a lexically scoped LISP dialect with dynamic types.  
It supports four basic types:

- 16-bit signed integer
- Pointer to a "Pair" structure (sometimes called a "cons cell" in traditional
  LISP implementations). This is can containing any two typed values, but is
  usually used to represent linked list nodes, with the second element
  containing the 'next' pointer.
- Function pointer
- Closure pointer. A [closure](https://en.wikipedia.org/wiki/Closure_(computer_programming))
  is a pair that contains an anonymous function pointer bundled and a linked 
  list of variables captured from the environment it was created in.

The only dynamically allocatable type is the pair. The advantage of having a
fixed size type is that compaction is unnecessary, which simplifies the
runtime. 

Unlike most Lisp interpreters, this processor doesn’t support a 
[REPL](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) 
(read/evaluate/print loop). The compiler builds the program on a host 
machine and preloads into instruction memory on the device.

The compiler represents strings as lists of characters. Programs can manipulate
these using standard list operators. The compiler converts literal strings
(surrounded by double quotes) into lists of characters built with a sequence of
'cons' calls.

Here is a list of basic forms that the compiler supports:

  - (first <i>expr</i>) Returns the first element of a pair. If the operand is
    a pointer to a list, this returns the first element of the list. Same as
    car function in other LISP implementations.
  - (rest <i>expr</i>) Returns the second element of a pair. If the operand is
    a pointer to a list, this is the rest of list without first element. Same
    as cdr function in other LISP implementations.
  - (cons <i>first</i> <i>rest</i>) Allocates a new pair. Takes two arguments,
    which are the first and rest pointers respectively.
  - (assign <i>variablename</i> <i>expr</i>) Assign a value to a variable. If
    the variable is not in a local scope (either as a function argument or
    created using the 'let' construct), it is a global variable.
  - (function (<i>arg1</i> <i>arg2</i>...) _expr_) Creates a new anonymous
    function object. The second parameter is a list of argument names, and the
    third is an expression to evaluate.
  - (function <i>name</i> (</i>arg1<i> <i>arg2</i>...) <i>expr</i>) Can only be
    used at the outermost scope level. Creates a function in the global
    namespace. Roughly equivalent to (assign <i>name</i> (function (<i>arg1</i>
    <i>arg2</i> ...) _expr_), but the compiler can do some extra optimizations
    because it knows the <i>name</i> is constant.
  - (if <i>test_expr</i> <i>eval_if_true</i> [<i>eval_if_false</i>])
    Conditional. If the test expression is true, the processor will evaluate
    the second parameter, otherwise it will evaluate the third parameter (else
    clause).
  - (let ((<i>var1</i> <i>initial_value1</i>) (<i>var2 initial_value2</i>)...)
    <i>expr</i>...) Creates local variables in a new scope. Note that, unlike
    some other forms, this one allows a sequence of multiple expressions after
    _expr_.
  - (begin <i>expr expr</i>...) Evaluate a sequence of expressions in order.
    The value of this expression is the value of the last expression in the
    block.
  - (while <i>loopcond expr expr</i>...) Basic loop construct. Execute until a
    condition is false. Note that this implicitly creates a (begin) and
    evaluate all subsequent arguments in the list.
  - (break [<i>expr</i>]) Break out of the current loop, with an optional
    value. If the value is specified, the while expression is set to that
    value. Otherwise, it is set to 0.

Other operators:
  - (bitwise-and x y)
  - (bitwise-or x y)
  - (bitwise-xor x y)
  - (+ x y)
  - (- x y)
  - (* x y)
  - (/ x y)
  - (mod x y)
  - (and x y)  Boolean, short circuit and
  - (or x y)  Boolean, short circuit or
  - (not x)  Boolean not

The compiler supports a simple LISP macro processor, which is actually a small
LISP interpreter. When a macro is invoked, the compiler evaluates the LISP
expression inserts the return value into the code. The compiler expands the '
character into the form (quote _expr_).

The simplest way to use the macro functionality is to use the backquote function, 
which copies the contents of a list verbatim except for elements that are in a 
'unquote' form. As a shorthand, the compiler expands ` and , prefixes to 
(backquote _expr_) and (unquote _expr).

For example, the foreach macro is be implemented as follows:

    (defmacro foreach (var list expr)
        `(let ((,var 0)(nodePtr ,list))
            (while nodePtr
                (assign ,var (first nodePtr))
                ,expr
                (assign nodePtr (rest nodePtr)))))

## Implementation

The processor is a multi-cycle hardware stack machine with 
[random-logic](https://en.wikipedia.org/wiki/Random_logic) 
decode and next state control. When the compiler starts, it reads the file
'runtime.lisp'. This contains fundamental primitives written in LISP such as
memory allocation and garbage collection.

The processor caches the top stack element in an internal register. This allows
binary operations to execute with a single memory access. For example, when
the processor executes an add, it fetches the next-on-stack value from RAM in
the first cycle. During the second cycle, it adds the value to the top-of-stack
register and stores the result back into the top-of-stack register. The stack
pointer is also updated in this cycle to reflect popping the other operand off
the stack.

The processor uses a Harvard architecture. Program ROM is 21 bits wide. The top
5 bits store the opcode and the bottom 16 bits are the operand.

<img width="434" src="wiki/instruction-format.png"/>

Data RAM is 19 bits wide. The top bit is a flag used during garbage collection,
the next 2 bits denote the type of an element (as described above), and the 
bottom 16 bits hold the value. The top-of-stack register is also 19 bits and 
retains the tag.

<img width="410" src="wiki/data-format.png"/>

Type may be one of:

- 00 Integer
- 01 Pointer to pair structure
- 10 Function address
- 11 Pointer to closure structure

The stack grows downwards. When a function is called, the caller pushes the
parameters on the stack from right to left. Upon entry into the called
function, the stack frame looks like this (top of stack is bottom entry):

<img width="300" src="wiki/stack-frame.png">

The call instruction pushes the current base pointer on the stack and adjusts
the base pointer register to point to the current stack location. It then
pushes the return address. If the compiler detects a tail recursive call, it
inserts code to copy the parameter values back into the original frame, then
jumps back to the beginning of a function, looping without allocating a new
stack frame.

A called function may use the 'reserve' instruction to allocate space for local
variables. The getlocal/setlocal functions use a signed offset from the base
pointer register. Negative offsets access local variables and positive offsets
access parameters passed into the function from the caller.

The called function pushes its return value onto the stack. The RETURN
instruction restores the frame pointer and moves the stack back to the address
before the CALL instruction was invoked. Because the top-of-stack is cached
in a register, the return value remains there. The calling function then
uses the CLEANUP instruction to remove its parameters, once again preserving
the return value in the top-of-stack register.

The data memory map looks like the following (lowest address on bottom):

<img width="200" src="wiki/memory-map.png"/>

The garbage collector and allocator are written in LISP and are in
runtime.lisp. The garbage collector uses a mark/sweep algorithm. It walks
entries in the global variable space and stack (several built-in variables that
the compiler creates encode the memory range of global variables). The garbage
collector checks the tag field to determine which pointers refer to list cells.
For each list cell, the highest bit in the tag field of the first entry of the
list cell indicates whether it has marked this yet. This bit is associated with
the memory location, where other tag bits are associated with the pointer. If
the bit is marked, the garbage collector skips the cell, both as an
optimization and to avoid going into an infinite loop if there is a cycle in
the pointers. Otherwise it marks it. The sweep phase walks all heap blocks and
puts any that do not have this bit set into the global free list.

The processor supports the following instructions:

<table>
  <tr><th>Name<th>Operand<th>Opcode<th>Cycles<th>Stack Before<th>Stack After<th>Description
  <tr><th colspan="7">Function Invocation</td>
  <tr><td>call<td>None<td>1<td>1<td>param_n ... param0 function<td>param_n ... param0 basePointer returnAddress <td> Transfer control to a function (save return information)
  <tr><td>return<td>None<td>2<td>3<td>retval<td>retval<td>Return execution to function that called the current one.
  <tr><td>reserve<td>num locals<td>24<td>1<td><td>...<td>Move the stack pointer down by <i>n</i> slots to make space for local variables.
  <tr><td>cleanup<td>num params<td>31<td>1<td>param param param retval<td>retval<td>Remove <i>param</i> values from stack,leaving top of stack intact. Used to remove parameters after return from a function call.

  <tr><th colspan="7">Branch</td>
  <tr><td>goto<td>absolute address<td>26<td>1<td><td><td>Unconditional branch to <i>operand</i>
  <tr><td>branch if false<td>absolute address<td>27<td>3<td>testval<td><td>Pop the top value off stack and branch to <i>operand</i> if the value is zero

  <tr><th colspan="7">Memory Access</td>
  <tr><td>load<td>None<td>4<td>2<td>ptr<td>value<td>Load a value from memory
  <tr><td>store<td>None<td>5<td>2<td>value ptr<td>value<td>Store a value to memory
  <tr><td>rest<td>None<td>8<td>2<td>ptr<td>rest<td>Given a list element, return the next pointer (rest of list)

  <tr><th colspan="7">Stack</td>
  <tr><td>push<td>Immediate Value<td>25<td>1<td><td>val<td>Push integer immediate value onto top of stack.
  <tr><td>pop<td>None<td>3<td>2<td>value<td><td>Remove the top element from the stack and throw it away (drop)
  <tr><td>dup<td>None<td>13<td>1<td>val<td>val val<td>Push another copy of the value on the top of the stack onto the stack.
  <tr><td>get local<td>Index<td>29<td>3<td><td>val<td>Get a local variable from the current stack frame (specified by parameter) and push onto top of stack
  <tr><td>set local<td>Index<td>30<td>1<td>val<td>val<td>Save value at the top of the stack into stack frame variable specified by parameter (top of stack is left alone).

  <tr><th colspan="7">Arithmetic</td>
  <tr><td>add<td>None<td>6<td>2<td>augend addend<td>sum<td>Add top two values on stack and push result back on stack
  <tr><td>sub<td>None<td>7<td>2<td>subtrahend minuend<td>difference<td>As above, but subtract
  <tr><td>and<td>None<td>16<td>2<td>val1 val2<td>result<td>As add, except bitwise logical AND of two elements on stack
  <tr><td>or<td>None<td>17<td>2<td>val1 val2<td>result<td>As add, except bitwise logical OR of two elements on stack
  <tr><td>xor<td>None<td>18<td>2<td>val1 val2<td>result<td>As add, except bitwise logical  exclusive-OR of two elements on stack
  <tr><td>lshift<td>None<td>19<td>2<td>val1 val2<td>result<td>As add, except logical shift left of two elements on stack
  <tr><td>rshift<td>None<td>20<td>2<td>val1 val2<td>result<td>As add, except logical shift right (not sign extended) of two elements on stack
  <tr><td>greater<td>None<td>9<td>2<td>val2 val1<td>result<td>Compare the top two stack values and set the top of stack to 1 if val1 is greater than val2 (otherwise set top of stack to zero)
  <tr><td>greater or equal<td>No<td>10<td>2<td>val2 val1<td>result<td>As above, except set value to 1 if greater or equal.
  <tr><td>equal<td>None<td>11<td>2<td>val2 val1<td>result<td>As above, except test equality
  <tr><td>not equal<td>None<td>12<td>2<td>val2 val1<td>result<td>As above, except test inequality

  <tr><th colspan="7">Misc</td>
  <tr><td>get bp<td>None<td>21<td>1<td><td>bpval<td>Push current base pointer value onto stack
  <tr><td>get tag<td>None<td>13<td>1<td>val<td>tag<td>Copy the tag bits from the value on the top of the stack into the data portion of the entry
  <tr><td>set tag<td>None<td>14<td>2<td>newtag val<td>val<td>Update the tag field of a value on the stack without modifying the data portion.
  <tr><td>nop<td>None<td>0<td>1<td><td><td>Do nothing.
</table>