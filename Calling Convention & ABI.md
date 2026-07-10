# Calling Convention & ABI

The Application Binary Interface (aka ABI) is the standard set of rules for how subroutines communicate with each other
in
Ink Assembly. By following these basic rules. You will guarantee that functions written in different files or even by
other people will work flawlessly with each other!!

## Register Responsibilities

Every register has a specific job during subroutine calls on how they are preserved.

| Register | Name  | Role / Usage                                                 | Preservation Rule |
|----------|-------|--------------------------------------------------------------|-------------------|
| `r0`     | ZR    | Always 0.                                                    | N/A               |
| `r1`     | A1/RV | Holds the first argument. Also holds Return Value.           | Caller-Saved      |
| `r2`     | A2    | Holds the second argument.                                   | Caller-Saved      |
| `r3`     | A3    | Holds the third argument.                                    | Caller-Saved      |
| `r4`     | T1    | General purpose scratch register.                            | Callee-Saved      |
| `r5`     | T2    | General purpose scratch register.                            | Callee-Saved      |
| `r6`     | SP    | **Stack Poiner**. Points to the current TOP of the stack.    | Callee-Saved      |
| `r7`     | LR    | **Link Register**. Holds the return address for subroutines. | Caller-Saved      |

### Caller-Saved vs Callee-Saved
- **Caller-Saved**(`r1-r3`,`r7`): If the subroutine making the call (caller) cares about what is in these registers,
it must be `push`ed to the stack _before_ calling another subroutine.
- **Callee-Saved**(`r4-r6`): If the subroutine (the callee) wants to use these registers, it must `push` them onto the
stack at the start, and pop them back right before returning IN REVERSE ORDER OF PUSHING (this is important).

## Calling Subroutines
When you must call a subroutine, place your arguments in `r1`,`r2` and `r3`. Then use the `call` macro.  

The `call` macro will automatically load the target address and use `jalr r7 ...` to jump and save the return address into `r7` at the same time.  

```Ink Assembly
    // Calling an addition subroutine. (r1 = r1 * r2)
    movi r1 10 // Argument 1
    movi r2 5  // Argument 2
    
    call math_multiply // Jumps to `maths_add` and saves the return address in `r7`. 

    // When we soon return here, the answer 50, will be in r1 !!

```

## Writing a Subroutine
When writing a subroutine, assume your arguments are in `r1`, `r2` and `r3`.  
If you need to use `r4` or `r5`, remember to use the **Callee-Saved** convention! You must back them up first!!  

```Ink Assembly

math_multiply:
    // 1. Prologue, backup callee-saved registers only if used in subroutine. 
    push r4
    push r5
    
    // 2. *subroutine logic* using r1 until r5. 
    // ...
    // Plce final answer in r1
    
    // 3. Epilogue, restore calee-saved registers, in reverse!
    pop r5
    pop r4
    
    // 4. Return to caller 
    ret     // Expands to: `jalr r0 r7 0`
    
    // If you forget ret, depending on the linking order you may have arbitury code execution or an infinite loop. 
```


## The Stack Pointer (`r6`, the star of the show!!)
The Stack Pointer (`r6`) must always point to a user declared valid stack in memory via LEAF formats