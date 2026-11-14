The Application Binary Interface (aka `abi`) is the standard set of rules for how subroutines and operating system
services communicate in Ink Assembly. By following these rules, you guarantee that functions written in different files
will work flawlessly with each other!!

## Register Responsibilities

Every register has a specific job during subroutine calls and system requests.

| Register | Name | Role / Usage                                                 | Preservation Rule             |
|----------|------|--------------------------------------------------------------|-------------------------------|
| `r0`     | `zr` | Always 0.                                                    | N/A                           |
| `r1`     | `a1` | Argument 1, function return value, and syscall id            | Caller-Saved                  |
| `r2`     | `a2` | Argument 2, syscall arg 1, and ipc target pid                | Caller-Saved                  |
| `r3`     | `a3` | Argument 3, syscall arg 2, and ipc payload word 0            | Caller-Saved                  |
| `r4`     | `t1` | Scratch register, syscall arg 3, and ipc payload word 1      | Callee-Saved *(ipc clobbers)* |
| `r5`     | `t2` | Scratch register, syscall arg 4, and ipc payload word 2      | Callee-Saved *(ipc clobbers)* |
| `r6`     | `sp` | **Stack Pointer**. Points to the current top of the stack.   | Callee-Saved                  |
| `r7`     | `lr` | **Link Register**. Holds the return address for subroutines. | Caller-Saved                  |

### Caller-Saved vs Callee-Saved

- **Caller-Saved** (`r1`–`r3`, `r7`): If the caller cares about what is in these registers, it must `push` them to the
  stack _before_ calling another subroutine.
- **Callee-Saved** (`r4`–`r6`): If the subroutine (the callee) uses these registers, it must `push` them onto the stack
  at the start, and `pop` them back right before returning in **reverse order**!!
- **Ipc Note:** While `r4` and `r5` are callee-saved for normal `call` subroutines, `sysIpcRequest` and `sysIpcRespond`
  overwrite `r1`–`r5` with incoming/reply payload words on return. Save `r4` and `r5` before making an ipc syscall if
  they hold live locals!

## The Ascending Stack Pointer (`r6`, the star of the show!!)

The Stack Pointer (`r6`) must always point to a valid user-declared stack in memory via Leaf formats. Keep in mind that
in strict conformance with the `lx` compiler macros, the stack is always **ascending** (grows **upwards**):

- **Pushing (`push rA`):** Stores `rA` at the current stack pointer, then increments `r6`:
  ```assembly
  sw r1 [r6 + #0]
  addi r6 r6 #1
  ```

- **Popping (`pop rA`):** Decrements `r6`, then reads the value from memory:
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

Assume your arguments are in `r1`, `r2`, and `r3`. If you need to use `r4`, `r5`, or `r7`, remember the **Callee-Saved**
convention!! You must back them up first and restore them in exact reverse order!!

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
	ret // Expands to: jalr r0, r7, #0
```

## Process Startup Stack Contract (`argc`, `argv`)

When a process is spawned by the os via `sysSpawn`, the loader places the startup arguments starting at `stackBase`
(`pTopHeap + 128`) and sets `r6` (`sp`) immediately **above** the string heap so that the first `push` does not
overwrite `argc` or `argv`:

| Offset                    | Content     | Description                                               |
|---------------------------|-------------|-----------------------------------------------------------|
| `[stackBase + 0]`         | `argc`      | 16-bit integer denoting argument count                    |
| `[stackBase + 1]`         | `argv[0]`   | Logical pointer to null-terminated executable name string |
| `[stackBase + 2]`         | `argv[1]`   | Logical pointer to argument string 1                      |
| `[stackBase + N]`         | `argv[N-1]` | Logical pointer to argument string $N-1$                  |
| `[stackBase + N + 1]`     | `0x0000`    | Null sentinel terminating the pointer array               |
| `[stackBase + N + 2 ...]` | String Heap | Null-terminated ascii arrays holding command arguments    |

At the entry point of `main`:

* `r1` holds `argc`
* `r2` holds logical pointer to `argv[0]` (`stackBase + 1`)
* `r6` (`sp`) points immediately above the string heap (ready for ascending `push`)
* `r7` (`lr`) is set to `0x0000`

---

_(If you forget `ret`, you might end up with arbitrary code execution or an infinite loop, depending on linking
order!!)_