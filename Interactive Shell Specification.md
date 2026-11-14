This documents the primary userland command interpreter (`psh.ln`), detailing its interactive read-eval-print loop,
tokenisation grammar, built-in commands, stream redirection, and external binary loading flow over microkernel ipc.

## Interactive Architecture & Process Model

The Pistachio Shell (`psh`) is an unprivileged userland thread (`pid 2`) providing the primary operator prompt. It
relies exclusively on microkernel system calls for thread management and synchronous ipc for filesystem transactions.

```mermaid
flowchart TD
    Prompt["Display Prompt (pish>)"] --> Read["Read Line (stdin)"]
    Read --> Tokenise["Tokenise Single-Space Input"]
    Tokenise --> Check{"Built-in Command?"}
    Check -- Yes --> Builtin["Execute Internal Routine"]
    Builtin --> Prompt
    Check -- No --> Open["fsOpen Binary"]
    Open --> Verify["Verify Leaf v2 Header"]
    Verify --> Spawn["sysSpawn Child Thread"]
    Spawn --> Bg{"Background (&)?"}
    Bg -- Yes --> Prompt
    Bg -- No --> Wait["sysWaitPid Sync"]
    Wait --> Prompt
```

---

## Stream Redirection & Parser Grammar

Commands are entered as single-space-separated tokens with optional redirection or background modifiers at the tail:
`command arg1 arg2 < inputFile > outputFile &`.

### Grammar Invariants

- **Zero-Punctuation Tokenisation:** Operands are separated strictly by single spaces. No commas or brackets are
  permitted.

| Operator | Target       | Semantics                                                                                                |
|:--------:|--------------|----------------------------------------------------------------------------------------------------------|
|   `<`    | `inputFile`  | Opens target via `fsOpen` with `oReadOnly` and binds the returned `fd` to `stdin` (`fd 0`).              |
|   `>`    | `outputFile` | Opens target via `fsOpen` with `oCreate \| oWriteOnly` and binds the returned `fd` to `stdout` (`fd 1`). |
|   `&`    | —            | Bypasses calling `sysWaitPid`, prints the child `pid`, and returns immediately to the prompt.            |

---

## Built-in Command Reference Catalogue

Commands mutating the shell's internal state or querying kernel diagnostics execute directly within `psh`:

| Command | Arg 1      | Semantics & Verification                                                           |
|---------|------------|------------------------------------------------------------------------------------|
| `help`  |            | Prints supported shell built-ins and available disk binaries                       |
| `cd`    | `<path>`   | Mutates the shell's active working directory inode (`cwdInode`)                    |
| `pwd`   |            | Resolves and prints the path representation of `cwdInode`                          |
| `ls`    | `[path]`   | Requests directory entries from `fsSrv` and prints tabular names and sizes         |
| `cat`   | `<path>`   | Streams file words to `stdout` via `fsRead`                                        |
| `echo`  | `[text]`   | Transmits parameter tokens directly to `stdout`                                    |
| `ps`    |            | Queries the microkernel to list active threads, `pid` values, and partition limits |
| `kill`  | `<pid>`    | Issues `sysKill` (`0x0B`) to forcibly terminate a target thread                    |
| `mem`   |            | Displays physical partition allocations and free memory metrics                    |
| `clear` |            | Emits an escape sequence resetting the terminal display                            |
| `exit`  | `[status]` | Terminates the active shell thread via `sysExit` (`0x02`)                          |

---

## External Execution & Binary Loading Sequence

When a command token does not match an internal built-in, `psh` executes the following sequence:

1. **Path Resolution:**  
   Inspects `/bin/<command>.ln`. If not found, checks `<command>.ln` relative to `cwdInode`.
2. **Leaf v2 Validation:**  
   Reads the first 7 words of the file via `fsRead`. Asserts:
   $$\text{leafMagic} == \texttt{0x1E00}, \quad \text{leafVersion} == \texttt{0x0002}$$
3. **Memory Sizing:**  
   Computes the required partition limit (`pLimit`):
   $$\text{partitionSize} = \text{leafImageSz} + \text{leafBssSz} + \text{leafStkSz} + 128$$
4. **Thread Instantiation:**  
   Invokes `sysSpawn` (`0x03`) with `r2 = leafEntry`, `r3 = initialSp`, and `r4 = partitionSize`, receiving `childPid`.
5. **Payload Transfer:**  
   Streams the loaded image words from disk into the child partition using `sysVmCopy` (`0x0C`) and zero-fills
   `leafBssSz`
   words above the image.
6. **Stack Setup:**  
   Populates `argc` and `argv` on the child's ascending stack frame starting above `pTopHeap + 128`.
7. **Synchronisation:**  
   Unless suffixed with `&`, the shell invokes `sysWaitPid` (`0x09`) on `childPid` and enters `stBlocked` until the
   child transitions to `stZombie`.