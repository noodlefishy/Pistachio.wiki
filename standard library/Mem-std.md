[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# Memory Block Operations (`lib/mem.lx`)

The **Mem** library provides operations on contiguous blocks of 16-bit word RAM.

---

## API Summary

| Subroutine & Signature                                                 | Description                                |   Clobbers   | Notes                                 |
|------------------------------------------------------------------------|--------------------------------------------|:------------:|---------------------------------------|
| `mem_set(r1: ShortArray, r2: Short, r3: Short) -> r1: ShortArray`      | Fills `r3` words at `r1` with value `r2`.  |   `r2, r3`   | Returns original `r1`.                |
| `mem_cpy(r1: ShortArray, r2: ShortArray, r3: Short) -> r1: ShortArray` | Copies `r3` words from `r2` to `r1`.       | `r2, r3, r5` | **Disjoint buffers only.**            |
| `mem_cmp(r1: ShortArray, r2: ShortArray, r3: Short) -> r1: Short`      | Compares `r3` words between `r1` and `r2`. |   `r2, r3`   | Returns `0` if equal, or difference.  |
| `mem_mov(r1: ShortArray, r2: ShortArray, r3: Short) -> r1: ShortArray` | Overlap-safe memory block copy.            |   `r2, r3`   | Automatically selects copy direction. |

---

## Detailed Notes

### `mem_mov`

* **Signature:** `mem_mov(r1: ShortArray, r2: ShortArray, r3: Short) -> r1: ShortArray`
* **Description:** Safely copies `r3` words from `r2` (`src`) to `r1` (`dest`). Unlike `mem_cpy`, it compares pointer
  addresses and automatically selects forward or backward copying to guarantee no data corruption when regions overlap.