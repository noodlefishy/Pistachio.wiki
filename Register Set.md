The **Pistachio cpu** has a very minimal register file consisting of only **8** general-purpose registers.  
Alongside two internal system control registers. Every register is exactly 16 bits wide meaning they can hold any
integer or memory address natively!!

## The Register File

While the registers are structurally identical in hardware, software convention request specific roles for each to
ensure different programmes share conventions for interoperability

| Register | Mnemonic  | Hardware Behaviour                       | Software Role (ABI)                                           |
|:---------|:----------|:-----------------------------------------|:--------------------------------------------------------------|
| **`r0`** | `zr`      | **Zero Register**. Hardwired to `0x0000` | Used for clearing registers, constant comparisons, and jumps. |
| **`r1`** | `a1`/`rv` | Read/Write.                              | First subroutine argument and the primary Return Value.       |
| **`r2`** | `a2`      | Read/Write.                              | Second subroutine argument.                                   |
| **`r3`** | `a3`      | Read/Write.                              | Third subroutine argument.                                    |
| **`r4`** | `t1`      | Read/Write.                              | General purpose scratch / temporary register (Callee-Saved).  |
| **`r5`** | `t2`      | Read/Write.                              | General purpose scratch / temporary register (Callee-Saved).  |
| **`r6`** | `sp`      | Read/Write.                              | **Stack Pointer**. Points to the top of the stack.            |
| **`r7`** | `lr`      | Read/Write.                              | **Link Register**. Stores return addresses for subroutines.   |



## Internal / System Registers

The CPU utilises two hidden hardware registers that aren't directly utilised by standard arithmetic instructions:

* **`pc` (Program Counter):** A 16-bit register holding the absolute memory address of the next instruction to fetch. It
  automatically increments by 1 during the fetch cycle.
* **`epc` (Exception Program Counter):** A 16-bit register that safely stores the state of `pc` whenever a software
  trap (`syscall`) or hardware interrupt occurs. This allows the kernel to resume the interrupted programme exactly
  where it left off!!

