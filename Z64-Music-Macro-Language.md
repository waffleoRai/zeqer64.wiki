# Overview
## Common Rules
### Variable Length Quantities (VLQs)
### Jump Loops
## Player State
Sequence players need to be able to communicate with the rest of the game to react to player input and whatnot. This section will go over the sequence player, channel, and layer parameters tracked during sequence play.

### Sequence
The full structure definition (`SequencePlayer`) for the sequence player can be found in `z64audio.h` in the decomp repo for OoT. 

The sequence player has 8 signed one-byte "registers" for `SequencePlayer.soundScriptIO` storing values for itself and communicating with the outside game. This is shortened to `seqIO` in this documentation.

# Script Formatting
## Data Blobs

# Commands
## Summary
## Enums & Flags