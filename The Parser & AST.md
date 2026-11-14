The **Ink Assembler Parser** (`Parser.kt`) transforms human-readable assembly text (`.lx`) into intermediate machine
instructions, relocatable object representations, and compile-time safety diagnostics.

To maintain clean separation of concerns, the parser employs a 6-stage pipeline: **Lexical Analysis**, **Pass 0 (
Constant & Struct Extraction)**, **AST Construction**, **Pass 1 (Branch Relaxation & Scope Resolution)**, **Pass 2 (
Code & Relocation Generation)**, and **Static Safety Analysis**.

---

## Pipeline Overview

```mermaid
flowchart TD
    Source["Source Text (.lx)"] --> Lexer["Lexer (Token Stream)"]
    Lexer --> Pass0["Pass 0: ConstantScanner (.equ & .struct)"]
    Pass0 --> AST["StatementRegistry (AST Construction)"]
    AST --> Pass1["Pass 1: Iterative Branch Relaxation & Labels"]
    Pass1 --> Pass2["Pass 2: Hardware Instructions & Relocations"]
    Pass2 --> Lint["StaticAnalyzer (Safety Warnings)"]
```

---

## Phase 1: Lexical Analysis (`Lexer.kt`)

The Lexer scans raw source sequentially and emits strongly typed `Token` objects via `SyntaxRegistry.kt`.

### Core Rules & Token Types

| Token Class            | Match Pattern / Example                            | Description                                                      |
|:-----------------------|:---------------------------------------------------|:-----------------------------------------------------------------|
| `SkipToken`            | `\s+`, `//...`, `/*...*/`, `[`, `]`, `,`, `+`, `#` | Ignored comments, whitespace, and formatting punctuation.        |
| `EndOfLineToken`       | `\n` or `\r\n`                                     | End-of-line marker used to split logical statements.             |
| `StringLiteralToken`   | `"Hello World\n"`                                  | Text strings enclosed in double quotes.                          |
| `ImmediateToken`       | `10`, `0x1A`, `-5`, `'a'`, `'\n'`, `$SBIT`         | Evaluated 16-bit literals, char literals, and resolved `$` vals. |
| `BraceToken`           | `{` or `}`                                         | Block delimiters for `.struct`, `.fill { ... }`, `pushm`/`popm`. |
| `ExpressionToken`      | `($Pcb.size * 8)`, `(my_table + 4)`                | Parenthesised compile-time arithmetic expression.                |
| `LabelDefToken`        | `main:`, `.loop:`, `pState:`                       | Label or struct field definition ending in a colon.              |
| `RegisterToken`        | `r0` through `r7`                                  | Register identifiers mapped to `RegisterType`.                   |
| `ConstantRefToken`     | `$SYS_YIELD`, `$Pcb.pPid`                          | Deferred `$` constant resolved during Pass 0 / Pass 1.           |
| `MnemonicToken`        | `add`, `movi`, `pushm`, `.equ`, `.struct`, `.fill` | Recognised instruction mnemonics, macros, and directives.        |
| `SymbolReferenceToken` | `my_var`, `prints`                                 | Fallback rule for variable, struct, and label references.        |

---

## Phase 2: Pass 0 — `.equ`, `.struct`, and Expressions (`ConstantScanner.kt`)

Before AST statement sizing runs, `ConstantScanner` extracts all `.equ NAME value` declarations and
`.struct Name { ... }`
blocks across both single files and multi-file link batches (`ConstantScanner.preScanFiles`).

* Iterative dependency resolution allows constants to reference other constants defined later in the file or in another
  linked file (such as `lib/constants.lx`).
* `.struct` blocks export sequential word offsets (`$Name.field`) and total size (`$Name.size`) without emitting
  instructions.
* `ExpressionEvaluator.kt` parses `( ... )` expressions using recursive descent (`+`, `-`, `*`, `/`, unary `-`), folding
  pure constant math immediately and lowering `(label +/- const)` into a relocatable `RelocationTable` entry with an
  `addend`.

---

## Phase 3: AST Construction (`Statement`)

Statements subclass `Statement`, encapsulating their own sizing and machine-code emission:

* **Hardware Statements (`RRRStatement`, `RRIStatement`, `RIStatement`):** 1-to-1 mappings to the 8 opcodes.
* **Macro Statements (`MacroMovi`, `MacroCall`, `MacroPush`, `MacroPop`, `MacroPushm`, `MacroPopm`, `MacroBlt`,
  `MacroBgt`, `MacroSub`, etc.):**
  Expand into multi-word instruction sequences.
* **Branch Relaxation (`SmartBranchStatement`):** Dynamically switches between 1/2-word relative jumps and 3/4/5-word
  `jalr` trampolines if a target lies outside `[-64..63]`.
* **Directives (`DirectiveSpace`, `DirectiveFillString`, `DirectiveFillArray`, `DirectiveFillImmediate`):** Data and
  memory reservation directives.

---

## Phase 4: Pass 1 & Pass 2 (Scope, Relaxation & Relocations)

* **Local Dot-Label Scoping:** Labels starting with `.` prepend the active global label (`prints` + `.loop` $\to$
  `prints.loop`).
* **Relocation Registration:** Unresolved or relocatable expressions register a
  `RelocationTable(offset, name, type, addend)`
  entry (`ABS_16`, `ABS_LUI`, `ABS_LLI`, `REL_7`).

---

## Phase 5: Static Safety Warnings (`StaticAnalyzer.kt`)

After Pass 2 completes, `StaticAnalyzer` inspects the AST for common assembly hazards and emits non-fatal yellow
warnings:

| Warning Category        | What It Catches                                                                           |
|:------------------------|:------------------------------------------------------------------------------------------|
| `Zero-Register Write`   | Instructions writing results to `r0` (ignoring `nop`, `ret`, `halt`, `b`, and `pop r0`).  |
| `Immediate Truncation`  | Constants outside `[-64..63]` on `addi`/`subi`/`lw`/`sw` or outside `[0..1023]` on `lui`. |
| `Invalid Syscall`       | `syscall` immediate `<= 0` or `> 63` (since `syscall #0` jumps to `0x0000` without trap). |
| `Stack Compare Hazard`  | Passing `r6` (`sp`) to `blt`/`bgt`, which pushes 2 temps onto `r6` before subtracting.    |
| `Direct SP Mutation`    | Mutating `r6` (`sp`) via non-stack arithmetic (`add`, `lw`, `clr`, etc.).                 |
| `Redundant Instruction` | `mov rX rX`, `addi rX rX #0`, or `subi rX rX #0`.                                         |
| `Branching to Data`     | Branching or calling a label defined on a `.fill` or `.space` directive.                  |
| `Unreachable Code`      | Non-data instructions immediately following `ret`, `halt`, or `b` without a label.        |
| `Unused Label`          | Local `.dot` labels defined inside a file that are never referenced.                      |
| `Lost Link Register`    | Subroutine ending in `ret` that invokes `call` without pushing `r7`.                      |
| `Callee-Saved Clobber`  | Subroutine ending in `ret` that mutates `r4` or `r5` without pushing it first.            |
| `Stack Imbalance`       | Mismatched static `push`/`pushm` and `pop`/`popm` counts inside a subroutine.             |
| `LIFO Stack Order`      | Popping two registers in the exact same order they were pushed instead of reverse order.  |
