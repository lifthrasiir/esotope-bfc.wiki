# Optimization techniques

Esotope Brainfuck compiler has several optimization passes outlined below.

## Intermediate language

The parser strips every non-command characters from Brainfuck program, and converts it to the intermediate language. For example the following code:

```
>+++++++++[<++++++++>-]<.>+++++++[<++++>-]<+.+++++++..+++.>>>++++++++[<++++>-]
<.>>>++++++++++[<+++++++++>-]<---.<<<<.+++.------.--------.>>+.
```

is converted to the following tree form. (Whitespaces were added for clarity)

```
Program[1+=9, @1, While[p[0]; 0-=1, -1+=8], @-1, Output[p[0]],
        1+=7, @1, While[p[0]; 0-=1, -1+=4], -1+=1, @-1, Output[p[0]],
        0+=7, Output[p[0]], Output[p[0]],
        0+=3, Output[p[0]],
        3+=8, @3, While[p[0]; 0-=1, -1+=4], @-1, Output[p[0]],
        3+=10, @3, While[p[0]; 0-=1, -1+=9], -1-=3, @-1, Output[p[0]],
        @-4, Output[p[0]],
        0+=3, Output[p[0]],
        0-=6, Output[p[0]],
        0-=8, Output[p[0]],
        2+=1, @2, Output[p[0]]]
```

Here `Program[...]` node represents the whole program, `While[...]` and `Output[...]` node represents `[...]` and `.` command, `p+=q` node represents the memory operation which adds q to memory cell p, and finally `@k` node represents the pointer movement by k cells right (or -k cells left).

Even in this early phase, the compiler did some optimization on the fly: for example, `<+++++++>-` is converted to `0-=1, -1+=8`, without any redundant pointer movement or repetitive codes.

## Loop form detection

Esotope Brainfuck compiler tries to detect various loop forms and convert them into specialized, more defined structures. In this phase the IL above becomes the following:

```
Program[1+=9, 0+=(8*p[1]), 1=0, Output[p[0]],
        1+=7, 0+=(4*p[1]), 1=0, 0+=1, Output[p[0]],
        0+=7, Output[p[0]], Output[p[0]],
        0+=3, Output[p[0]],
        3+=8, 2+=(4*p[3]), 3=0, Output[p[2]],
        5+=10, 4+=(9*p[5]), 5=0, 4-=3, Output[p[4]],
        Output[p[0]],
        0+=3, Output[p[0]],
        0-=6, Output[p[0]],
        0-=8, Output[p[0]],
        2+=1, Output[p[2]], @2]
```

In this code every loop is a simple form, which contains only memory operations and reference cell (`p[0]`) is adjusted by fixed amount. We can safely optimize them into multiplication.

There are many loop forms this pass detects. For example, it detects the fixed loop count and converts it to `Repeat` node. In fact the code above is once represented as `Repeat`, just got stripped while general simplification! It also detects conditional block (`If` node) and memory-seeking loop like `[>>]` (`SeekMemory` node).

This pass is quite general: for example, the following Brainfuck code:

```
+[++++++>-<]
```

is the infinte loop, since the first memory cell is odd and adjusted by even amount, thus that cell cannot contain even number including zero. Loop form detection pass does know this fact, and generates the following code:

```
Program[0+=1,
        If[(p[0]%2)!=0; While[True; ]],
        1+=-(213*(p[0]/2)), 0=0]
```

This IL runs explicit infinite loop if the first cell is odd. Later optimization pass can prove that the infinite loop runs always, or never. In this case we will get something like `Program[While[True; ]]`.

## Initial memory assumption

Any unsafe assumption is useless for this compiler. But there is one safe assumption: the initial memory is filled with zeroes. Since other optimizer passes doesn't think so, this pass alters the code to take advantage of it. The above IL will become:

```
Program[1=9, 0=(8*p[1]), 1=0, Output[p[0]],
        1+=7, 0+=(4*p[1]), 1=0, 0+=1, Output[p[0]],
        0+=7, Output[p[0]], Output[p[0]],
        0+=3, Output[p[0]],
        3+=8, 2+=(4*p[3]), 3=0, Output[p[2]],
        5+=10, 4+=(9*p[5]), 5=0, 4-=3, Output[p[4]],
        Output[p[0]],
        0+=3, Output[p[0]],
        0-=6, Output[p[0]],
        0-=8, Output[p[0]],
        2+=1, Output[p[2]]]
```

The first two memory operation is changed to `SetMemory` from `AdjustMemory`, since the initial cell is zero. From this we can start propagate constants.

Since the last `MovePointer` is redundant, it also removes that node.

## Constant propagation

This pass implements fairly standard optimization (in the perspective of compiler construction). The above IL will turn into the following:

```
Program[1=0, 0=100, Output[72], Output[101], Output[108], Output[108], Output[111],
        3=0, 2=33, Output[32],
        5=0, 4=87, Output[87], Output[111], Output[114], Output[108], Output[100], Output[33]]
```

We can see the ASCII code directly: 72 is a code for 'H', 101 is for 'e', and so on.

_This pass is likely to change, since it depends on ad-hoc analysis currently. SSA-based optimizer is planned, but not yet implemented._

## Conversion to C standard library

Now it is safe to concatenate all `Output` nodes into single, `OutputConst` node. The final IL looks like this:

```
Program[1=0, 0=100, 3=0, 2=33, 5=0, 4=87, OutputConst['Hello World!']]
```

The code emitter will generate `printf` library call for `OutputConst` node, and we will got the following C code.

```
/* generated by esotope-bfc */
#include <stdio.h>
unsigned char m[30000], *p = m;
int main(void) {
        p[1] = 0;
        p[0] = 100;
        p[3] = 0;
        p[2] = 33;
        p[5] = 0;
        p[4] = 87;
        printf("Hello World!");
        return 0;
}
```

## Planned passes

There are plenty of optimization passes possible:

  * Dead code elimination. The codes after infinite loop are removed already, but we need more general procedure. SSA-based analysis could make this simpler, but SSA-form itself is not good for `MovePointer` node. _As of rev ebefcb89cd9f (2009-05-09), there is a simple implementation of DCE. So the above example will be compiled into just one statement._
  * Condition propagation. For example, `1-=3, If[p[1]; ...]` is same to `If[p[1]!=3; 1-=3, ...; 1-=3]`. This requires some IL changes. _As of rev 5bdae1176f46 (2009-12-27), particular cases of simple condition propagation are supported as a part of the contraction of deeply nested `If` nodes._
  * Array optimization. There are two well-known stretagy to implement arrays in Brainfuck.
    * One is to use two or more cells per item, where one is used for actual value, one is used to mark the boundary of array (for `[>>]` or variants), and others are scratch cell.
    * Another one is to use one cells per item, and other scratch values "moves" within the array. To move the array pointer right, we have to move needed scratch values one cell right and place the next cell before that scratch cells.

      > They are both hard to optimize, though the first one shows more common code patterns. Fully featured optimization pass could move this array out of Brainfuck memory cells, making the generated code more efficient.
