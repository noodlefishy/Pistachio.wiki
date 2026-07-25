The `lx` (Loomy Executable) CLI is the all-in-one toolchain driver for the Pistachio project. It acts as the assembler,
linker, disassembler, and hardware emulator. 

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

Compiles and links multiple `.lx` files (or directories) into a single LEAF executable binary without running it.

```bash
./lx -b main.lx "program files/lib" -o program.bin
```

### Compile Only (`-c`)

Compiles a single `.lx` source file into raw machine code. It does not resolve external symbols or link libraries.

```bash
./lx -c math.lx -o math.bin
```

### Run Binary (`-r`)

Loads a pre-compiled `.bin` or `.hex` executable into the Virtual Machine's memory and runs it.

```bash
./lx -r program.bin
```

### 5. Boot OS Mode (`-os`)

A specialised run mode that loads an OS Kernel into the protected vector/kernel memory range (`0x0000`), loads a
userland program into the user memory range (`0x3000`), and boots the CPU.

```bash
./lx -os kernel.lx main.lx
```

---

## Inspection & Tooling Commands

### Disassemble (`-d`)

Reads a compiled binary file and uses a **Smart Disassembler** to reconstruct the original high-level
pseudo-instructions (like `call`, `movi`, and `push`).

```bash
./lx -d out.bin
```

### Tokenise (`-t`)

Reads an `.lx` source file and prints the compiler's Abstract Syntax Tree (AST) output. Useful for verifying how the
lexer and parser are interpreting your macros.

```bash
./lx -t main.lx
```

### Static Hex Dump (`-x`)

Produces a static memory hex dump of a compiled binary file to the terminal, complete with ASCII translations.

```bash
lx -x out.bin
```

---

## Flags & Options

Options modify the behaviour of the execution or build commands. They can be placed at the end of your command.

| Flag        | Description                                                                                                                              |
|:------------|:-----------------------------------------------------------------------------------------------------------------------------------------|
| `-o <file>` | **Output Path:** Specifies the name of the generated file (e.g., `-o game.bin`).                                                         |
| `--dump`    | **Post-Mortem Dump:** Prints a full memory hex dump to the terminal after the CPU halts or crashes.                                      |
| `--debugf`  | **Fast Debug:** Generates the workspace debug files (`.disasm`, `.hex`, `.map`, `.regs`) silently in the background.                     |
| `--debug`   | **Interactive Debug:** Generates all debug files and **attaches the `[lx-dbg]` interactive REPL** before the first instruction executes. |

---

## The Interactive Debugger (`--debug`)

When you append `--debug` to a run command (`-i` or `-r`), the VM pauses at the entry point and hands control to the
GDB-style REPL.

```bash
./lx -i main.lx "program files/lib" --debug
```

Once inside `(lx-dbg) >`, you can use the following commands:

* `s` / `step [N]` : Execute the next instruction (or next N instructions). *(Pressing Enter repeatedly auto-steps!)*
* `r` / `run` : Resume execution at full speed.
* `u` / `until <target>` : Run silently until the PC reaches a specific hex address or label.
* `b` / `break <target>` : Set a breakpoint at a hex address or label.
* `regs` : Print the current CPU register state.
* `x` / `mem <target> [count]` : Print a hex dump starting at the target address.
* `xvon <target> [count]` : Print a Smart Disassembly memory dump.
* `t` / `trace` : Print the history of the last executed instructions.