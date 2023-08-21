# Overview
## Common Rules
### Variable Length Quantities (VLQs)
### Jump Loops
## Player State

# Script Formatting
## Data Blobs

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
| `00 - 0f` | | testchan | 1 | [CmdLo] _Channel_ | **Test channel.** Set `Q` to 1 if channel is disabled, 0 if not. |
| `40 - 4f` | | stopchan | 1 | [CmdLo] _Channel_ | **Stop channel.** Stop playing and disable channel. |
| `50 - 5f` | | subio | 1 | [CmdLo] _SeqIO Index_ | **Subtract IO.** Subtract `seqIO[N]` from `Q`. |
| `60 - 6f` | | loadbank | 3 | [CmdLo] _SeqIO Index_<br/>[1] Bank Index<br/>[1] Bank Slot |  |
| `70 - 7f` | | stio | 1 | [CmdLo] _SeqIO Index_ | **Store to IO.** Store value of `Q` to `seqIO[N]`. |
| `80 - 8f` | | ldio | 1 | [CmdLo] _SeqIO Index_ | **Load from IO.** Load value of `seqIO[N]` to `Q`, then set `seqIO[N]` to -1 if N < 2. |
| `90 - 9f` | | startchan | 3 | [CmdLo] _Channel_<br/>[2] _Address_ | **Start channel.** Start playing channel from specified address. |
| `a0 - af` | | rstartchan | 3 | [CmdLo] _Channel_<br/>[2] Offset | **Start channel relative.** Start playing channel from address corresponding to address of command + offset - 1. |
| `b0 - bf` | | loadseq | 4 | [CmdLo] _SeqIO Index_<br/>[1] Seq Index<br/>[2] _Address_ | **Load sequence.** Load data of seq with specified index to the specified address and store return value in specified IO slot. |
| `c4` | | (unk_C4) | 3 | [1] Player Index<br/>[1] Seq ID | **Load sequence to player.** Load sequence with index into the specified player. |
| `c5` | | (unk_C5) | 3 | [2] (Unknown) |  |
| `c6` | | (unk_C6) | 1 | - |  |
| `c7` | | sts | 4 | [1] Immediate<br/>[2] _Address_ | **Store to self.** Sets the byte at address to (`Q + immediate`). |
| `c8` | | sub| 2 | [1] Immediate | **Subtract immediate.** Subtract immediate value from `Q`. |
| `c9` | | and| 2 | [1] _Immediate_ | **AND immediate.** AND `Q` with immediate and store to `Q`. |
| `cc` | | ldi| 2 | [1] _Immediate_ | **Load immediate.** Set `Q` to immediate. |
| `cd` | | tblcall| 3 | [2] _Table Address_ | **Table call.** Call subroutine at address read from `data[A+Q]`  |
| `ce` | | rand | 3 | [2] Maximum | **Random.** Set `Q` to a random value between 0 and Max-1. If Max is 0, then random value can be any 8-bit signed value. |
| `d0` | | noteallocpolicy| 2 | [1] _Bitmask_| **Note allocation policy.** Specify note alloc behavior for sequence. Specified by bits in bitmask. |
| `d1` | | ldshorttablegate| 3 | [2] _Address_ | **Load short note table - gate.** Set address of short note gate table to param. |
| `d2` | | ldshorttablevel| 3 | [2] _Address_ | **Load short note table - velocity.** Set address of short note velocity table to param. |
| `d3` | | mutebhv | 2 | [1] _Bitmask_| **Mute behavior.** Set bits applying to mute behavior. |
| `d4` | | mute | 1 | - | **Mute.** Apply mute - result depends on current mute behavior. |
| `d5` | | mutescale | 2 | [1] Vol Multiplier | **Mute scale.** Set multiplier applied to volume when mute set. |
| `d6` | | disablechan | 3 | [2] _Bitmask_| **Disable channels.** Disable channels specified by bitmask. |
| `d7` | | initchan | 3 | [2] _Bitmask_| **Initialize channels.** Initialize channels specified by bitmask. |
| `d9` | | sexp | 2 | [1] Level | **Sequence expression.** Set master expression (volume alt) for sequence. |
| `da` | | sfade | 4 | [1] Mode<br/>[2] Time | **Sequence fade.** Start master volume fade over specified time. |
| `db` | | svol | 2 | [1] Level | **Sequence volume.** Set master volume for sequence player. |
| `dc` | | tempovar | 2 | [1] Amount | **Set tempo variance.** This value is added to tempo. |
| `dd` | | tempo | 2 | [1] _Tempo (BPM)_| **Set tempo.** Set the playback tempo in beats per minute. |
| `de` | | stprel | 2 | [1] Semitones | **Sequence transpose relative.** Change seq transposition by param semis. |
| `df` | | stp | 2 | [1] Semitones | **Sequence transpose.** Set sequence transposition to param. |
| `ef` | | print | 4 | [2] _Address_<br/> [1] Value |

## Channel Context
| Value(s) | Mnemonic (zeldaret) | Mnemonic (seq64) | Size | Parameters | Description |
| ----- | ----- | ----- | ----- | ----- | ----- |
| `00 - 0f` | | cdelay | 1 | [CmdLo] _Time (ticks)_ | |
| `10 - 17` | | loadspl | 1 | [CmdLo] _ChanIO Index_ | |
| `18 - 1f` | | loadsplp | 1 | [CmdLo] _ChanIO Index_ + 8| |
| `20 - 2f` | | startchan | 3 | [CmdLo] _Channel_ <br/>[2] _Address_| |
| `30 - 3f` | | stcio | 2 | [CmdLo] _Channel_ <br/>[1] _ChanIO Index_| |
| `40 - 4f` | | ldcio | 2 | [CmdLo] _Channel_ <br/>[1] _ChanIO Index_| |
| `50 - 5f` | | subio | 1 | [CmdLo] _ChanIO Index_| |
| `60 - 6f` | | ldio | 1 | [CmdLo] _ChanIO Index_| |
| `70 - 77` | | stio | 1 | [CmdLo] _ChanIO Index_| |
| `78 - 7f` | | rstartlayer | 3 | [CmdLo] _Layer Index_ + 8<br/>[2] Offset| |
| `80 - 87` | | testlayer | 1 | [CmdLo] _Layer Index_| |
| `88 - 8f` | | startlayer | 3 | [CmdLo] _Layer Index_ + 8<br/>[2] _Address_| |
| `90 - 97` | | stoplayer | 1 | [CmdLo] _Layer Index_| |
| `98 - 9f` | | dynstartlayer | 3 | [CmdLo] _Layer Index_ + 8<br/>| |
| `b0` | | setfilter | 3 | [2] _Address_| |
| `b1` | | clearfilter | 1 | - | |
| `b2` | | ldptbl | 3 | [2] _Address_| |
| `b3` | | copyfilter | 2 | [1] _Filter Indices_ | |
| `b4` | | p2dyntable | 1 | - | |
| `b5` | | dyntable2p | 1 | - | |
| `b6` | | lddyn| 1 | - | |
| `b7` | | randp | 2 | [1] Maximum | |
| `b8` | | rand | 2 | [1] Maximum | |
| `b9` | | velrand | 2 | [1] Amount | |
| `ba` | | gaterand | 2 | [1] Amount | |
| `bb` | | (unk_BB) | 4 | [1] (Unknown) <br/> [2] (Unknown)| |
| `bc` | | addp | 3 | [2] Immediate | |
| `bd` | | randaddp | 3 | [1] Maximum <br/> [2] Immediate | |
| `c1` | | instr | 2 | [1] Program ID | |
| `c2` | | dyntable | 3 | [2] _Address_| |
| `c3` | | shorton | 1 | - | |
| `c4` | | shortoff | 1 | - | |
| `c5` | | dynsetdyntable| 1 | - | |
| `c6` | | bank | 2 | [1] Bank ID | |
| `c7` | | sts | 4 | [1] Immediate <br/> [2] _Address_ | |
| `c8` | | sub | 2 | [1] Immediate | |
| `c9` | | and | 2 | [1] _Immediate_ | |
| `ca` | | mutebhv | 2 | [1] _Bitmask_ | |
| `cb` | | lds | 3 | [2] _Address_ | |
| `cc` | | ldi | 2 | [1] _Immediate_ | |
| `cd` | | stopchan | 2 | [1] _Channel_ | |
| `ce` | | ldpi | 3 | [2] _Address_ | |
| `cf` | | stps | 3 | [2] _Address_ | |
| `d0` | | stereoheadseteffects | 2 | [1] Value | |
| `d1` | | noteallocpolicy | 2 | [1] _Bitmask_ | |
| `d2` | | sustain | 2 | [1] Level | |
| `d3` | | pitchbend | 2 | [1] Amount | |
| `d4` | | reverb | 2 | [1] Level | |
| `d7` | | vibfreq | 2 | [1] Value | |
| `d8` | | vibdepth | 2 | [1] Value | |
| `d9` | | release | 2 | [1] _Value_ | |
| `da` | | cenvelope | 3 | [2] _Address_ | |
| `db` | | ctp | 2 | [1] Semitones | |
| `dc` | | panmix | 2 | [1] Weight | |
| `dd` | | cpan | 2 | [1] Value | |
| `de` | | freqscale | 3 | [2] Value | |
| `df` | | cvol | 2 | [1] Value | |
| `e0` | | cexp | 2 | [1] Value | |
| `e1` | | vibfreqenv | 4 | [1] Start<br/> [1] Target <br/> [1] Time | |
| `e2` | | vibdepthenv | 4 | [1] Start<br/> [1] Target <br/> [1] Time | |
| `e3` | | vibdelay | 2 | [1] Value | |
| `e4` | | dyncall | 1 |- | |
| `e5` | | reverbidx | 2 | [1] Value | |
| `e6` | | splvari | 2 | [1] Value | |
| `e7` | | ldcparams | 3 | [2] _Address_ | |
| `e8` | | cparams | 9 | [1] Mute behavior <br/> [1] Note alloc <br/> [1] Priority <br/> [1] Transposition <br/> [1] Pan <br/> [1] Pan weight <br/> [1] Reverb <br/> [1] Reverb index| |
| `e9` | | notepriority | 2 | [1] Value | |
| `ea` | | halt | 1 | - | |
| `eb` | | bankinstr | 3 | [1] Bank <br/> [1] Program | |
| `ec` | | chanreset | 1 | - | |
| `ed` | | filgain | 2 | [1] Value | |
| `ee` | | cbend2 | 2 | [1] Amount | |

## Layer/Voice Context
## Enums & Flags