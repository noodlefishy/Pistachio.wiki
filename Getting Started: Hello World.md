# Getting Started!!!!! How to install & run

I hope you find the **Pistachio VM** and **Ink Assembly** "ecosystem" fun to use!
This guide will walk you through doing: the downloading, the compiling, and the running of programs on our custom 16-bit
virtual machine ✨

---

## Prerequisites ✨

Before starting, ensure you have the following installed on your machine:

- **Git** (to clone the project 🙄🖐)
- **Java Development Kit (JDK) 17 or higher** (for the Gradle install)

---

## Step 1: Clone the Repository

Clone the project from GitHub and change into the root directory:

```bash
git clone --depth 1 https://github.com/noodlefishy/Pistachio
cd Pistachio
```

<details>
  <summary>--depth 1 if you're wondering</summary>
  <sub>I am so confused why most getting started's don't use the --depth flag? the flag tells git to only clone the last commit, not to clone every commit, like bro if im cloning a project of course i don't want the whole history 🫩. Anyway, very unprofessional. My old project "Micro-vm" was way more formal. </sub>
</details>

---

## Step 2: Build and Install with Gradle

We must utilise Gradle's `installDist` task to package the compiler and vm (terminal/build.gradle.kts). Keep in mind
they are a single binary.

The build system utilise configured with a custom `createSymlink` task (terminal/build.gradle.kts).
When you run the installation command, Gradle will automatically build the binaries and place a convenient executable
link (`lx` or `lx.bat`) **in the project root**!

Run the following command in your terminal:

### On MacOS or Linux or any Unix system:

```bash
./gradlew installDist
```

### On Windows PowerShell? (I don't have windows I have no idea)

```shell
gradlew.bat installDist
```

*Once completed, look in your root directory; you'll see a `lx` executable or `lx.bat` file! (
terminal/build.gradle.kts).*
*Note: if you dislike using a symlink you can find the executable at ./terminal/build/install/lx/bin/lx *
---

## Step 3: Running Your First Commands!!!

Now that your local `lx` command-line tool is ready, you can interact with the **Pistachio VM** and **Ink Assembly**
compiler [terminal/src/main/kotlin/Main.kt].

Verify the installation by bringing up the help menu!!

```bash
./lx -h
```

### 1. Tokenise and Parse a File

To view how the assembler parses your source file into raw instructions.

```bash
./lx -t program_files/main.lx
```

### 2. Compile a Single File

Compile a **single** Ink Assembly file directly into machine code.

```bash
./lx -c program_files/main.lx -o main.bin
```

### 3. Compile and Link Multiple Files (The LEAF Format)

Compile and link several object files into a single executable binary mapped to the base userland address (`0x3000`):

```bash
./lx -b program_files/main.lx program_files/lib/maths.lx -o out.bin
```

### 4. Run an Executable on the Pistachio VM

Load your compiled `.bin` binary into Pistachio's physical memory and run it.

```bash
./lx -r out.bin
```

### 5. Bootstrapping the OS Kernel & Userland

To run your OS Kernel alongside your userland application.

```bash
./lx -os kernel.lx program_files/main.lx
```

---

## Customizing VM Speeds

A quality of life feature is that you can adjust CPU clock cycles and debug print options by editing the JSON
configuration file located at `configurations/Emulator config.json`

- To run the CPU as fast as possible, leave the time values at `0`.
- To slow down the CPU to visualise step-by-step register writes, change the millisecond values to reflect hardware
  delays (check `configurations/Emulator config normal.json`).