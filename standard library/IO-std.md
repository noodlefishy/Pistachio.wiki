[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# Terminal Console I/O (`lib/io.lx`)

The **IO** library manages text streaming and keyboard polling routines, interfacing with either the Terminal Console
mmio controller (`0xFF00`–`0xFF02`) or microkernel standard streams.

---

## Bare-Metal vs Operating System Mode

- **Bare-Metal Mode:** Routines write directly to mmio `0xFF00` and read from `0xFF01`.
- **OS Mode (Microkernel):** Unprivileged user processes cannot touch `0xFF00` directly. Instead, `prints` and `readln`
  stream data through **Standard Output (`fd 1`)** and **Standard Input (`fd 0`)** via microkernel `ipc` calls
  (`fsWrite`
  / `fsRead` or the Console Server).

> **The Redirection Superpower:** Because os mode uses abstract file descriptors instead of hardcoded mmio addresses,
> your programs automatically support shell redirection (`program > output.txt`) and pipeline chaining!!

---

## API Summary

| Subroutine & Signature                   | Description                                           | Clobbers | Ownership                                     |
|------------------------------------------|-------------------------------------------------------|:--------:|-----------------------------------------------|
| `prints(r1: String) -> Unit`             | Streams null-terminated string to console or `fd 1`.  | `r1, r2` | Non-allocating.                               |
| `readln(r1: CharArray) -> r1: CharArray` | Reads input from console or `fd 0` until `\n`.        | `r2, r3` | Returns original buffer pointer.              |
| `readln_dynamic() -> r1: CharArray`      | Reads arbitrary-length input, doubling heap capacity. | `r2, r3` | **Caller owns buffer:** Must call `free(r1)`. |

---

## Ink Assembly Example

```assembly
main:
	movi r6 stack

	// Print prompt
	movi r1 msg_prompt
	call prints

	// Read input into pre-allocated buffer
	movi r1 input_buf
	call readln

	// Echo response
	movi r1 msg_echo
	call prints
	movi r1 input_buf
	call prints

	halt

msg_prompt:
	.fill "Enter text: \0"

msg_echo:
	.fill "\nYou entered: \0"

input_buf:
	.space 30

stack:
	.space 100
```