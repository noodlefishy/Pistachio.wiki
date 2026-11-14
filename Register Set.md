The **Pistachio cpu** has a very minimal register file consisting of only **8** general-purpose registers, alongside
five internal system control registers. Every register is exactly 16 bits wide, meaning they can hold any integer or
memory address natively!!

## The Register File

While the registers are structurally identical in hardware, software convention assigns specific roles to each to ensure
different programmes share conventions for interoperability:

| Register | Mnemonic | Hardware Behaviour                       | Software Role (`abi`)                                        |
|:---------|:---------|:-----------------------------------------|:-------------------------------------------------------------|
| **`r0`** | `zr`     | **Zero Register**. Hardwired to `0x0000` | Used for clearing registers, constant comparisons, and jumps |
| **`r1`** | `a1``    | Read/Write                               | First subroutine argument, primary return value, syscall id  |
| **`r2`** | `a2`     | Read/Write                               | Second subroutine argument, ipc responder/requester pid      |
| **`r3`** | `a3`     | Read/Write                               | Third subroutine argument, ipc payload word 0                |
| **`r4`** | `t1`     | Read/Write                               | Scratch / temporary register (callee-saved), ipc word 1      |
| **`r5`** | `t2`     | Read/Write                               | Scratch / temporary register (callee-saved), ipc word 2      |
| **`r6`** | `sp`     | Read/Write                               | **Stack Pointer**. Points to the ascending top of the stack  |
| **`r7`** | `lr`     | Read/Write                               | **Link Register**. Stores return addresses for subroutines   |

## Internal / System Registers

The cpu utilises five hidden hardware registers that aren't directly addressed by standard arithmetic instructions
(exposed to Ring 0 via `0xFFE0`–`0xFFE3`):

* **`pc` (Program Counter):** Holds the address of the next instruction to fetch (physical in Ring 0; logical offset
  from
  `pbr` in Ring 1). Automatically increments by `1` during fetch.
* **`epc` (Exception Program Counter):** Safely latches `pc` whenever a software trap (`vSyscall`) or hardware interrupt
  occurs so the kernel can resume the thread via `vRti`.
* **`pbr` (Partition Base Register):** Physical base address added to valid Ring 1 memory accesses.
* **`plr` (Partition Limit Register):** Logical partition limit; accesses $\ge \text{plr}$ in Ring 1 trigger `vSegv`.
* **`flags` (Status Flags):** Interrupt control register (Bit 0 enables or masks `pic` hardware interrupts).


