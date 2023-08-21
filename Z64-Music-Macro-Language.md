# Overview
## Common Rules
### Variable Length Quantities (VLQs)
### Jump Loops
## Player State
# Commands
Unsigned parameters are listed in italics.

## All Contexts (Program Flow Commands)

| Value(s) | Name (zeldaret) | Name (seq64) | Size | Parameters | Description |
| ----- | ----- | ----- | ----- | ----- | ----- |
| `f0` | | unreservenotes | 1 | - |  |
| `f1` | | reservenotes | 2 | [1] Count |  |
| `f2` | | rbltz | 2 | [1] Offset | **Branch if less than zero relative.** Jump to address param bytes from the address of the byte before this command if `Q < 0` |
| `f3` | | rbeqz | 2 | [1] Offset | **Branch if equal to zero relative.** Jump to target if `Q == 0` |
| `f4` | | rjump| 2 | [1] Offset | **Jump relative** unconditionally. |
| `f5` | | bgez | 3 | [2] _Address_ | **Branch if greater than or equal to zero.** Jump to target if `Q >= 0` |
| `f6` | | break | 1 | - | **Break loop.** Pop top of return stack without jumping. |
| `f7` | | loopend| 1 | - | **Loop end** - jump to loop point if any loops remaining. |
| `f8` | | loop | 2 | [1] Loop Count | **Loop start.** Marks start of loop. (May push loop addr to return stack?) |
| `f9` | | bltz | 3 | [2] _Address_ | **Branch if less than zero.** Jump to target absolute address if `Q < 0.` |
| `fa` | | beqz | 3 | [2] _Address_ | **Branch if equal to zero.** Jump to target if `Q == 0.` |
| `fb` | | jump | 3 | [2] _Address_ | **Jump** unconditionally. |
| `fc` | | call | 3 | [2] _Address_ | **Call subroutine.** Push address to return stack, and jump unconditionally to target. |
| `fd` | | delay | 2-3 | [VLQ] Time (ticks) | **Wait** (length) ticks before reading the next command. |
| `fe` | | yield | 1 | - | **Track yield.** Track stops reading, lets script player continue to next track. Functionally a 1 tick wait. |
| `ff` | | end | 1 | - | **End of track**. Continue from address popped from stack, if none then stop track. |

## Sequence Context



## Channel Context
## Layer/Voice Context
# Script Formatting
## Data Blobs