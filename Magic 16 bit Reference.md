The **Inky Assembler** provides several built-in constant variables known as _"Magic Values"_.  
You can use these in your code by prefixing them with a `$`. (eg, `movi r1, $SBIT`).

These are evaluated at compile-time and replace the symbol with the corresponding 16-bit number.

## Maths & Logical Constants

Useful for 2's complement maths, boolean logic, and bitwise operations.

| Symbol  | Name        | Decimal  | Hex      | Description                                                                   |
|---------|-------------|----------|----------|-------------------------------------------------------------------------------|
| `$AONS` | All Ons     | `-1`     | `0xFFFF` | Represents -1, used for bitwise NOT operations.<br/>eg, `nand r1, r2, $AONS`. |
| `$SBIT` | Sign Bit    | `-32768` | `0x8000` | The 16th bit (MSB). Used to check if a 16-bit number is negative.             |
| `$MXIT` | Max Integer | `32767`  | `0x7FFF` | The largest possible signed 16-bit value.                                     |
| `$UNIT` | Unit Value  | `1`      | `0x0001` | The value 1. Useful for increments and 2's complement negation.               |

## Bitmasks

Used to isolate specific bits within a 16-bit word.

| Symbol   | Name                  | Decimal | Hex      | Mask Location  |
|----------|:----------------------|---------|----------|----------------|
| `$M_OC`  | Opcode Mask           | `-8192` | `0xE000` | Bits `15 - 13` |
| `$M_RA`  | Register A Mask       | `7168`  | `0x1C00` | Bits `12 - 10` |
| `$M_RB`  | Register B Mask       | `896`   | `0x0380` | Bits `9 - 7`   |
| `$M_RC`  | Register C Mask       | `7`     | `0x0007` | Bits `2 - 0`   |
| `$M_I7`  | Immediate 7-bit Mask  | `127`   | `0x007F` | Bits `6 - 0`   |
| `$M_I10` | Immediate 10-bit Mask | `1023`  | `0x03FF` | Bits `9 - 0`   |
| `$M_LB`  | Lower Byte Mask       | `255`   | `0x00FF` | Bits `7 - 0`   |
| `$M_UB`  | Upper Byte Mask       | `-256`  | `0xFF00` | Bits `15 - 8`  |

## Bit Shifts

Number of bits required to shift right to isolate instruction components.

| Symbol  | Name             | Decimal | Hex      |
|---------|:-----------------|---------|----------|
| `$S_OC` | Opcode Shift     | `13`    | `0x000D` |
| `$S_RA` | Register A Shift | `10`    | `0x000A` |
| `$S_RB` | Register B Shift | `7`     | `0x0007` |

## Hardware Limits

Boundaries for immediate fields in instructions.

| Symbol  | Name                             | Decimal | Hex      | Description                                                     |
|---------|----------------------------------|---------|----------|-----------------------------------------------------------------|
| `$HPLI` | Highest Positive Lower Immediate | `63`    | `0x003F` | The largest 7-bit signed value allowed in ADDI/LW/SW/BEQ.       |
| `$LNLI` | Lowest Negative Lower Immediate  | `-64`   | `0xFFC0` | The most negative 7-bit signed value allowed in ADDI/LW/SW/BEQ. |
| `$HUI`  | Highest Upper Immediate          | `1023`  | `0x03FF` | The largest 10-bit value allowed in an LUI instruction.         |
