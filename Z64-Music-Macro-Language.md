# Overview
## Common Rules
### Variable Length Quantities (VLQs)
### Jump Loops
## Player State
# Commands
Unsigned parameters are listed in italics.

## All Contexts (Program Flow Commands)

| Value(s) | Mnemonic (zeldaret) | Mnemonic (seq64) | Size | Parameters | Description |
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
| `fd` | | delay | 2-3 | [VLQ] _Time (ticks)_ | **Wait** (length) ticks before reading the next command. |
| `fe` | | yield | 1 | - | **Track yield.** Track stops reading, lets script player continue to next track. Functionally a 1 tick wait. |
| `ff` | | end | 1 | - | **End of track**. Continue from address popped from stack, if none then stop track. |

## Sequence Context
| Value(s) | Mnemonic (zeldaret) | Mnemonic (seq64) | Size | Parameters | Description |
| ----- | ----- | ----- | ----- | ----- | ----- |
| `00 - 0f` | | testchan | 1 | [CmdLo] _Channel_ |  |
| `40 - 4f` | | stopchan | 1 | [CmdLo] _Channel_ |  |
| `50 - 5f` | | subio | 1 | [CmdLo] _SeqIO Index_ |  |
| `60 - 6f` | | loadbank | 3 | [CmdLo] _SeqIO Index_<br/>[1] Bank Index<br/>[1] Bank Slot |  |
| `70 - 7f` | | stio | 1 | [CmdLo] _SeqIO Index_ |  |
| `80 - 8f` | | ldio | 1 | [CmdLo] _SeqIO Index_ |  |
| `90 - 9f` | | startchan | 3 | [CmdLo] _Channel_<br/>[2] _Address_ |  |
| `a0 - af` | | rstartchan | 3 | [CmdLo] _Channel_<br/>[2] Offset |  |
| `b0 - bf` | | loadseq | 4 | [CmdLo] _SeqIO Index_<br/>[1] Seq Index<br/>[2] _Address_ |  |
| `c4` | | (unk_C4) | 3 | [1] Player Index<br/>[1] Seq ID |  |
| `c5` | | (unk_C5) | 3 | [2] (Unknown) |  |
| `c6` | | (unk_C6) | 1 | - |  |
| `c7` | | sts | 4 | [1] Offset<br/>[2] _Address_ |  |
| `c8` | | sub| 2 | [1] Immediate |  |
| `c9` | | and| 2 | [1] _Immediate_ |  |
| `cc` | | ldi| 2 | [1] _Immediate_ |  |
| `cd` | | tblcall| 3 | [2] _Table Address_ |  |
| `ce` | | rand | 3 | [2] Maximum |  |
| `d0` | | noteallocpolicy| 2 | [1] _Bitmask_|  |
| `d1` | | ldshorttablegate| 3 | [2] _Address_ |  |
| `d2` | | ldshorttablevel| 3 | [2] _Address_ |  |
| `d3` | | mutebhv | 2 | [1] _Bitmask_|  |
| `d4` | | mute | 1 | - |  |
| `d5` | | mutescale | 2 | [1] Vol Multiplier |  |
| `d6` | | disablechan | 3 | [2] _Bitmask_|  |
| `d7` | | initchan | 3 | [2] _Bitmask_|  |
| `d9` | | sexp | 2 | [1] Level |  |
| `da` | | sfade | 4 | [1] Mode<br/>[2] Time |  |
| `db` | | svol | 2 | [1] Level |  |
| `dc` | | tempovar | 2 | [1] Amount |  |
| `dd` | | tempo | 2 | [1] _Tempo (BPM)_|  |
| `de` | | stprel | 2 | [1] Semitones |  
| `df` | | stp | 2 | [1] Semitones |
| `ef` | | print | 4 | [2] _Address_<br/> [1] Value |


## Channel Context
## Layer/Voice Context
# Script Formatting
## Data Blobs