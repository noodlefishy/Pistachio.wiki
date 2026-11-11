The Application Binary Interface (aka ABI) is the standard set of rules for how subroutines and operating system
services communicate in Ink Assembly. By following these rules, you guarantee that functions written in different files
will work flawlessly with each other!!

## Register Responsibilities

Every register has a specific job during subroutine calls.

| Register | Name | Role / Usage                                                 | Preservation Rule |
|----------|------|--------------------------------------------------------------|-------------------|
| `r0`     | ZR   | Always 0.                                                    | N/A               |
| `r1`     | A1   | Argument 1, Function Return Value, and Syscall ID            | Caller-Saved      |
| `r2`     | A2   | Argument 2, Syscall Arg 1 and Ipc Target Pid                 | Caller-Saved      |
| `r3`     | A3   | Argument 3, Syscall Arg 2 and Ipc Payload Word 0             | Caller-Saved      |
| `r4`     | T1   | Scratch Register, Syscall Arg 3 and Ipc Payload Word 1       | Callee-Saved      |
| `r5`     | T2   | Scratch Register, Syscall Arg 4 and Ipc Payload Word 2       | Callee-Saved      |
| `r6`     | SP   | **Stack Pointer**. Points to the current TOP of the stack.   | Callee-Saved      |
| `r7`     | LR   | **Link Register**. Holds the return address for subroutines. | Caller-Saved      |

### Caller-Saved vs Callee-Saved

- **Caller-Saved** (`r1-r3`, `r7`): If the caller cares about what is in these registers, it must be `push`ed to the
  stack _before_ calling another subroutine.
- **Callee-Saved** (`r4-r6`): If the subroutine (the callee) uses these registers, it must `push` them onto the stack at
  the start, and `pop` them back right before returning in REVERSE order!!

## The Ascending Stack Pointer (`r6`, the star of the show!!)

The Stack Pointer (`r6`) must always point to a valid user-declared stack in memory via LEAF formats. Keep in mind that
in strict conformance with the Lx compiler macros, the stack is always **ascending** (Grows **upwards**):

- **Pushing (`push rA`):** Stores `rA` at the current stack pointer,, then increments `r6`:
  ```assembly
  sw r1 [r6 + #0]
  addi r6 r6 #1
  ```

- **Popping (`pop rA`):** Decrements `r6`, then rreads the value from memory:
  ```assembly
  addi r6 r6 #-1
  lw r1 [r6 + #0]
  ```

## Calling Subroutines

Place your arguments in `r1`, `r2`, and `r3`. Then use the `call` macro.

The `call` macro loads the target address and uses `jalr r7 ...` to jump and save the return address in `r7` at the same
time.

```assembly
// Calling a multiplication subroutine. (r1 = r1 * r2)
movi r1 #10         // Argument 1
movi r2 #5          // Argument 2

call math_multiply  // Jumps to target and saves return address in r7!
// When we return here, the answer (#50) will be in r1!!
```

## Writing a Subroutine

Assume your arguments are in `r1`, `r2`, and `r3`. If you need to use `r4`,`r5` or even `r6` & `r7, remember the
**Callee-Saved** convention!! You must back them up in exact reverse order first!!

```assembly
math_multiply:
    // 1. Prologue: backup callee-saved registers if used
    push r4
    push r5
    
    // 2. Subroutine logic using r1 to r5
    // ...
    // Place final answer in r1
    
    // 3. Epilogue: restore callee-saved registers in reverse order!
    pop r5
    pop r4
    
    // 4. Return to caller 
    ret     // Expands to: jalr r0, r7, #0
```

## Process Startup Stack Contract (`argc`, `argv`)

When a process is spawned by the OS, the loader pre-populates the ascending user stack

| Offset             | Content     | Description                                               |
|--------------------|-------------|-----------------------------------------------------------|
| `[SP + 0]`         | `argc`      | 16-bit integer denoting argument count                    |
| `[SP + 1]`         | `argv[0]`   | Logical pointer to null-terminated executable name string |
| `[SP + 2]`         | `argv[1]`   | Logical pointer to argument string 1                      |
| `[SP + N]`         | `argv[N-1]` | Logical pointer to argument string $N-1$                  |
| `[SP + N + 1]`     | `0x0000`    | Null sentinel terminating the pointer array               |
| `[SP + N + 2 ...]` | String Heap | Raw character arrays holding command arguments            |

At the entry point of `main`:

* `r1` holds `argc`
* `r2` holds pointer to `argv`
* `r6` (`SP`) points to the top of the startup stack frame
* `r7` (`LR`) is set to `0x0000`

---

_(If you forget `ret`, you might end up with arbitrary code execution or an infinite loop, depending on linking
order!!)_