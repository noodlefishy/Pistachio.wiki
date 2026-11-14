This documents how userland tasks are isolated in memory and managed across dynamic partitions using hardware base and
limit translation. It covers partition boundaries, mmio bypass rules, the ascending stack contract, heap expansion,
cross-space copies, and the binary layout.

## The Base & Limit Protection Model

Pistachio avoids the latency and memory overhead of multi-level page tables by enforcing deterministic hardware base
(`pbr`) and limit (`plr`) registers per thread. Every userland process is linked to assume an identical logical
zero-origin address space:

$$0 \le \text{Logical Address} < \text{pLimit}$$

### Translation Invariants

When the cpu executes in **Ring 1**:

1. **Authorised mmio Bypass:** If a data load (`lw`) or store (`sw`) targets an mmio register inside an allowed device
   range and the active thread holds the matching `ablDev*` capability bit in `pState`, hardware bypasses `pbr`/`plr`
   translation and routes directly to that device. Ring 0 system devices (`0xFFE0`–`0xFFE3`, `pit` `0xFF10`–`0xFF13`,
   and `pic` `0xFF20`–`0xFF23`) are strictly Ring 0 only and never exposed via `ablDev*`. Any unauthorised mmio access
   immediately traps to `vSegv` (`0x03`).
2. **Limit Enforcement:** For all non-authorised memory accesses and instruction fetches, the logical address must
   satisfy:
   $$0 \le \text{Logical Address} < \text{pLimit}$$
3. **Dynamic Translation:** Valid instruction fetches, loads (`lw`), stores (`sw`), and user-initiated dma offsets are
   translated in hardware:
   $$\text{Physical Address} = \text{Logical Address} + \text{pBase}$$
4. **Fault Abort:** Any operation where $\text{Logical Address} \ge \text{pLimit}$ (outside authorised device mmio) or
   any unprivileged attempt to access Ring 0 memory immediately halts writeback and traps to `vSegv` (`0x03`).

---

## Process Memory Layout & Ascending Stack Invariant

Every process partition is allocated as a contiguous block within physical User Partition Space (`0x3000` to `0xFDFF`),
ordered from lowest to highest logical offset:

| Segment             | Logical Address Range    | Growth Direction | Description                                            |
|---------------------|--------------------------|------------------|--------------------------------------------------------|
| **Loaded Image**    | `0x0000` – `lfImageSz`   | Fixed            | Executable machine code mixed with data                |
| **Trailing bss**    | `lfImageSz` – `bssEnd`   | Fixed            | Optional zero-filled `bss` segment                     |
| **User Heap**       | `bssEnd` – `pTopHeap`    | Upward           | Dynamic heap expanded toward the stack via `sysBrk`    |
| **Unallocated Gap** | `pTopHeap` – `stackBase` | —                | Free buffer separating dynamic heap from user stack    |
| **User Stack**      | `stackBase` – `pLimit`   | Upward           | Ascending stack tracked by `r6` (`sp`) toward `pLimit` |

### Stack Direction Standard

In conformance with the standard Pistachio `push`/`pop` hardware macros, **all user stacks in Pistachio-16 are strictly
ascending**:

- **`push rA`** executes: `sw rA [r6 + #0]; addi r6 r6 #1` (writes current word, increments pointer upward).
- **`pop rA`** executes: `addi r6 r6 #-1; lw rA [r6 + #0]` (decrements pointer downward, reads value).
- **Stack Collision Invariant:** The logical user stack pointer `r6` must never reach or exceed `pLimit`. If an
  ascending push accesses `r6 >= pLimit`, a `vSegv` fault is asserted.

---

## Dynamic Heap Growth Protocol (`sysBrk`)

Dynamic memory management (`alloc.lx`) expands its memory pool via `sysBrk` (`0x0A`):

1. The calling thread places the requested logical heap ceiling in `r2`.
2. The kernel verifies that the requested ceiling neither exceeds the partition limit nor collides with the active
   stack:
   $$\text{r2} < \text{pLimit}, \quad \text{r2} + \text{stackSafetyMargin} < \text{Current Logical sp}$$
3. If valid, the kernel updates `pTopHeap = r2` and returns the new boundary in `r1`.
4. If the requested break collides with the active ascending stack or exceeds `pLimit`, the call fails with `errNoMem`
   (`-2`).

---

## Cross-Address-Space Memory Transfer (`sysVmCopy`)

Because isolated threads cannot read or write to logical addresses outside their own `pbr`/`plr` partition, inter-task
bulk data streaming uses `sysVmCopy` (`0x0C`):

- **Caller Registers:**
    - `r2`: Target `pid`
    - `r3`: Source pointer (logical address within caller partition)
    - `r4`: Destination pointer (logical address within target partition)
    - `r5`: Word count ($1 \le N \le 4096$)
- **Kernel Verification Protocol:**
    1. The kernel looks up the target pcb from `r2`. If invalid, `stFree`, or `stZombie`, returns `errNotFound` (`-3`).
    2. Asserts: $\text{Caller Logical Source} + N \le \text{Caller pLimit}$.
    3. Asserts: $\text{Target Logical Dest} + N \le \text{Target pLimit}$.
    4. Translates both pointers via each thread's `pBase` and performs a supervisor-mediated copy.
    5. Returns words transferred in `r1`.

---

## Executable Binary Format (Leaf v2)

Executable files (`.ln`) and resident boot modules use the **Loomy Executable Arbitrary Format version 2**:

| Offset | Symbol      |  Size  | Semantic Meaning                                                     |
|:------:|-------------|:------:|----------------------------------------------------------------------|
| `0x00` | `lfMagic`   | 1 word | Magic identifier: `0x1E00` ("lx")                                    |
| `0x01` | `lfVersion` | 1 word | Format revision: `0x0002`                                            |
| `0x02` | `lfEntry`   | 1 word | Logical entry point offset (relative to `pBase`, typically `0x0000`) |
| `0x03` | `lfImageSz` | 1 word | Total payload words to load from a file (mixed code and data)        |
| `0x04` | `lfBssSz`   | 1 word | Uninitialised zero-fill `bss` segment size in words                  |
| `0x05` | `lfStkSz`   | 1 word | Initial stack reservation in words                                   |
| `0x06` | `lfFlags`   | 1 word | Requested ability bitmask (`ablSys*`, `ablDev*`)                     |

> **Capability Enforcement:** On launch, the loader computes `effectiveCaps = lfFlags & inAbl` and passes it in `r5` of
> `sysSpawn` (`0x03`). The kernel constrains `effectiveCaps` by the caller's rights and stores `(effectiveCaps << 4)`
> into the upper bits of `pState`, preventing untrusted binaries from elevating their own hardware access.

---

## Process Initialisation Stack Frame (`argc`, `argv`)

When a thread is spawned via `sysSpawn` (`0x03`), the loader structures the new partition:

1. Program image and zeroed `bss` are placed starting at logical `0x0000`.
2. `pTopHeap` is initialised to the first logical word following the `bss` segment.
3. The ascending user stack area begins at `stackBase = pTopHeap + 128` (providing dynamic heap clearance).
4. Arguments are laid out starting at `stackBase` in ascending order, with `r6` (`sp`) initialised immediately above the
   argument string heap so subsequent `push` instructions grow safely upward:

| Stack Offset              | Content     | Description                                    |
|---------------------------|-------------|------------------------------------------------|
| `[stackBase + 0]`         | `argc`      | 16-bit integer denoting argument count         |
| `[stackBase + 1]`         | `argv[0]`   | Logical pointer to null-terminated binary name |
| `[stackBase + 2]`         | `argv[1]`   | Logical pointer to argument string 1           |
| `[stackBase + N]`         | `argv[N-1]` | Logical pointer to argument string $N-1$       |
| `[stackBase + N + 1]`     | `0x0000`    | Null sentinel terminating the pointer array    |
| `[stackBase + N + 2 ...]` | String Heap | Null-terminated ascii arrays holding arguments |

### Register State on Entry

- **`r1`:** Set to `argc`
- **`r2`:** Set to logical address of `argv[0]` (`stackBase + 1`)
- **`r6` (`sp`):** Points immediately above the string heap (ready for ascending `push`)
- **`r7` (`lr`):** Initialised to `0x0000` (forces safe exit if `main` returns)