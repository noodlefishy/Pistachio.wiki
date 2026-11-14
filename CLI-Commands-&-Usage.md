
The `lx` (Loomy Executable) command-line driver is the all-in-one toolchain for the Pistachio project. It acts as the
assembler, linker, disassembler, and hardware emulator.

## Basic Syntax

```bash
./lx <command> [input_files...] [options]
```

---

## Core Commands

### Run Immediately (`-i`)

Compiles, links, and immediately executes the provided source files in the emulator without making build files.

* **Directory Expansion:** You can pass a directory instead of a file, and `lx` will automatically include all files
  inside it!

```bash
# Run a main file and link the entire standard library directory
./lx -i main.lx "program files/lib"
```

### Build / Link (`-b`)

Compiles and links multiple `.lx` files (or directories) into a single Leaf executable binary (`.ln`) without running
it.

```bash
./lx -b main.lx "program files/lib" -o program.ln
```

### Compile Only (`-c`)

Compiles a single `.lx` source file into raw machine code. It does not resolve external symbols or link libraries.

```bash
./lx -c math.lx -o math.ln
```

### Run Binary (`-r`)

Loads a pre-compiled `.ln` (or `.bin` / `.hex`) executable into the Virtual Machine's memory and runs it.

```bash
./lx -r program.ln
```

### Boot Kernel Mode (`-os`)

A specialised run mode that loads the microkernel into Vector/Supervisor memory (`0x0000`+), loads a userland program
into User Partition Space (`pbr = 0x3000`, logical `pc = 0x0000`), and boots the cpu in Ring 0.

```bash
./lx -os kernel.lx main.lx
```

---

## Inspection & Tooling Commands

### Disassemble (`-d`)

Reads a compiled binary file and uses a **Smart Disassembler** to reconstruct the original high-level
pseudo-instructions (like `call`, `movi`, and `push`).

```bash
./lx -d out.ln
```

### Tokenise (`-t`)

Reads an `.lx` source file and prints the compiler's Abstract Syntax Tree output. Useful for verifying how the lexer and
parser are interpreting your macros.

```bash
./lx -t main.lx
```

### Static Hex Dump (`-x`)

Produces a static memory hex dump of a compiled binary file to the terminal, complete with ascii translations.

```bash
./lx -x out.ln
```

---

## Flags & Options

Options modify the behaviour of the execution or build commands. They can be placed at the end of your command.

| Flag        | Description                                                                                                                                |
|:------------|:-------------------------------------------------------------------------------------------------------------------------------------------|
| `-o <file>` | **Output Path:** Specifies the name of the generated file (e.g., `-o game.ln`).                                                            |
| `--dump`    | **Post-Mortem Dump:** Prints a full memory hex dump to the terminal after the cpu halts or crashes.                                        |
| `--debugf`  | **Fast Debug:** Generates the workspace debug files (`.disasm`, `.hex`, `.map`, `.regs`) silently in the background.                       |
| `--debug`   | **Interactive Debug:** Generates all debug files and **attaches the `[lx-dbg]` interactive prompt** before the first instruction executes. |
| `--profile` | **Profiler:** Samples executed instructions and prints a hotspot workload report with cycle percentages and `kIPS`.                        |

---

## The Interactive Debugger (`--debug`)

When you append `--debug` to a run command (`-i`, `-r`, or `-os`), the vm pauses at the entry point and hands control to
the interactive prompt.

```bash
./lx -i main.lx "program files/lib" --debug
```

Once inside `(lx-dbg) >`, you can use the following commands:

* `s` / `step [N]` : Execute the next instruction (or next N instructions). *(Pressing Enter repeatedly auto-steps!)*
* `c` / `continue` : Resume execution at full speed.
* `u` / `until <target>` : Run silently until `pc` reaches a specific hex address or label.
* `b` / `break <target>` : Set a breakpoint at a hex address or label.
* `regs` : Print the current cpu register state.
* `x` / `mem <target> [count]` : Print a hex dump starting at the target address.
* `xvon <target> [count]` : Print a Smart Disassembly memory dump.
* `t` / `trace` : Print the history of the last executed instructions.

```

---

### 19. `Interactive Debugger (lx-dbg) Reference.md`

```markdown
The **`lx-dbg`** interactive debugger is a live debugging prompt integrated directly into the Pistachio Toolchain. It
hooks into the cpu's fetch-decode-execute loop to provide instruction stepping, hardware register tracing, live memory
disassembly, and symbol-aware breakpoints.

---

## Attaching the Debugger

Append the `--debug` flag to any execution command (`-i` to run from source, `-r` to run pre-compiled `.ln` binaries,
or `-os` to debug kernel + userland):

```bash
# Compile, link, and attach debugger at logical entry point 0x0000 (pbr = 0x3000)
./lx -i main.lx "program files/lib" --debug

# Attach debugger to a pre-compiled Leaf binary
./lx -r out.ln --debug
```

When attached, execution pauses before the first instruction executes, presenting the debugger prompt:

```text
[lx-dbg] Interactive Debugger attached
(lx-dbg) > 
```

---

## Command Reference

Commands are case-insensitive. Arguments can be **decimal numbers**, **hexadecimal memory addresses** (prefixed with
`0x`), or **symbolic label names** resolved from the Linker's symbol map (`out.map`).

### 1. Execution Control

| Command    | Shorthand | Syntax           | Description                                                                |
|:-----------|:---------:|:-----------------|:---------------------------------------------------------------------------|
| `step`     |    `s`    | `step [N]`       | Executes the next instruction (or next `N` instructions)                   |
| `continue` |    `c`    | `continue`       | Resumes execution at full speed until a breakpoint is hit or the cpu halts |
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
Breakpoint set at 0x0321

(lx-dbg) > break 0x0008
Breakpoint set at 0x0008

(lx-dbg) > bk
Active Breakpoints:
  - 0x0321 (alloc)
  - 0x0008 ()

(lx-dbg) > clear alloc
Breakpoint cleared.
```

---

### 3. State & Register Inspection

#### `regs`

Dumps the current state of all 8 general-purpose cpu registers in both signed decimal and 16-bit hexadecimal:

```text
(lx-dbg) > regs
--- Registers ---
  R0 : 0 (0x0000)
  R1 : 42 (0x002A)
  R2 : 0 (0x0000)
  R3 : 100 (0x0064)
  R4 : 0 (0x0000)
  R5 : 0 (0x0000)
  R6 : 12 (0x000C)
  R7 : 3 (0x0003)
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
(lx-dbg) > mem 0x0000 4
--- Memory Dump ---
	0x0000: 7CE0
	0x0001: 3F83
	0x0002: E380
	0x0003: 7DC0
```

#### `xvon` (Von Neumann Live Disassembly)

Reads memory through the **Smart Disassembler**, displaying the raw instruction words, resolved label scopes, and
reconstructing high-level synthetic macros (`movi`, `call`, `push`, `pop`, `sub`, `bne`, etc.).

```text
xvon [target] [count]
```

```text
(lx-dbg) > xvon 0x0000 4
--- Von Numan Memory Dump ---
	0x0000: 7CE0 3F83        //              movi R7, 0x0003 (#3)
	0x0002: E380             //              jalr R0, R7, 0
	0x0003: 7DC0 3F0A        // main:        movi R6, 0x000A (#10)
	0x0005: 7CE0 3F8D E380   //              call heap_init
```

---

### 5. Execution History & Tracing

#### `trace` / `t`

Prints the recent execution buffer.

```text
trace [count]
t     [count]
```

```text
(lx-dbg) > trace 5
--- Last 5 Steps ---
  main             | movi R6, 0x000A (#10)              | R6  (0x0000 / #0     ) <- 0x000A / #10
  0x0005           | call heap_init                     | R7  (0x0000 / #0     ) <- 0x0008 / #8
  heap_init        | movi R1, 0x03A0 (#928)             | R1  (0x0000 / #0     ) <- 0x03A0 / #928
  0x0083           | movi R2, 0x0064 (#100)             | R2  (0x0000 / #0     ) <- 0x0064 / #100
  0x0085           | sw R2, R1, 0                       | No register change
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
   Shows the active symbol label (with dot-scope if local, eg `main.loop`). If no label exists at this address, displays
   the hex address (`0x001A`).
2. **Column 2 (Disassembled Instruction):**  
   The human-readable instruction reconstructed by the Smart Disassembler.
3. **Column 3 (Register Delta):**  
   Identifies which register changed, showing `OldValue (Hex / Dec) <- NewValue (Hex / Dec)`. If the instruction was a
   store (`sw`) or branch (`beq`), it outputs `No register change`.

---

## Auto-Generated Debug Files

Whenever `--debug` or `--debugf` is passed, the toolchain generates workspace debug files in the `debug/` directory
based on your output binary name:

| Artifact         | Format     | Purpose                                                                        |
|:-----------------|:-----------|:-------------------------------------------------------------------------------|
| `<name>.map`     | json       | Logical address symbol lookup table mapping labels to hex addresses            |
| `<name>.disasm`  | Plain Text | Complete Smart Disassembly listing of the compiled program with labels         |
| `<name>.hex`     | Plain Text | Full static hex dump of the post-execution memory state with ascii translation |
| `<name>.regs`    | Plain Text | Final snapshot of all register values and the program counter (`pc`)           |
| `<name>.history` | Plain Text | Chronological trace log of instructions executed prior to halting or crashing  |

*(These files are also automatically generated if your program encounters a hardware crash, providing instant
post-mortem analysis)*
