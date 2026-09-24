[← Back to Standard Library](https://github.com/noodlefishy/Pistachio/wiki/Standard-Library-API-Reference)

# Mathematical Algorithms & PRNG (`lib/maths.lx`)

The **Maths** library provides arithmetic routines, comparisons, and pseudorandom number generators (PRNG) with weighted
distribution helpers.

---

## API Summary

| Subroutine & Signature                                                 | Description                                               |   Clobbers   | Notes                                             |
|------------------------------------------------------------------------|-----------------------------------------------------------|:------------:|---------------------------------------------------|
| `multiply(r1: Short, r2: Short) -> r1: Short`                          | 16-bit integer multiplication.                            |   `r2, r3`   | Shift-and-add algorithm (16 cycles).              |
| `divide(r1: Short, r2: Short) -> (r1: Short, r3: Short)`               | Unsigned binary long division.                            |     `r2`     | **`r1 = Quotient`**, **`r3 = Remainder`**.        |
| `modulus(r1: Short, r2: Short) -> r1: Short`                           | Computes `r1 % r2` using `divide`.                        |   `r2, r3`   | Returns remainder in `r1`.                        |
| `subtract(r1: Short, r2: Short) -> r1: Short`                          | Two's Complement subtraction `r1 - r2`.                   |     `r2`     | In-place subtraction.                             |
| `lessThan(r1: Short, r2: Short) -> r1: Boolean`                        | Compares `r1 < r2` via Sign Bit isolation.                |   `r2, r3`   | Returns `$SBIT` (`-32768`) if true, `0` if false. |
| `random(r1: Short) -> r1: Short`                                       | Knuth LCG step: $(25173 \cdot X_n + 13849) \pmod{65536}$. |   `r2, r3`   | Output is seed for next step.                     |
| `random_noise_array(r1: Short, r2: ShortArray) -> Unit`                | Fills `r2` with `r1` raw 16-bit noise words.              | `r1, r2, r3` | Uses persistent internal seed.                    |
| `random_bool_array(r1: Short, r2: ShortArray) -> Unit`                 | Fills array with `0` or `1` (50% probability).            | `r1, r2, r3` | Uses high-entropy Sign Bit (`$SBIT`).             |
| `random_weighted_array(r1: Short, r2: ShortArray, r3: UShort) -> Unit` | Fills array with `0` or `1` weighted by threshold.        | `r1, r2, r3` | **15-bit safe:** immune to overflow errors.       |

---

## 15-Bit Overflow-Free Probability Scale

When calling `random_weighted_array`, pass threshold values scaled between `0x0000` and `$MXIT` (`0x7FFF` / `32767`):

| Threshold | Decimal | True Probability | Typical Use Case                                |
|:---------:|:-------:|:----------------:|-------------------------------------------------|
| `0x0000`  |   `0`   |      **0%**      | Empty canvas (all 0)                            |
| `0x1000`  | `4096`  |    **12.5%**     | Sparse starfield / particles                    |
| `0x2000`  | `8192`  |     **25%**      | **Game of Life seed** (prevents overpopulation) |
| `0x4000`  | `16384` |     **50%**      | Balanced coin flip                              |
| `0x6000`  | `24576` |     **75%**      | Dense noise                                     |
| `0x7FFF`  | `32767` |     **100%**     | Fully populated (all 1)                         |