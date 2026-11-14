[<- Back to MMIO & Devices](https://github.com/noodlefishy/Pistachio/wiki/MMIO-&-Devices)

# Programmable Interval Timer (`pit`) Specification

The **Programmable Interval Timer** provides real-time millisecond countdowns for blocking delays (`sleep_ms`) and
periodic preemptive ticks (`irqTimer`) for the microkernel scheduler.

## Overview

* **Device Name:** `Programmable Interval Timer`
* **Device id:** `4`
* **Memory Address Range:** `0xFF10` – `0xFF13` (4 words)

---

## Register Map

| Address  | Name       | Access Type | Description                                                    |
|:---------|:-----------|:------------|:---------------------------------------------------------------|
| `0xFF10` | `PIT_CTRL` | Read/Write  | **Control Register:** Mode, enable flag, and interrupt toggle. |
| `0xFF11` | `PIT_RELD` | Read/Write  | **Reload Value:** Initial timer counter value in milliseconds. |
| `0xFF12` | `PIT_CURR` | Read-Only   | **Current Value:** Live countdown value remaining.             |
| `0xFF13` | `PIT_STUS` | Read/Clear  | **Status Register:** Timer expiry flag (clears on read).       |

---

## Register Details

### 1. `PIT_CTRL` (`0xFF10`)

* **Bit 0 (`0x0001`): Timer Enable:** `1` = Active countdown, `0` = Paused.
* **Bit 1 (`0x0002`): Mode Select:**
  * `0` = **One-Shot:** Counts down to 0, sets status flag, and stops.
  * `1` = **Periodic (Auto-Reload):** When counter reaches 0, resets to `PIT_RELD` and loops continuously.
* **Bit 2 (`0x0004`): Interrupt Enable:**
  * If set to `1`, reaching zero pulses interrupt line `0` (`irqTimer`).

### 2. `PIT_RELD` (`0xFF11`)

Sets the starting interval for countdown cycles in milliseconds:
* A value of `50` produces a `50 ms` tick rate (`20 Hz`, used by the microkernel scheduler).
* A value of `10` produces a `10 ms` tick rate (`100 Hz`).

### 3. `PIT_STUS` (`0xFF13`)

* **Bit 0 (`0x0001`): Expired Flag:** Set to `1` when the timer reaches 0. Reading this register automatically clears
  the flag back to `0`.

---

## Ink Assembly Example: Hardware Delay Function

```assembly
// Sleeps execution for N milliseconds
// Input: r1 = delay in milliseconds
pit_sleep_ms:
	movi r2 0xFF10 // PIT Base

	// 1. Stop timer and set reload value
	sw r0 [r2 + #0] // PIT_CTRL = 0 (Stop)
	sw r1 [r2 + #1] // PIT_RELD = N ms

	// 2. Start timer in One-Shot mode (Bit 0 = 1)
	movi r3 #1
	sw r3 [r2 + #0] // PIT_CTRL = 1

	// 3. Poll PIT_STUS until Bit 0 is set
	.wait_timer:
		lw r3 [r2 + #3] // PIT_STUS
		beq r3 r0 .wait_timer // Loop until expired flag is 1!

	ret
```