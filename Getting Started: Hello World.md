I hope you find the **Pistachio vm** and **Ink Assembly** "ecosystem" fun to use!
This guide will walk you through doing: the downloading, the compiling, and the running of programs on our custom 16-bit
virtual machine ✨

---

## Prerequisites ✨

Before starting, ensure you have the following installed on your machine:

- **Git** (to clone the project 🙄🖐)
- **Java Development Kit (`jdk`) 17 or higher** (for the Gradle install)

---

## Step 1: Clone the Repository

Clone the project from GitHub and change into the root directory:

```bash
git clone --depth 1 https://github.com/noodlefishy/Pistachio
cd Pistachio
```

---

## Step 2: Build and Install with Gradle

We must utilise Gradle's `installDist` task to package the compiler and vm (`terminal/build.gradle.kts`). Keep in mind
they are a single binary.

The build system is configured with a custom `createSymlink` task (`terminal/build.gradle.kts`). When you run the
installation command, Gradle will automatically build the binaries and place a convenient executable link (`lx` or
`lx.bat`) **in the project root**!

Run the following command in your terminal:

### On MacOS or Linux or any Unix system:

```bash
./gradlew installDist
```

### On Windows PowerShell? (I don't have windows I have no idea)

```shell
gradlew.bat installDist
```

_Once completed, look in your root directory; you'll see a `lx` executable or `lx.bat` file!_  
_Note: if you dislike using a symlink you can find the executable at `./terminal/build/install/lx/bin/lx`_

---

## Step 3: Running Your First Commands!!!

Now that your local `lx` command-line tool is ready, you can interact with the **Pistachio vm** and **Ink Assembly**
compiler.

Verify the installation by bringing up the help menu!!

```bash
./lx -h
```

### 1. Tokenise and Parse a File

To view how the assembler parses your source file into raw instructions:

```bash
./lx -t "program files/main.lx"
```

### 2. Compile a Single File

Compile a **single** Ink Assembly file directly into raw machine code:

```bash
./lx -c "program files/main.lx" -o main.ln
```

### 3. Compile and Link Multiple Files (The Leaf Format)

Compile and link several object files into a single `.ln` executable linked to logical `0x0000` (run inside a physical
`0x3000` user partition via `pbr`):

```bash
./lx -b "program files/main.lx" "program files/lib/maths.lx" -o out.ln
```

### 4. Run an Executable on the Pistachio vm

Load your compiled `.ln` binary into Pistachio's memory and run it:

```bash
./lx -r out.ln
```

### 5. Bootstrapping the Kernel & Userland

To run your microkernel alongside your userland application:

```bash
./lx -os "program files/kernel.lx" "program files/main.lx"
```

---

## Customizing vm Speeds

A quality of life feature is that you can adjust cpu clock cycles and debug print options by editing the configuration
file located at `configurations/Emulator config.json`:

- To run the cpu as fast as possible, leave the time values at `0`.
- To slow down the cpu to visualise step-by-step register writes, change the millisecond values to reflect hardware
  delays (check `configurations/Emulator config normal.json`).

```

---

### 18. `CLI-Commands-&-Usage.md`

```markdown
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
./lx -os -k "program files/kernel/" main.lx -l "program files/lib"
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