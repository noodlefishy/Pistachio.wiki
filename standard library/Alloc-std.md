[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# Dynamic Heap Allocation (`lib/alloc.lx`)

The **Alloc** library implements a dynamic memory manager using an **Implicit Free List** with **Block Splitting** and
boundary tags.

---

## Memory Structure

Every allocated block on the heap is preceded by a 1-word metadata header at $\text{payload\_address} - 1$:

* **Bits 15–1:** Block size in words (always aligned to an even number of words).
* **Bit 0:** Allocation status flag (`1` = USED, `0` = FREE).
* A terminal header containing `0x0000` marks the end of the heap.

---

## API Summary

| Subroutine & Signature                | Description                                           | Clobbers | Ownership                                                       |
|---------------------------------------|-------------------------------------------------------|:--------:|-----------------------------------------------------------------|
| `heap_init() -> Unit`                 | Initialises the internal heap space and end sentinel. | `r1, r2` | Must be called before `alloc`.                                  |
| `alloc(r1: Short) -> r1: ShortArray?` | Allocates a memory block of the requested size.       | `r2, r3` | **Caller owns memory:** Must call `free(r1)`. Returns 0 on OOM. |
| `free(r1: ShortArray?) -> Unit`       | Returns an allocated block to the free pool.          | `r2, r3` | Safe if `r1 == 0` (NULL).                                       |

---

## Ink Assembly Example

```assembly
main:
	movi r6 stack
	call heap_init

	// Allocate a 10-word buffer
	movi r1 #10
	call alloc
	beq r1 r0 .oom
	mov r4 r1 // r4 = allocated buffer pointer

	// Store data in buffer
	movi r2 #42
	sw r2 [r4 + #0]

	// Free memory when finished
	mov r1 r4
	call free

	halt

	.oom:
		halt

stack:
	.space 100