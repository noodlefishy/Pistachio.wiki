The **Ink Assembler Parser** (`Parser.kt`) transforms human-readable assembly text (`.lx`) into intermediate machine
instructions and relocatable object representations.

To maintain clean separation of concerns and eliminate procedural code complexity, the parser employs a 4-stage
pipeline: **Lexical Analysis**, **AST Construction**, **Pass 1 (Address & Scope Resolution)**, and **Pass 2 (Code &
Relocation Generation)**.

---

## Pipeline Overview

```text
 Source Text (.lx)
        |
        ▼
   [ Lexer ]                --> Generates flat Token stream
        |
        ▼
 [ TokenReader ]            --> Groups Tokens into line statements
        |
        ▼
[ StatementRegistry ]       --> Constructs Abstract Syntax Tree (AST)
        |
        ▼
 [ Parser Pass 1 ]          --> Assigns PCs & scopes local dot-labels (.loop)
        |
        ▼
 [ Parser Pass 2 ]          --> Emits hardware Instructions & Relocations
```

---

## Phase 1: Lexical Analysis (`Lexer.kt`)

The Lexer scans the raw source file sequentially and emits strongly typed `Token` objects. It delegates character
matching to independent `TokenRule` classes loaded via `SyntaxRegistry.kt`.

### Core Rules & Token Types

| Token Class            | Match Pattern / Example                            | Description                                               |
|:-----------------------|:---------------------------------------------------|:----------------------------------------------------------|
| `EOLToken`             | `\n` or `\r\n`                                     | End-of-line marker used to split statements.              |
| `SkipToken`            | `\s+`, `//...`, `/*...*/`, `[`, `]`, `,`, `+`, `#` | Ignored comments, whitespace, and formatting punctuation. |
| `LabelDefToken`        | `main:`, `.loop:`                                  | Label definition ending in a colon.                       |
| `RegisterToken`        | `r0` through `r7`                                  | Register identifiers mapped to `RegisterType`.            |
| `ImmediateToken`       | `10`, `0x1A`, `-5`, `$SBIT`                        | Evaluated 16-bit numerical constants and magic values.    |
| `OpcodeToken`          | `add`, `movi`, `.fill`                             | Recognized instruction mnemonics and directives.          |
| `StringLiteralToken`   | `"Hello World\n"`                                  | Text strings enclosed in double quotes.                   |
| `ArrayLiteralToken`    | `{ 10 20 0x30 my_label }`                          | Inline array literal lists.                               |
| `SymbolReferenceToken` | `my_var`, `prints`                                 | Fallback rule for variable and label arguments.           |

---

## Phase 2: AST Construction (`Statement`)

Statements are represented as subclasses of the abstract `Statement` class. Rather than hardcoding instructions in a
central loop, each `Statement` class encapsulates its own size calculations and instruction generation rules.

```kotlin
abstract class Statement(val line: Int, val col: Int) {
    var scope: String = ""
    abstract val size: Int
    abstract fun generate(context: ParserContext, address: Short): List<Instruction>
}
```

### The Statement Registry (`StatementRegistry.kt`)

The parser uses a `TokenReader` stream to pass tokens to factory lambdas mapped in `StatementRegistry.kt`:

* **Hardware Statements (`RRRStatement`, `RRIStatement`, `RIStatement`):** Direct 1-to-1 mappings to hardware
  instructions (`add`, `nand`, `addi`, `lw`, `sw`, `beq`, `jalr`, `lui`).
* **Macro Statements (`MacroMovi`, `MacroCall`, `MacroPush`, `MacroPop`, `MacroBlt`, `MacroBgt`, `MacroSub`):**
  High-level pseudo-instructions that expand into multi-instruction sequences.
* **Directives (`DirectiveSpace`, `DirectiveFillString`, `DirectiveFillArray`):** Memory reservation and data
  initialisation directives.

---

## Phase 3: Pass 1 (Symbol Table & Scope Resolution)

Pass 1 iterates over the AST statements to compute absolute Program Counter (PC) offsets for labels and resolve local
scoping:

### Local Dot-Label Resolution

If a label starts with a dot (`.loop`), the parser prepends the active global label scope to prevent symbol collisions
across subroutines:

* Global scope: `prints`
* Local label: `.loop`
* Symbol Table Entry: `prints.loop`

### Scope Capture

Every `Statement` captures the active `ctx.currentGlobalScope` during parsing. This static scope binding ensures symbol
resolution in Pass 2 does not rely on global state.

---

## Phase 4: Pass 2 (Code & Relocation Generation)

Pass 2 calls `.generate(ctx, currentGenAddress)` on every AST statement in sequence.

### Relocation Registration

If an instruction references an external symbol or absolute label (like `call my_function` or `movi r1, string`), the
statement calls `resolve()`, which records a `RelocationTable` entry in `ParserContext`:

* `ABS_16`: Raw 16-bit word replacement (used by `.fill label`).
* `ABS_LUI`: Upper 10-bit address component (used by `movi` and `call`).
* `ABS_LLI`: Lower 6-bit address component (used by `movi` and `call`).
* `REL_7`: PC-relative 7-bit signed offset (used by `beq` and `bne`).

---

## Error Handling (`CompilationException`)

If a syntax error occurs during lexing or AST generation, the parser captures the exact token coordinates (`line`,
`column`) and raw file text, throwing a structured `CompilationException`:

```text
[COMPILER ERROR] in file 'maths.lx' on line 12:
    12 | addi r1, r2, @5
  Error: Unexpected character '@'!!
```