## Background

A LISP machine is designed to execute the LISP language.  Rather than directly interpreting code in the form of list data structures, the code is compiled to an intermediate instruction set that it optimized for LISP execution.  In the mid 70s, a group of computer scientists built a LISP machine called 'CONS' at MIT.  A few companies commercialized the technology in the 80s, but it rather quickly faded into obscurity.

http://www.textfiles.com/bitsavers/pdf/mit/cadr/Greenblatt-The_LISP_Machine-1975.pdf

The implementation of this core bears little resemblance to the original CONS machine, but has the same basic design philosophy.

## Language

The language is a lexically scoped LISP dialect with dynamic types.  Three basic types are supported:

- 16-bit signed integer
- Function reference
- Pointer to a "Pair" structure (sometimes called a "cons cell" in traditional LISP implementations). This is can containing any two typed values, but is usually used to represent linked list nodes, with the second element containing the 'next' pointer.

The only dynamically allocatable type is the pair. The advantage of having a fixed size type is that compaction is unnecessary, which greatly simplifies the runtime.  As a consequence of this, strings are not natively supported.  However, the compiler will convert literal strings (surrounded by double quotes) automatically into lists of characters, which can be manipulated with standard list operators.

The ` ' and , characters are reserved and are expanded by the compiler to (backquote _expr_) (quote _expr_) and (unquote _expr) respectively.  The double quote (") character is used to delimit strings, and parenthesis are used to enclose lists.  Integer literals (in decimal base) are also supported.  Other than that, all other non-whitespace characters are valid identifier characters. It is perfectly valid to name a function %^@#&^*, for example.  

Here is a list of basic forms that are supported:

  - (first <i>expr</i>) Returns the first element of a pair. If the operand is a pointer to a list, this will return the first element of the list. Same as car function in other LISP implementations.
  - (rest <i>expr</i>) Returns the second element of a pair.  If the operand is a pointer to a list, this is the remainder of list without first element.  Same as cdr function in other LISP implementations.
  - (cons <i>first</i> <i>rest</i>) Allocates a new pair.  Takes two arguments, which are the first and rest pointers respectively.
  - (assign <i>variablename</i> <i>expr</i>) Assign a value to a variable.  If the variable is not in a local scope (either as a function argument or created using the 'let' construct), it is assumed to be global.
  - (function (<i>arg1</i> <i>arg2</i>...) _expr_) Creates a new anonymous function object.  The second parameter is a list of argument names, and the third is an expression to evaluate.  Note that a function cannot currently use variables from its surrounding scope (closures).
  - (function <i>name</i> (</i>arg1<i> <i>arg2</i>...) <i>expr</i>) Can only be used at the outermost scope level.  Creates a function in the global namespace.  Roughly equivalent to (assign <i>name</i> (function (<i>arg1</i> <i>arg2</i> ...) _expr_), but the compiler can do some extra optimizations because it knows the <i>name</i> is constant.
  - (if <i>test_expr</i> <i>eval_if_true</i> [<i>eval_if_false</i>]) Conditional. If the test expression is true, the second parameter will be evaluated.  If it is not, the optional third parameter will be evaluated (else clause).
  - (let ((<i>var1</i> <i>initial_value1</i>) (<i>var2 initial_value2</i>)...) <i>expr</i>...) Creates local variables in a new scope.  Note that, unlike some other forms, this one allows a sequence of multiple expressions after _expr_.
  - (begin <i>expr expr</i>...) Evaluate a sequence of expressions in order.  The value of this expression will be the value of the last expression in the block.
  - (while <i>loopcond expr expr</i>...) Basic loop construct.  Execute until a condition is false.  Note that this implicitly creates a (begin) and will eval all subsequent arguments in the list.
  - (break [<i>expr</i>]) Break out of the current loop, with an optional value.  If the value is specified, the while expression will be set to that value.  Otherwise, it will be set to 0.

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

The compiler supports a simple LISP macro processor, which is actually a small LISP interpreter.  When a macro is invoked, the LISP expression is evaluated and the return value of the expression is inserted into the code.  The simplest way to use the macro functionality is to use the backquote function (`), which will copy the contents of a list verbatim except for elements that are preceded by a comma (which are evaluated).  For example, the foreach macro is implemented as follows:

    (defmacro foreach (var list expr)
        `(let ((,var 0)(nodePtr ,list))
            (while nodePtr
                (assign ,var (first nodePtr))
                ,expr
                (assign nodePtr (rest nodePtr))
            )
        )
    )

## Implementation

The processor does not support an interactive mode (REPL loop).  Instead, code is compiled off-line into machine code, which can be loaded into the program ROM. The processor is a multi-cycle hardware stack machine with random-logic decode and next state control. When the compiler starts, it automatically reads the file 'runtime.lisp', which has a number of fundamental primitives that are written in LISP (for example, memory allocation and garbage collection).

The top stack element is cached in an internal register, which allows binary operations to execute with a single memory reference.  For example, when an add is performed, the first cycle fetches the next-on-stack value from RAM.  In the second cycle, the values is added to the top-of-stack register and the result is placed back into the top-of-stack register.  The stack pointer is also updated in this cycle to reflect the other operand being popped off the stack.

Internally, the processor uses a harvard architecture. Program ROM is 21 bits wide, where the top 5 bits are the opcode and the low 16 bits are the operand.  

<pre>
    +--------+------------------------+
    | Opcode |        Operand         |
    +--------+------------------------+
</pre>

Data RAM is 19 bits wide, where the top bit is a flag used during garbage collection, the next 2 bits denote the type of an element, and the bottom 16 bits hold the value.  The top-of-stack register is also 19 bits and retains the tag.

<pre>
    +--+----+------------------------+
    |GC|Type|        Value           |
    +--+----+------------------------+
</pre>

Type may be one of:

- 00 Integer
- 01 Pointer to pair structure
- 10 Function address

The stack grows downwards. When a function call is made, the caller pushes the parameters on the stack from right to left.  After the call instruction executes, upon entry into the called function, the stack frame looks like this (stack grows down, top of stack is bottom entry):

<table>
 <tr><td>param_n
 <tr><td>...
 <tr><td>param_1
 <tr><td>param_0
 <tr><td>previous base pointer
 <tr><td>return address
 <tr><td>local_0
 <tr><td>...
 <tr><td>local_n
</table>

When the function call is made, the processor will automatically push the current base pointer on the stack and set the base pointer register to point to the stack location where it is saved.  It then pushes the return address. If the compiler detects a tail recursive call, it will insert code to copy the parameter values back into the original frame, then will jump back to the beginning of a function, effectively creating a loop without allocating a new stack frame.

A called function may use the 'reserve' instruction to allocate space for local variables. The getlocal/setlocal functions use a signed offset from the base pointer register.  Negative offsets are used to access local variables and positive offsets are used to access parameters passed into the function from the caller.

The data memory map looks like the following (lowest address on bottom):

<table>
 <tr><td>Hardware control registers (GPIOs, etc)
 <tr><td>Stack
 <tr><td>Heap
 <tr><td>Global Variables
</table>

The garbage collector and allocator are written in LISP and are in runtime.lisp.  The garbage collector is a simple mark/sweep allocator.  It begins walking entries in the global variable space and stack (the size and location of global variables are encoded in several built-in variables that the compiler creates).  The garbage collector checks the tag field to determine which pointers refer to list cells.  For each list cell, the highest bit in the tag field of the first entry of the list cell indicates whether this has been marked yet.  It should be noted that this bit is associated with the memory location, where other tag bits are associated with the pointer.  If the bit is marked, the cell is skipped, both as an optimization and to avoid going into an infinite loop if there is a cycle in the pointers. Otherwise it is marked.  The sweep phase simply walks all heap blocks and puts any that do not have this bit set into the global free list.

The following instructions are supported:

<table>
  <tr><th>Name<th>Operand<th>Opcode<th>Cycles<th>Stack Before<th>Stack After<th>Description
  <tr><th colspan="7">Function Invocation</td>
  <tr><td>call<td>No<td>1<td>1<td>param_n ... param0 function<td>param_n ... param0 basePointer returnAddress <td> Transfer control to a function (save return information)
  <tr><td>return<td>No<td>2<td>3<td>retval<td>retval<td>Return execution to function that called the current one.
  <tr><td>reserve<td>Yes<td>24<td>1<td><td>...<td>Move the stack pointer down by <i>n</i> slots to make space for local variables.
  <tr><td>cleanup<td>Yes<td>31<td>1<td>param param param retval<td>retval<td>Remove <i>param</i> values from stack,leaving top of stack intact.  Used to remove parameters after return from a function call.

  <tr><th colspan="7">Branch</td>
  <tr><td>goto<td>Yes<td>26<td>1<td><td><td>Unconditional branch to <i>operand</i>
  <tr><td>branch if false<td>Yes<td>27<td>3<td>testval<td><td>Pop the top value off stack and branch to <i>operand</i> if the value is zero

  <tr><th colspan="7">Memory Access</td>
  <tr><td>load<td>No<td>4<td>2<td>ptr<td>value<td>Load a value from memory
  <tr><td>store<td>No<td>5<td>2<td>value ptr<td>value<td>Store a value to memory
  <tr><td>rest<td>No<td>8<td>2<td>ptr<td>rest<td>Given a list element, return the next pointer (rest of list) 

  <tr><th colspan="7">Stack</td>
  <tr><td>push<td>Yes<td>25<td>1<td><td>val<td>Push integer immediate value onto top of stack. 
  <tr><td>pop<td>No<td>3<td>2<td>value<td><td>Remove the top element from the stack and throw it away (drop)
  <tr><td>dup<td>No<td>13<td>1<td>val<td>val val<td>Push another copy of the value on the top of the stack onto the stack.
  <tr><td>get local<td>Yes<td>29<td>3<td><td>val<td>Get a local variable from the current stack frame (specified by parameter) and push onto top of stack
  <tr><td>set local<td>Yes<td>30<td>1<td>val<td>val<td>Save value at the top of the stack into stack frame variable specified by parameter (top of stack is left alone).

  <tr><th colspan="7">Arithmetic</td>
  <tr><td>add<td>No<td>6<td>2<td>augend addend<td>sum<td>Add top two values on stack and push result back on stack
  <tr><td>sub<td>No<td>7<td>2<td>subtrahend minuend<td>difference<td>As above, but subtract
  <tr><td>and<td>No<td>16<td>2<td>val1 val2<td>result<td>As add, except bitwise logical AND of two elements on stack
  <tr><td>or<td>No<td>17<td>2<td>val1 val2<td>result<td>As add, except bitwise logical OR of two elements on stack
  <tr><td>xor<td>No<td>18<td>2<td>val1 val2<td>result<td>As add, except bitwise logical  exclusive-OR of two elements on stack
  <tr><td>lshift<td>No<td>19<td>2<td>val1 val2<td>result<td>As add, except logical shift left of two elements on stack
  <tr><td>rshift<td>No<td>20<td>2<td>val1 val2<td>result<td>As add, except logical shift right (not sign extended) of two elements on stack
  <tr><td>greater<td>No<td>9<td>2<td>val2 val1<td>result<td>Compare the top two stack values and set the top of stack to 1 if val1 is greater than val2 (otherwise set top of stack to zero)
  <tr><td>greater or equal<td>No<td>10<td>2<td>val2 val1<td>result<td>As above, except set value to 1 if greater or equal.
  <tr><td>equal<td>No<td>11<td>2<td>val2 val1<td>result<td>As above, except test equality
  <tr><td>not equal<td>No<td>12<td>2<td>val2 val1<td>result<td>As above, except test inequality

  <tr><th colspan="7">Misc</td>
  <tr><td>get bp<td>No<td>21<td>1<td><td>bpval<td>Push current base pointer value onto stack
  <tr><td>get tag<td>No<td>13<td>1<td>val<td>tag<td>Copy the tag bits from the value on the top of the stack into the data portion of the entry
  <tr><td>set tag<td>No<td>14<td>2<td>newtag val<td>val'<td>Update the tag field of a value on the stack without modifying the data portion.
  <tr><td>nop<td>No<td>0<td>1<td><td><td>Do nothing. 
</table>