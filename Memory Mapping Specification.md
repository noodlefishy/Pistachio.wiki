# Memory Mapping Specifications

The Pistachio Virtual Machine uses a **16-bit memory model**. This memory is **word-addressed**.

This allows every possible value from `0x0000` to `0xFFFF` to be addressable.

Note: Internally the CPU handles these addresses as signed 16 bit values. Therefore, address `0`(signed) is actually
`65 536`(unassigned)


// goodnight
```kotlin
object MemoryMapRanges { // 64 KB
    val vectorRange: IntRange   = 0x0000..0x003F // 0,0625  kb | 64w
    val kernelRange: IntRange   = 0x0040..0x2FFF // 11,9375 kb | 12 224w
    val userLandRange: IntRange = 0x3000..0xFDFF // 51,5    kb | 52 736w
    val mmioRange: IntRange     = 0xFE00..0xFFFF // 0,5     kb | 512w
}
```