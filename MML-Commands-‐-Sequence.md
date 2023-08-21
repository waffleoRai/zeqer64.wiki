| Value(s) | Mnemonic (zeldaret) | Mnemonic (seq64) | Size | Parameters | Description |
| ----- | ----- | ----- | ----- | ----- | ----- |
| `00 - 0f` | testchan | testchan | 1 | [CmdLo] _Channel_ | **Test channel.** Set `Q` to 1 if channel is disabled, 0 if not. |
| `40 - 4f` | stopchan | stopchan | 1 | [CmdLo] _Channel_ | **Stop channel.** Stop playing and disable channel. |
| `50 - 5f` | subio | subio | 1 | [CmdLo] _SeqIO Index_ | **Subtract IO.** Subtract `seqIO[N]` from `Q`. |
| `60 - 6f` | ldres | loadbank | 3 | [CmdLo] _SeqIO Index_<br/>[1] Bank Index<br/>[1] Bank Slot |  |
| `70 - 7f` | stio | stio | 1 | [CmdLo] _SeqIO Index_ | **Store to IO.** Store value of `Q` to `seqIO[N]`. |
| `80 - 8f` | ldio | ldio | 1 | [CmdLo] _SeqIO Index_ | **Load from IO.** Load value of `seqIO[N]` to `Q`, then set `seqIO[N]` to -1 if N < 2. |
| `90 - 9f` | ldchan | startchan | 3 | [CmdLo] _Channel_<br/>[2] _Address_ | **Start channel.** Start playing channel from specified address. |
| `a0 - af` | rldchan | rstartchan | 3 | [CmdLo] _Channel_<br/>[2] Offset | **Start channel relative.** Start playing channel from address corresponding to address of command + offset - 1. |
| `b0 - bf` | ldseq | loadseq | 4 | [CmdLo] _SeqIO Index_<br/>[1] Seq Index<br/>[2] _Address_ | **Load sequence.** Load data of seq with specified index to the specified address and store return value in specified IO slot. |
| `c4` | runseq | (unk_C4) | 3 | [1] Player Index<br/>[1] Seq ID | **Load sequence to player.** Load sequence with index into the specified player. |
| `c5` | scriptctr | (unk_C5) | 3 | [2] (Unknown) |  |
| `c6` | stop | (unk_C6) | 1 | - |  |
| `c7` | stseq | sts | 4 | [1] Immediate<br/>[2] _Address_ | **Store to self.** Sets the byte at address to (`Q + immediate`). |
| `c8` | sub | sub| 2 | [1] Immediate | **Subtract immediate.** Subtract immediate value from `Q`. |
| `c9` | and | and| 2 | [1] _Immediate_ | **AND immediate.** AND `Q` with immediate and store to `Q`. |
| `cc` | ldi | ldi| 2 | [1] _Immediate_ | **Load immediate.** Set `Q` to immediate. |
| `cd` | dyncall | tblcall| 3 | [2] _Table Address_ | **Table call.** Call subroutine at address read from `data[A+Q]`  |
| `ce` | rand | rand | 3 | [2] Maximum | **Random.** Set `Q` to a random value between 0 and Max-1. If Max is 0, then random value can be any 8-bit signed value. |
| `d0` | notealloc | noteallocpolicy| 2 | [1] _Bitmask_| **Note allocation policy.** Specify note alloc behavior for sequence. Specified by bits in bitmask. |
| `d1` | ldshortgatearr | ldshorttablegate| 3 | [2] _Address_ | **Load short note table - gate.** Set address of short note gate table to param. |
| `d2` | ldshortvelarr | ldshorttablevel| 3 | [2] _Address_ | **Load short note table - velocity.** Set address of short note velocity table to param. |
| `d3` | mutebhv | mutebhv | 2 | [1] _Bitmask_| **Mute behavior.** Set bits applying to mute behavior. |
| `d4` | mute | mute | 1 | - | **Mute.** Apply mute - result depends on current mute behavior. |
| `d5` | mutescale | mutescale | 2 | [1] Vol Multiplier | **Mute scale.** Set multiplier applied to volume when mute set. |
| `d6` | freechan | disablechan | 3 | [2] _Bitmask_| **Disable channels.** Disable channels specified by bitmask. |
| `d7` | initchan | initchan | 3 | [2] _Bitmask_| **Initialize channels.** Initialize channels specified by bitmask. |
| `d9` | | sexp | 2 | [1] Level | **Sequence expression.** Set master expression (volume alt) for sequence. |
| `da` | volmode | sfade | 4 | [1] Mode<br/>[2] Time | **Sequence fade.** Start master volume fade over specified time. |
| `db` | vol | svol | 2 | [1] Level | **Sequence volume.** Set master volume for sequence player. |
| `dc` | tempochg | tempovar | 2 | [1] Amount | **Set tempo variance.** This value is added to tempo. |
| `dd` | tempo | tempo | 2 | [1] _Tempo (BPM)_| **Set tempo.** Set the playback tempo in beats per minute. |
| `de` | rtranspose | stprel | 2 | [1] Semitones | **Sequence transpose relative.** Change seq transposition by param semis. |
| `df` | transpose | stp | 2 | [1] Semitones | **Sequence transpose.** Set sequence transposition to param. |
| `ef` | | print | 4 | [2] _Address_<br/> [1] Value |