[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# String Manipulation (`lib/string.lx`)

The **String** library provides routines for operating on null-terminated ASCII character sequences.

---

## API Summary

| Subroutine & Signature                                | Description                               | Clobbers | Notes                                         |
|-------------------------------------------------------|-------------------------------------------|:--------:|-----------------------------------------------|
| `str_len(r1: String) -> r1: Short`                    | Returns character count excluding `\0`.   | `r2, r3` | Counts until `\0`.                            |
| `str_cmp(r1: String, r2: String) -> r1: Short`        | Lexicographical string comparison.        | `r2, r3` | Returns `0` if identical, or character delta. |
| `str_cpy(r1: CharArray, r2: String) -> r1: CharArray` | Copies `r2` into destination buffer `r1`. | `r2, r3` | Includes trailing `\0`.                       |
| `str_cat(r1: CharArray, r2: String) -> r1: CharArray` | Appends `r2` to end of `r1` in-place.     | `r2, r3` | Destination buffer must have capacity.        |