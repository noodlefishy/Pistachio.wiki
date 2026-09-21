The Pistachio Virtual Machine uses a **16-bit memory model**. This memory is **word-addressed**.  

This allows every value from `0x0000` to `0xFFFF` to be addressable.  

```kotlin
@Suppress("RedundantVisibilityModifier")
object MemoryMapRanges { // 128 KB
    @JvmStatic internal val vectorRange: IntRange   by lazy { return@lazy 0x0000.rangeTo(other = 0x003F) } // 0,125 kb | 64w
    @JvmStatic internal val kernelRange: IntRange   by lazy { return@lazy 0x0040.rangeTo(other = 0x2FFF) } // 23,875 kb | 12 224w
    @JvmStatic internal val userLandRange: IntRange by lazy { return@lazy 0x3000.rangeTo(other = 0xFDFF) } // 102,99 kb | 52 736w
    @JvmStatic internal val mmioRange: IntRange     by lazy { return@lazy 0xFE00.rangeTo(other = 0xFFFF) } // 1,0 kb | 512w
}
```