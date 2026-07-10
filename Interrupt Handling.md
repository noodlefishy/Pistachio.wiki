Interrupts and Traps allow userland programs to pause and hand control to the kernel. (eg, printing to the screen).  

## The trigger
A userland program requests an OS action by triggering a **software trap** using the `syscall` macro.  
```Ink Assembly
syscall 5       // Explands to: `jalr r0 r0 5` 
```

## Hardware Responses
When the CPU executes a `jalr` with an immediate value greater than `0`, it automatically:
- **Changes Privilege levels**: Switches from `User Mode` to `Kernel Mode`.
- **Saves State**: Copies the `pc` to a hidden `epc` (**Exception** Program Counter). 
- **Vector Jump**: It uses the immediate from `jalr` (eg `5`) as a memory address in the Vector Table (0x0002 - 0x003F).

# Returning from interrupt (RTI)
To Return the control back to the userland program. The OS triggers Trap 15 (Return From Interrupt). 

```Ink Assembly
jalr r0 r0 15
```
The hardware drops privileges back to `User Mode`, restores `pc = epc`, and resumes the user program. 