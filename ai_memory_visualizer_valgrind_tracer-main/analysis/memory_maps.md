
# C Memory Maps Analysis

## 1. Stack Example

### 1.1 Program Overview

The stack_example.c program demonstrates how recursive
function calls create multiple stack frames.

It also demonstrates local variable lifetimes,
pointer relationships, and stack unwinding.

The program uses three functions:
- main()
- walk_stack()
- dump_frame()

### 1.2 Execution Flow

The main() function calls walk_stack(0, 3).

The walk_stack() function recursively calls itself
until depth reaches max_depth (3).

The recursion sequence is:

walk_stack(0, 3)
    -> walk_stack(1, 3)
        -> walk_stack(2, 3)
            -> walk_stack(3, 3)

At depth 3, the recursion condition becomes false.

The function calls then return in reverse order:
3 -> 2 -> 1 -> 0.

This process is called stack unwinding.

### 1.3 Stack Memory Analysis

Each walk_stack() invocation has its own local
variables and parameters.

| Depth | marker | &marker |
|---|---:|---|
| 0 | 0 | 0x7ffc88d95724 |
| 1 | 10 | 0x7ffc88d956f4 |
| 2 | 20 | 0x7ffc88d956c4 |
| 3 | 30 | 0x7ffc88d95694 |

At maximum recursion depth, all four walk_stack()
invocations are active simultaneously.

The outer stack frames remain alive while deeper
recursive calls execute.

### 1.4 dump_frame() Analysis

The dump_frame() function declares:

- local_int: an integer local variable.
- local_buf: a local character array.
- p_local: a pointer to local_int.

The assignment p_local = &local_int means both
the pointer and the integer refer to the same
memory location.

The actual output confirms that &local_int and
p_local contain identical addresses.

Each dump_frame() invocation returns before the
next statement in walk_stack() continues.

Therefore, its local objects reach the end of
their lifetimes when dump_frame() returns.

### 1.5 Stack and Heap

The program uses local variables and function
calls to demonstrate stack behavior.

It does not explicitly allocate dynamic memory
using malloc(), calloc(), or realloc().

Therefore, there are no explicit heap allocations
to track in this example.

### 1.6 Variable Lifetimes

| Variable | Function | Lifetime |
|---|---|---|
| depth | walk_stack | Until its invocation returns |
| max_depth | walk_stack | Until its invocation returns |
| marker | walk_stack | Until its invocation returns |
| local_int | dump_frame | Until dump_frame returns |
| local_buf | dump_frame | Until dump_frame returns |
| p_local | dump_frame | Until dump_frame returns |

### 1.7 AI-Generated Analysis and Verification

AI was used to generate a step-by-step memory
visualization of the program.

The generated analysis identified:
- Four active recursive walk_stack() frames.
- Independent marker variables for each invocation.
- The temporary dump_frame() invocation.
- The pointer relationship between p_local and local_int.
- Reverse-order execution during stack unwinding.

These observations were compared against the
actual program output.

The observed addresses confirmed that p_local
and &local_int were identical in each invocation.

No incorrect AI claim has been confirmed yet.
Further critical review is required to identify
an actual mistake or incomplete explanation.

### 1.8 Conclusion

The program demonstrates that recursive calls
maintain independent local variables while their
function invocations remain active.

It also demonstrates that local variables cease
to exist when their corresponding function
invocation returns.
