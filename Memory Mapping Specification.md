The Pistachio Virtual Machine uses a **16-bit memory model**. This memory is **word-addressed**.

This allows every possible value from `0x0000` to `0xFFFF` to be addressable.

Note: Internally the CPU handles these addresses as signed 16 bit values. Therefore, address `0`(signed) is actually
`65 536`(unassigned)


// goodnight
```kotlin
@Suppress("RedundantVisibilityModifier")
object MemoryMapRanges { // 64 KB
    @JvmStatic internal val vectorRange: IntRange   by lazy { return@lazy 0x0000.rangeTo(other = 0x003F) } // 0,0625  kb | 64w
    @JvmStatic internal val kernelRange: IntRange   by lazy { return@lazy 0x0040.rangeTo(other = 0x2FFF) } // 11,9375 kb | 12 224w
    @JvmStatic internal val userLandRange: IntRange by lazy { return@lazy 0x3000.rangeTo(other = 0xFDFF) } // 51,5    kb | 52 736w
    @JvmStatic internal val mmioRange: IntRange     by lazy { return@lazy 0xFE00.rangeTo(other = 0xFFFF) } // 0,5     kb | 512w
}
```