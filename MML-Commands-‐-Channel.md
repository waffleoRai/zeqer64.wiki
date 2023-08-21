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