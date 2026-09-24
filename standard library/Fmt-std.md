---

# 2. `wiki/standard-library/Fmt.md`

```markdown
[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# Formatting & Conversions (`lib/fmt.lx`)

The **Fmt** library provides numerical parsing, integer-to-string conversions, in-place string reversal, and formatted console printing.

---

## API Summary

| Subroutine & Signature                             | Description                                                       |   Clobbers   | Notes                                            |
|----------------------------------------------------|-------------------------------------------------------------------|:------------:|--------------------------------------------------|
| `printf(r1: String, r2: ShortArray) -> Unit`       | Formatted console output supporting `%d`, `%x`, `%s`, `%c`, `%%`. | `r1, r2, r3` | Uses internal buffer `printf_buf`.               |
| `itoa(r1: Short, r2: CharArray) -> r1: CharArray`  | Converts signed integer to decimal ASCII.                         |   `r2, r3`   | Handles negative numbers (`-`). Null-terminates. |
| `itox(r1: UShort, r2: CharArray) -> r1: CharArray` | Converts 16-bit integer to uppercase hex ASCII.                   |   `r2, r3`   | Produces format like `"30AF"`. Null-terminates.  |
| `str_toi(r1: String) -> r1: Short`                 | Parses decimal string into signed integer.                        |   `r2, r3`   | Stops at null terminator.                        |
| `str_tox(r1: String) -> r1: UShort`                | Parses hexadecimal string into 16-bit integer.                    |   `r2, r3`   | Stops at null terminator.                        |
| `str_rev(r1: CharArray, r2: CharArray) -> Unit`    | Reverses characters in-place between start `r1` and end `r2`.     | `r1, r2, r3` | Used internally by `itoa` and `itox`.            |

---

## `printf` Format Specifiers

* `%d`: Signed 16-bit decimal integer
* `%x`: Uppercase 16-bit hexadecimal integer
* `%s`: Pointer to a null-terminated string
* `%c`: Single ASCII character code
* `%%`: Literal `%` character

---

## Ink Assembly Example

```assembly
main:
	movi r6 stack

	// Populate argument array: [15, 25, 40]
	movi r2 args
	movi r1 #15
	sw r1 [r2 + #0]
	movi r1 #25
	sw r1 [r2 + #1]
	movi r1 #40
	sw r1 [r2 + #2]

	// Format and print: "15 + 25 = 40"
	movi r1 fmt_string
	movi r2 args
	call printf

	halt

fmt_string:
	.fill "%d + %d = %d\n\0"

args:
	.space 3

stack:
	.space 100