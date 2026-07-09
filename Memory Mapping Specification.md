# Memory Mapping Specifications

The Pistachio Virtual Machine uses a **16-bit memory model**. This memory is **word-addressed**.

This allows every possible value from `0x0000` to `0xFFFF` to be addressable.

Note: Internally the CPU handles these addresses as signed 16 bit values. Therefore, address `0`(signed) is actually
`65 536`(unassigned)


// goodnight