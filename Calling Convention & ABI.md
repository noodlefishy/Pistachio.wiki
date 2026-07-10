# Calling Convention & ABI

The Application Binary Interface (aka ABI) is the standard set of rules for how subroutines communicate with each other
in
Ink Assembly. By following these basic rules. You will guarantee that functions written in different files or even by
other people will work flawlessly with each other!!

## Register Responsibilities

Every register has a specific job during subroutine calls on how they are preserved.

| Register | Name  | Role / Usage                                                 | Preservation Rule |
|----------|-------|--------------------------------------------------------------|-------------------|
| `r0`     | ZR    | Always 0.                                                    | N/A               |
| `r1`     | A1/RV | Holds the first argument. Also holds Return Value.           | Caller-saved      |
| `r2`     | A2    | Holds the second argument.                                   | Caller-saved      |
| `r3`     | A3    | Holds the third argument.                                    | Caller-saved      |
| `r4`     | T1    | General purpose scratch register.                            | Callee-saved      |
| `r5`     | T2    | General purpose scratch register.                            | Callee-saved      |
| `r6`     | SP    | **Stack Poiner**. Points to the current TOP of the stack     | Callee-saved      |
| `r7`     | LR    | **Link Register**. Holds the return address for subroutines. | Caller-saved      |
