---

# 4. `wiki/standard-library/IO.md`

```markdown
[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# Terminal Console I/O (`lib/io.lx`)

The **IO** library manages text streaming and keyboard polling routines, interfacing directly with the Terminal Console MMIO controller (`0xFF00`–`0xFF02`).

---

## API Summary

| Subroutine & Signature                   | Description                                           | Clobbers | Ownership                                     |
|------------------------------------------|-------------------------------------------------------|:--------:|-----------------------------------------------|
| `prints(r1: String) -> Unit`             | Streams null-terminated string to MMIO `0xFF00`.      | `r1, r2` | Non-allocating.                               |
| `readln(r1: CharArray) -> r1: CharArray` | Reads keyboard input into buffer until Enter (`\n`).  | `r2, r3` | Returns original buffer pointer.              |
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