[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# Linked List Data Structure (`lib/linked_lists.lx`)

The **Linked Lists** library provides an object-oriented, dynamically allocated singly linked list. A 2-word **List
Descriptor** encapsulates list state, avoiding double-pointer (`headRef`) complexity and offering $O (1)$ size queries.

---

## Memory Structure

### List Descriptor Object (2 words)

```text
[ list + #0 ] : head (Node* or 0 for NULL)
[ list + #1 ] : size (UShort count of active nodes)
```

### Node Object (2 words)

```text
[ node + #0 ] : data (Short payload)
[ node + #1 ] : next (Node* or 0 for NULL terminator)
```

---

## API Summary

| Subroutine & Signature                                                      | Description                                             |   Clobbers   | Ownership                                  |
|-----------------------------------------------------------------------------|---------------------------------------------------------|:------------:|--------------------------------------------|
| `linked_list_create() -> r1: LinkedList`                                    | Allocates new 2-word list descriptor on heap.           |     None     | **Caller owns list:** Must call `destroy`. |
| `linked_list_create_node(r1: Short) -> r1: Node`                            | Allocates a 2-word node `[data, next=NULL]`.            |     None     | Internal helper.                           |
| `linked_list_insert_at_front(r1: LinkedList, r2: Short) -> Unit`            | Prepends new node to head of list.                      |   `r1, r2`   | Increments `list->size`.                   |
| `linked_list_insert_at_index(r1: LinkedList, r2: Short, r3: Short) -> Unit` | Slices new node into list at 0-based index.             | `r1, r2, r3` | Appends to tail if index exceeds size.     |
| `linked_list_remove_at_index(r1: LinkedList, r2: Short) -> Unit`            | Removes node at index and frees memory.                 | `r1, r2, r3` | Decrements `list->size`. Safe if empty.    |
| `linked_list_print_list(r1: LinkedList) -> Unit`                            | Prints `[Size: N] 10 -> 20 -> NULL` to terminal.        | `r1, r2, r3` | Uses local stack frame for `itoa` buffer.  |
| `linked_list_destroy(r1: LinkedList) -> Unit`                               | Traverses list, frees all nodes, then frees descriptor. |   `r1, r2`   | Frees all associated heap memory.          |

---

## Ink Assembly Example

```assembly
main:
	movi r6 stack
	call heap_init

	// Create dynamic list
	call linked_list_create
	mov r4 r1 // r4 = list handle

	// Insert elements
	mov r1 r4
	movi r2 #30
	movi r3 #0
	call linked_list_insert_at_index

	mov r1 r4
	movi r2 #10
	movi r3 #0
	call linked_list_insert_at_index

	// Prints: [Size: 2] 10 -> 30 -> NULL
	mov r1 r4
	call linked_list_print_list

	// Cleanup
	mov r1 r4
	call linked_list_destroy

	halt

stack:
	.space 100
```
