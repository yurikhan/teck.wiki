# Motivation

Truly Ergonomic reports:

> [S]ome users mention that they have problems with “key chattering” or “contact bouncing” which is a natural occurrence in mechanical switches that can cause one switch-press to be detected as multiple presses. Usually the firmware can detect this and change the repetition by using a timer and minor logic. We were told our firmware has this timer and logic, but it appears not to work under all circumstances. We wonder if you can take a look and test different settings so this repetition does not occur or occurs the least possible.

# Review

The original firmware (which my hack is based on) contains some code that looks like a debouncing routine at addresses 1583h through 15ACh. It works roughly along the following algorithm:

* Keep the last seen state of each [column](Key-matrix) in memory at 26h÷37h.
* Read each column in turn.
 * If the new column value is equal to the last, return without registering any new events.
 * Wait for 100µs.
 * Read the same column again.
 * Loop until the two readings give the same value. (This can trigger the early break if the next reading gives the previous stored value.)
 * Process the changed keys (if any).
 * Store the new value into the “last seen” array.
 * Wait for 500µs.
 * If numlock cooldown is in effect, decrement the numlock counter and wait for 750µs.
 * If the numlock cooldown counter expires, emit a `Num Lock` keypress, wait for 1000µs, emit a `Num Lock` release, wait for 500µs.
* When the column index advances to 18, transmit a HID report to the host.

In this scheme, changes stabilize after two reads of the same value, either immediately subsequent, or after a 100µs delay. This can be described as 100µs debouncing interval.