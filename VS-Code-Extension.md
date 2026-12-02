The **Ink Assembly** VS Code extension (`.vscode/extensions/ink-assembly/`) provides support for `.lx` source
files—including: _syntax highlighting_, _workspace-wide label/struct completions_, _InkDoc & MMIO hovers_, _symbol navigation_, _iterative branch-relaxation awareness_, _and static ABI diagnostics_.

---

## Installation & Setup

The extension lives directly inside the repository at `.vscode/extensions/ink-assembly/` with **zero external npm
dependencies**.

```bash
# macOS / Linux
ln -s "$(pwd)/.vscode/extensions/ink-assembly" ~/.vscode/extensions/ink-assembly
```

Then reload VS Code (`Cmd+Shift+P` / `Ctrl+Shift+P` → **Developer: Reload Window**). Every `.lx` file you open will
activate Ink Assembly autmatically.O

---

## Features Overview

### 1. Context-Aware Autocomplete

Completions adapt to where your cursor is on the line and scan **all `.lx` files** in your workspace:

* **Mnemonic Position (Start of Instruction):** Suggests all **8 core instructions**, all **23 pseudo-instructions &
  macros**, and all **4 directives** with interactive tabstop snippets (`movi r1 value`, `lw r1 [r2 + #0]`, etc.).
* **Operand Position:**
  * After `call`, `movi`, `b`, `j`, `beq`, `bne`, `blt`, `bgt`, `.fill`, or inside `(...)`, **local `.dot` labels** in
    the current function are ranked first, followed by **global labels** in the current file, then labels across all
    workspace `.lx` files (displaying their InkDoc signatures!).
  * Suggests registers `r0`–`r7` along with ABI aliases (`sp` → `r6`, `lr` → `r7`, `zr` → `r0`, `a1`–`a3`, `t1`–`t2`).
* **Constant Trigger (`$`):** Typing `$` suggests all workspace `.equ` constants, `.struct` field offsets and sizes
  (`$Pcb.pPid`, `$Pcb.size`), and all **18 built-in Magic Constants** (`$SBIT`, `$AONS`, `$HPLI`, etc.).
* **Dot Trigger (`.`):**
  * At the **start of a line**: suggests `.equ`, `.struct`, `.fill`, and `.space` templates plus local labels.
  * After an **instruction** (`movi .`, `beq r1 r2 .`, `b .`): shows **only** local `.dot` labels scoped to the
    enclosing global function.

---

### 2. Hover Information

Hover over any token in an `.lx` file to inspect live architecture and symbol metadata:

* **Core Instructions & Macros:** Shows syntax, word size, hardware expansion, and operand hazards (such as `blt`/`bgt`
  using `r6` as stack scratch). If a branch instruction (`beq`, `b`, `j`, `bne`) has **auto-relaxed**, the hover shows
  its expanded word count on that line (`5 words` for `beq`, `4 words` for `bne`, `3 words` for `b`/`j`).
* **Registers (`r0`–`r7` & aliases):** Displays ABI alias, calling convention role, and Caller-Saved vs. Callee-Saved
  preservation rules.
* **Global & Scoped Labels:**
  * Extracts **InkDoc comment blocks** immediately above the label.
  * Shows data previews for `.fill` / `.space` labels.
  * Calculates the **relative branch offset** in words (accounting for iterative branch relaxation!) and warns if a
    target lies outside the 7-bit `[-64..63]` range.
* **`.equ`, `.struct`, & Magic Constants:** Displays defined values, hex conversions, word offsets, field sizes, and
  total struct sizes.
* **Numbers & Hex Literals:** Converts values between hex, 16-bit decimal (signed & unsigned), 16-bit grouped binary,
  printable ASCII, and identifies **Pistachio Hardware Addresses** (Vector Table `0x0000`–`0x000F`, MMIO peripherals
  `0xFF00`–`0xFFE3`, `0x3000` user space, `0x1E00` LEAF magic, `0xF11E` filesystem magic).

---

### 3. Navigation, Refactoring & Outline

| Shortcut | Action | Behaviour |
| --- | --- | --- |
| `F12` / `Cmd+Click` | **Go to Definition** | Jumps to global labels across `.lx` files, `.scoped` labels in the active function, `.equ` definitions, and `.struct` fields. |
| `Shift+F12` | **Find All References** | Finds every usage across the workspace (keeping `.scoped` labels isolated to their parent global label). |
| `F2` | **Rename Symbol** | Safely renames global labels, `.scoped` labels, `.equ` constants, and `.struct` fields. |
| `Cmd+Shift+O` / `Ctrl+Shift+O` | **Document Outline** | Displays a nested tree of `.equ` constants, `.struct` definitions + fields, and subroutines/data + `.scoped` labels. |

---

### 4. Built-In Templates (Snippets)

| Prefix | Inserts |
| --- | --- |
| `subroutine` | Full InkDoc subroutine header with ABI-compliant `pushm { r7 r4 r5 }` / `popm { r7 r4 r5 }` and `ret` |
| `inkdoc` | Full InkDoc subroutine docblock (`Inputs`, `Outputs`, `Registers`) |
| `module` | Standard library module header (`MODULE`, `Description`) |
| `main` | Bare-metal entrypoint (`movi r6 stack`, `call heap_init`, `halt`, `stack: .space 100`) |
| `trampoline` | Long-jump `jalr` trampoline (`movi r7 .target; jalr r0 r7 #0`) |

---

### 5. Static Diagnostics & Suppression

The extension includes a live static analyzer mirroring `StaticAnalyzer.kt` and the [[Ink Assembly Style Guide]], with
one-click Quick Fixes (`Cmd+.` / `Ctrl+.`) and comment suppressions (`// ink-ignore`).

See **[[Ink Extension Diagnostics]]** for the full rule catalogue and comment directive syntax.

---

## Configuration Settings

You can toggle checks in your VS Code `settings.json`:

```json
{
  "ink.diagnostics.enable": true,
  "ink.diagnostics.styleHints": true
}
```

| Setting | Default | Description |
| --- | --- | --- |
| `ink.diagnostics.enable` | `true` | Enables or disables all Ink Assembly static diagnostics. |
| `ink.diagnostics.styleHints` | `true` | Flags style guide hints (commas, `# 1` spacing, implicit `lw`/`sw` without `[...]`). |