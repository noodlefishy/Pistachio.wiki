[← Back to VS Code Extension](https://github.com/noodlefishy/Pistachio/wiki/VS-Code-Extension)

# Ink Extension Diagnostics & Suppressions

The VS Code extension runs a live static safety and style analyzer on `.lx` files, catching common 16-bit RISC pitfalls,
ABI violations, and Style Guide mismatches as you type.

---

## Comment Suppression Directives

When a diagnostic is intentional—for example, relying on `SmartBranchStatement` auto-relaxation on `beq` or writing a
custom stack routine—you can suppress warnings directly with comments.

| Directive | Scope | Example |
| --- | --- | --- |
| `// ink-ignore` | Current line (all rules) | `beq r1 r2 .far // ink-ignore auto relax` |
| `// ink-ignore <code>` | Current line (specific rule) | `beq r1 r2 .far // ink-ignore beqOutOfRange` |
| `// ink-ignore-next-line` | Next line (all or specific rule) | `// ink-ignore-next-line lostLinkRegister` |
| `// ink-disable` | Disables until `// ink-enable` (or EOF) | `// ink-disable beqOutOfRange` |
| `// ink-enable` | Re-enables rule(s) disabled above | `// ink-enable beqOutOfRange` |

> **Tip:** Press `Cmd+.` (macOS) or `Ctrl+.` (Windows/Linux) on any squiggly to insert `// ink-ignore <code>` on that
> line or `// ink-disable <code>` at the top of the file automatically.

---

## Diagnostic Catalogue

### Hardware & Assembler Errors

| Code | Severity | Description |
| --- | --- | --- |
| `duplicateLabel` | Error | Same global label defined more than once in a file. |
| `directiveHash` | Error | `#` prefix used on `.space`, `.fill`, or `.equ` arguments (Rule 3.2). *(Has Quick Fix)* |
| `imm7Range` | Error | Immediate outside `[-64..63]` on `addi`/`lw`/`sw`/`jalr` (or negated `subi`). |
| `imm10Range` | Error | Immediate outside `[0..1023]` on `lui`. |
| `invalidSyscall` | Error | `syscall` trap immediate outside `1..63`. |
| `unresolvedLocalLabel` | Error | Branch/jump references a `.dot` label not defined under the active global label. |
| `beqOutOfRange` | Error | `beq` target lies outside `[-64..63]` words; assembler will auto-relax it to 5 words. |

### ABI & Safety Warnings

| Code | Severity | Description |
| --- | --- | --- |
| `haltSyscall` | Warning | `syscall #1` triggers Trap 1 (`vPanic` / halt) rather than `vSyscall` (`#2`). |
| `writeR0` | Warning | Instruction writes a result to `r0` (ignored by hardware). |
| `stackCompareHazard` | Warning | Passing `r6` (`sp`) to `blt`/`bgt`, which uses `r6` internally for stack scratch. |
| `lostLinkRegister` | Warning | Subroutine ending in `ret` invokes `call` without pushing `r7` (`lr`). |
| `calleeSavedClobber` | Warning | Subroutine ending in `ret` mutates `r4` or `r5` without saving it on the stack. |
| `stackImbalance` | Warning | Mismatched push vs. pop register counts in a single-exit subroutine. |
| `popmOrder` | Warning | `popm` reverses registers automatically—passing reversed registers breaks LIFO order! |
| `lifoOrder` | Warning | Consecutive single `pop` instructions do not reverse the `push` order. |
| `noComma` | Warning | Operands separated by commas (prohibited by Style Rule 1.1). *(Has Quick Fix)* |

### Style & Advisory Hints

| Code | Severity | Description |
| --- | --- | --- |
| `directSpMutation` | Info | Direct arithmetic/load mutation of `r6` (`sp`) outside stack macros or `movi`. |
| `explicitBrackets` | Hint | `lw`/`sw` written without explicit `[reg + #offset]` bracket notation (Style Rule 4.1). |
| `hashSpace` | Hint | Whitespace between `#` and digits (e.g. `# 1`, Style Rule 3.1). |
| `redundant` | Hint | No-op idioms like `mov r1 r1`, `addi r1 r1 #0`, or `subi r1 r1 #0`. |