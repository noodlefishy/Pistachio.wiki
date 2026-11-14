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

* **Directory Expansion:** You can pass a directory instead of a file, and `lx` will automatically include all `.lx`
  files inside it!

```bash
# Run a main file and link libraries using -l
./lx -i main.lx -l "program files/lib" -l "program files/assets"
```

### Build / Link (`-b`)

Compiles and links multiple `.lx` files (or directories) into a single Leaf executable binary without running it.

```bash
./lx -b main.lx -l "program files/lib" -o program.ln
```

### Compile Only (`-c`)

Compiles a single `.lx` source file into raw machine code. It does not resolve external symbols or link libraries.

```bash
./lx -c math.lx -o math.ln
```

### Run Binary (`-r`)

Loads a pre-compiled `.ln` (or `.bin` / `.hex`) executable into the virtual machine's memory and runs it.

```bash
./lx -r program.ln
```

### Boot Kernel Mode (`-os`)

A specialised run mode that links kernel code pinned at physical `0x0000` (Vector Space), loads userland into User
Partition Space (`pbr = 0x3000`, logical `pc = 0x0000`), and boots the cpu in Ring 0. Supports single-file and
multi-file kernels in three ways:

```bash
# 1. Using -k (repeatable for files or directories)
./lx -os -k "kernel/boot.lx" -k "kernel/sched.lx" main.lx -l "program files/lib"

# 2. Using the '--' delimiter between kernel files and user files
./lx -os kernel/boot.lx kernel/traps.lx kernel/sched.lx -- main.lx -l "program files/lib"

# 3. Passing a kernel directory directly as the first argument
./lx -os "program files/kernel/" main.lx -l "program files/lib"
```

> **Vector Table Priority:** When expanding a kernel directory, `lx` automatically places files named `boot.lx`,
> `kernel.lx`, `v_boot.lx`, `vectors.lx`, `vtable.lx`, `v_table.lx`, or `main.lx` first at `0x0000`. When listing files
> manually, they are linked in the exact order provided.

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

Options modify the behaviour of the execution or build commands.

| Flag        | Description                                                                                                                                |
|:------------|:-------------------------------------------------------------------------------------------------------------------------------------------|
| `-k <path>` | **Kernel Source:** Adds a kernel `.lx` file or directory for `-os` (repeatable).                                                           |
| `-l <path>` | **Library Path:** Links a library `.lx` file or directory into `-i`, `-b`, and `-os` (both kernel and userland; repeatable).               |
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
./lx -i main.lx -l "program files/lib" --debug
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