Because the Pistachio cpu lacks a physical `div` instruction. Division must be implemented via software means.
Iterative subtraction is too slow for large numbers. Therefor we can rather use **Binary Long Division**. Which executes
in exactly 16 cycles everytime!

## Register Map

- `r1`: Dividend (In) / Quotient (Out).
- `r2`: Divisor (In).
- `r3`: Remainder (Out, initialised to 0).
- `r4`: Loop counter (Initialised to 16).
- `r5`: Scratch Register 1 (For Maths and Logic checks)
- `r7`: Scratch Register 2 (Pushed for subroutine calls)

## Implementation Steps

### Step 1: Shift the remainder and carry the MSB

```assembly
   // Checking if the MSB of r1 is 1, using $SBIT
   movi r5 $SBIT
   nand r5 r1 r5
   nand r5 r5 r5 // not
   
   beq r5 r0 .skip_carry
   addi r3 r3 1 // This is the carry bit
```

### Step 2: Shift the dividend

Multiply `r1` by 2 (`add r1 r1 r1`). This shifts the bits of the divided left, and clears the bottom bit to `0`. Making
an empty slot to inset the `quotient`.

### Step 3: The subtraction Test (`r3 >= r2`)

We cannot compare registers. Therefor we can subtract `r2` from `r3` using 2's complement
(r3 + ~r2 + 1) and check if the result is negative. If the result has a `$SBIT`, the divisor is too big, and we skip to
the end.

### Step 4: Update the Quotient

If the result was positive (it fit!), we permanently update `r3` with the subtracted value and add `1` to r1 (which acts
as our quotient slot) 