| Value(s) | Mnemonic (zeldaret) | Mnemonic (seq64) | Size | Parameters | Description |
| ----- | ----- | ----- | ----- | ----- | ----- |
| `f0` | freenotelist | unreservenotes | 1 | - |  |
| `f1` | allocnotelist | reservenotes | 2 | [1] Count |  |
| `f2` | rbltz | rbltz | 2 | [1] Offset | **Branch if less than zero relative.** Jump to address param bytes from the address of the byte before this command if `Q < 0` |
| `f3` | rbeqz | rbeqz | 2 | [1] Offset | **Branch if equal to zero relative.** Jump to target if `Q == 0` |
| `f4` | rjump | rjump| 2 | [1] Offset | **Jump relative** unconditionally. |
| `f5` |bgez | bgez | 3 | [2] _Address_ | **Branch if greater than or equal to zero.** Jump to target if `Q >= 0` |
| `f6` | break | break | 1 | - | **Break loop.** Pop top of return stack without jumping. |
| `f7` | loopend | loopend| 1 | - | **Loop end** - jump to loop point if any loops remaining. |
| `f8` | loop | loop | 2 | [1] Loop Count | **Loop start.** Marks start of loop. (May push loop addr to return stack?) |
| `f9` | bltz | bltz | 3 | [2] _Address_ | **Branch if less than zero.** Jump to target absolute address if `Q < 0.` |
| `fa` | beqz | beqz | 3 | [2] _Address_ | **Branch if equal to zero.** Jump to target if `Q == 0.` |
| `fb` | jump | jump | 3 | [2] _Address_ | **Jump** unconditionally. |
| `fc` | call | call | 3 | [2] _Address_ | **Call subroutine.** Push address to return stack, and jump unconditionally to target. |
| `fd` | delay | delay | 2-3 | [VLQ] _Time (ticks)_ | **Wait** (length) ticks before reading the next command. |
| `fe` | delay1 | yield | 1 | - | **Track yield.** Track stops reading, lets script player continue to next track. Functionally a 1 tick wait. |
| `ff` | end | end | 1 | - | **End of track**. Continue from address popped from stack, if none then stop track. |