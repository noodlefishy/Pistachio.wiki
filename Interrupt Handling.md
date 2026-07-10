Interrupts and Traps allow userland programs to pause and hand control to the kernel. (eg, printing characters to the
screen).

## The Trigger

A userland program requests an OS action by triggering a **software trap** using the `syscall` macro.

```assembly
syscall 5       // Expands to: jalr r0, r0, 5 
```

## Hardware Response

When the CPU executes a `jalr` with an immediate value greater than `0`, it automatically:

- **Changes Privilege Level**: Switches from User Mode to Kernel Mode.
- **Saves State**: Copies the current `pc` to the hidden `epc` (Exception Program Counter).
- **Vector Jump**: Uses the immediate (eg, `5`) as an offset/address in the Vector Table (`0x0002` - `0x003F`).

# Returning from Interrupt (RTI)

To return control back to the userland program, the OS triggers Trap 15 (Return From Interrupt).

```assembly
jalr r0, r0, 15
```

The hardware drops privilege level back to User Mode, restores `pc = epc`, and resumes the user program!!