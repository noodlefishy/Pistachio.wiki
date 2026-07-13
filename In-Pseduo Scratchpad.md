When doing high level pseudocode for kotlin is a horrible idea for Ink Assembly projects.  
Writing `for (string in listOf("hello, "world") { ... }` is useless because:

1. The CPU has no "List" object.
2. The CPU has no "Strings" as dynamic variables.
3. The CPU has no `for` or `while` loop blocks.

Using **Ink-seudo** solves these problems. It is a scratchpad-y language designed specifically to bridge the gap between
high level logic and hardware!!

## The three rules

These rules insure the code translates to 1 to 1 perfect assembly, you must obey these rules:

### Rule 1: Register Allocation is Mandatory

You cannot use arbitrary variable names. Every variable must be assigned to a physical register (`r1` until `r7`). If
you run out of registers, you must explicitly write how you will save them to memory.

### Rule 2: No complex objects

You any only use numbers, registers, and memory addresses (pointers)

- An "array" is just a register holding the memory address of the first item.
- to read an item from an array you must explicitly use the memory bracket syntax: `r3 = mem[r1 + 0]`

### Rule 3: Control Flow is strictly Jumps (goto)

There are no scoped `{ ... }` blocks. You cannot write `if ( ... ) { ... }` instead you must invert your logic and use
explicit jump labels: `if (not ...) { goto label }`.

## Example: Summing an Array of Numbers

To see how Ink-seudo bridges the gap and let's write an algorithm that adds numbers together from an array until it
reaches the number 0.

### High level thought (the problematic way of thinking)

```kotlin
// this is bad for assembly
var sum = 0
for (number in array) {
    if (number == 0) break
    sum += number
}
```

_This hides all the memory management and pointer arithmetic!!_

### The Ink-sedulous Draft

We rewrite the logic to obey the Three rules, we allocate `r1` as our array pointer, `r2` as our running sum, and `r3`
as our temporary scratchpad to hold the number we just read from memory.

```assembly pseudo
r1 = [number array]
r2 = #0 // running sum

.sum_loop:
    r3 = mem[r1 + 0]
    
    if (r3 == r0) goto .done
    
    r2 += r3
    r1 += #1
    goto .sum_loop
    
.done:
    halt
```

### The final Ink Assembly

Because Ink-seudo forces you to think about pointers, registers and jumps. Translating to assembly is light work. It
translates perfectly line by line. 

```assembly
main:
    movi r1, numbers_array
    movi r2, #0

.sum_loop:
    lw   r3, [r1 + 0]
    
    beq  r3, r0, .done
    
    add  r2, r2, r3
    addi r1, r1, #1
    
    jalr r0 r0 .sum_loop

.done:
    halt

numbers_array:
    .fill 10
    .fill 25
    .fill 5
    .fill 0           
```