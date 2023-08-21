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
| `f4` | | rjump| 2 | [1] Offset |  |
| `f5` | | bgez | 3 | [2] _Address_ |  |
| `f6` | | break | 1 | - | |
| `f7` | | loopend| 1 | - | |

## Sequence Context



## Channel Context
## Layer/Voice Context
# Script Formatting
## Data Blobs