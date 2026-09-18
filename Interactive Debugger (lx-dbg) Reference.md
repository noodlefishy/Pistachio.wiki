The **`lx-dbg`** interactive debugger is a GDB-like Read-Eval-Print Loop (REPL) integrated directly into the Pistachio
Tool Chain. It hooks into the CPU's fetch-decode-execute loop to provide instruction stepping, hardware register
tracing, live memory disassembly, and symbol-aware breakpoints.

---

## Attaching the Debugger

Append the `--debug` flag to any execution command (`-i` to run from source, or `-r` to run pre-compiled binaries):

```bash
# Compile, link, and attach debugger at the 0x3000 entry point
./lx -i main.lx "program files/lib" --debug

# Attach debugger to a pre-compiled binary
./lx -r out.bin --debug
```

When attached, execution pauses before the first instruction executes, presenting the debugger prompt:

```text
[lx-dbg] Interactive Debugger attached
(lx-dbg) > 
```

---

## ⌨Command Reference

Commands are case-insensitive. Arguments can be **decimal numbers**, **hexadecimal memory addresses** (prefixed with
`0x`), or **symbolic label names** resolved from the Linker's symbol map (`out.map`)

### 1. Execution Control

| Command    | Shorthand | Syntax           | Description                                                                |
|:-----------|:---------:|:-----------------|:---------------------------------------------------------------------------|
| `step`     |    `s`    | `step [N]`       | Executes the next instruction (or next `N` instructions)                   |
| `continue` |    `c`    | `continue`       | Resumes execution at full speed until a breakpoint is hit or the CPU halts |
| `until`    |    `u`    | `until <target>` | Runs silently until `pc` reaches the specified hex address or label        |

> Pressing <kbd>Enter</kbd> on a blank line repeats the last executed command. This allows rapid single-stepping simply
> by holding or repeatedly tapping <kbd>Enter</kbd>!

---

### 2. Breakpoint Management

| Command       | Shorthand | Syntax           | Description                                           |
|:--------------|:---------:|:-----------------|:------------------------------------------------------|
| `break`       |    `b`    | `break <target>` | Sets a breakpoint at a hex address or symbolic label. |
| `clear`       |     —     | `clear <target>` | Removes an existing breakpoint.                       |
| `breakpoints` |   `bk`    | `breakpoints`    | Lists all currently active breakpoints.               |

#### Examples

```text
(lx-dbg) > break alloc
Breakpoint set at 0x3321

(lx-dbg) > break 0x3008
Breakpoint set at 0x3008

(lx-dbg) > bk
Active Breakpoints:
  - 0x3321 (alloc)
  - 0x3008 ()

(lx-dbg) > clear alloc
Breakpoint cleared.
```

---

### 3. State & Register Inspection

#### `regs`

Dumps the current state of all 8 general-purpose CPU registers in both signed decimal and 16-bit hexadecimal

```text
(lx-dbg) > regs
--- Registers ---
  R0 : 0 (0x0000)
  R1 : 42 (0x002A)
  R2 : 0 (0x0000)
  R3 : 100 (0x0064)
  R4 : 0 (0x0000)
  R5 : 0 (0x0000)
  R6 : 12300 (0x300C)
  R7 : 12291 (0x3003)
```

---

### 4. Memory Inspection & Smart Disassembly

#### `mem` / `x` (Raw Memory Dump)

Inspects sequential memory starting from a target address (or the current `pc` if omitted).

```text
mem [target] [count]
x   [target] [count]
```

* **`target`**: Hex address or symbol label (defaults to current `pc`).
* **`count`**: Number of 16-bit words to display (defaults to `8`).

```text
(lx-dbg) > mem 0x3000 4
--- Memory Dump ---
	0x3000: 7CE0
	0x3001: 3F83
	0x3002: E380
	0x3003: 7DC0
```

#### `xvon` (Von Neumann Live Disassembly)

Reads memory through the **Smart Disassembler**, displaying the raw instruction words, resolved label scopes, and
reconstructing high-level synthetic macros (`movi`, `call`, `push`, `pop`, `sub`, `bne`, etc.).

```text
xvon [target] [count]
```

```text
(lx-dbg) > xvon 0x3000 4
--- Von Numan Memory Dump ---
	0x3000: 7CE0 3F83        //              movi R7, 0x3003 (#12291)
	0x3002: E380             //              jalr R0, R7, 0
	0x3003: 7DC0 3F0A        // main:        movi R6, 0x300A (#12298)
	0x3005: 7CE0 3F8D E380   //              call heap_init
```

---

### 5. Execution History & Tracing

#### `trace` / `t`

Prints the recent circular execution buffer (up to 200 instructions).

```text
trace [count]
t     [count]
```

```text
(lx-dbg) > trace 5
--- Last 5 Steps ---
  main             | movi R6, 0x300A (#12298)           | R6  (0x0000 / #0     ) <- 0x300A / #12298
  0x3005           | call heap_init                     | R7  (0x0000 / #0     ) <- 0x3008 / #12296
  heap_init        | movi R1, 0x33A0 (#13216)           | R1  (0x0000 / #0     ) <- 0x33A0 / #13216
  0x3083           | movi R2, 0x0064 (#100)             | R2  (0x0000 / #0     ) <- 0x0064 / #100  
  0x3085           | sw R2, R1, 0                       | No register change
```

---

### 6. Session Control

#### `quit` / `q`

Immediately stops the emulator process and exits to the host terminal.

---

## Understanding the Live Step Trace Format

Whenever you execute `step` (`s`), `lx-dbg` prints a structured, 3-column breakdown of the instruction that just
executed:

```text
(lx-dbg) > s
    main.loop        | addi R1, R1, 1                     | R1  (0x0005 / #5     ) <- 0x0006 / #6    
    └────────────────┘  └─────────────────────────────────┘  └──────────────────────────────────┘
      Column 1                      Column 2                                Column 3
```

1. **Column 1 (Location / Label):**  
   Shows the active symbol label (with dot-scope if local, eg `main.loop`). If no label exists at this address,
   displays the absolute hex address (`0x301A`)
2. **Column 2 (Disassembled Instruction):**  
   The human-readable instruction reconstructed by the Smart Disassembler
3. **Column 3 (Register Delta):**  
   Identifies which register changed, showing `OldValue (Hex / Dec) <- NewValue (Hex / Dec)`. If the instruction was a
   store (`sw`) or branch (`beq`), it outputs `No register change`

---

## Auto-Generated Debug Files

Whenever `--debug` (interactive) or `--debugf` (fast/silent debug) is passed, the toolchain generates workspace debug
files in the `debug/` directory based on your output binary name:

| Artifact         | Format     | Purpose                                                                                    |
|:-----------------|:-----------|:-------------------------------------------------------------------------------------------|
| `<name>.map`     | JSON       | Absolute address symbol lookup table mapping labels to hex addresses                       |
| `<name>.disasm`  | Plain Text | Complete Smart Disassembly listing of the compiled program with labels                     |
| `<name>.hex`     | Plain Text | Full static hex dump of the post-execution RAM state with ASCII translation                |
| `<name>.regs`    | Plain Text | Final snapshot of all register values and the program counter (`pc`)                       |
| `<name>.history` | Plain Text | Chronological trace log of the last 200 instructions executed prior to halting or crashing |

*(These files are also automatically generated if your program encounters a hardware crash or segmentation fault,
providing instant post-mortem analysis)*