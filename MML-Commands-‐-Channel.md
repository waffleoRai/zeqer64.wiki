| Value(s) | Mnemonic (zeldaret) | Mnemonic (seq64) | Size | Parameters | Description |
| ----- | ----- | ----- | ----- | ----- | ----- |
| `00 - 0f` | cdelay | cdelay | 1 | [CmdLo] _Time (ticks)_ | |
| `10 - 17` | sample | loadspl | 1 | [CmdLo] _ChanIO Index_ | |
| `18 - 1f` | sampleptr | loadsplp | 1 | [CmdLo] _ChanIO Index_ + 8| |
| `20 - 2f` | ldchan | startchan | 3 | [CmdLo] _Channel_ <br/>[2] _Address_| |
| `30 - 3f` | stcio | stcio | 2 | [CmdLo] _Channel_ <br/>[1] _ChanIO Index_| |
| `40 - 4f` | ldcio | ldcio | 2 | [CmdLo] _Channel_ <br/>[1] _ChanIO Index_| |
| `50 - 5f` | subio | subio | 1 | [CmdLo] _ChanIO Index_| |
| `60 - 6f` | ldio | ldio | 1 | [CmdLo] _ChanIO Index_| |
| `70 - 77` | stio | stio | 1 | [CmdLo] _ChanIO Index_| |
| `78 - 7f` | rldlayer | rstartlayer | 3 | [CmdLo] _Layer Index_ + 8<br/>[2] Offset| |
| `80 - 87` | testlayer | testlayer | 1 | [CmdLo] _Layer Index_| |
| `88 - 8f` | ldlayer | startlayer | 3 | [CmdLo] _Layer Index_ + 8<br/>[2] _Address_| |
| `90 - 97` | dellayer | stoplayer | 1 | [CmdLo] _Layer Index_| |
| `98 - 9f` | dynldlayer | dynstartlayer | 3 | [CmdLo] _Layer Index_ + 8<br/>| |
| `b0` | ldfilter | setfilter | 3 | [2] _Address_| |
| `b1` | freefilter | clearfilter | 1 | - | |
| `b2` | ldseqtoptr | ldptbl | 3 | [2] _Address_| |
| `b3` | filter | copyfilter | 2 | [1] _Filter Indices_ | |
| `b4` | ptrtodyntbl | p2dyntable | 1 | - | |
| `b5` | dyntbltoptr | dyntable2p | 1 | - | |
| `b6` | dyntblv | lddyn| 1 | - | |
| `b7` | randtoptr | randp | 2 | [1] Maximum | |
| `b8` | rand | rand | 2 | [1] Maximum | |
| `b9` | randvel | velrand | 2 | [1] Amount | |
| `ba` | randgate | gaterand | 2 | [1] Amount | |
| `bb` | unkbb | chorus | 4 | [1] (Unknown) <br/> [2] (Unknown)| |
| `bc` | ptradd | addp | 3 | [2] Immediate | |
| `bd` | randptr | randaddp | 3 | [1] Maximum <br/> [2] Immediate | |
| `c1` | instr | instr | 2 | [1] Program ID | |
| `c2` | dyntbl | dyntable | 3 | [2] _Address_| |
| `c3` | short | shorton | 1 | - | |
| `c4` | noshort | shortoff | 1 | - | |
| `c5` | dyntbllookup | dynsetdyntable| 1 | - | |
| `c6` | font | bank | 2 | [1] Bank ID | |
| `c7` | stseq | sts | 4 | [1] Immediate <br/> [2] _Address_ | |
| `c8` | sub | sub | 2 | [1] Immediate | |
| `c9` | and | and | 2 | [1] _Immediate_ | |
| `ca` | mutebhv | mutebhv | 2 | [1] _Bitmask_ | |
| `cb` | ldseq | lds | 3 | [2] _Address_ | |
| `cc` | ldi | ldi | 2 | [1] _Immediate_ | |
| `cd` | stopchan | stopchan | 2 | [1] _Channel_ | |
| `ce` | ldptr | ldpi | 3 | [2] _Address_ | |
| `cf` | stptrtoseq | stps | 3 | [2] _Address_ | |
| `d0` | effects | stereoheadseteffects | 2 | [1] Value | |
| `d1` | notealloc | noteallocpolicy | 2 | [1] _Bitmask_ | |
| `d2` | sustain | relsustain | 2 | [1] Level | |
| `d3` | bend | pitchbend | 2 | [1] Amount | |
| `d4` | reverb | reverb | 2 | [1] Level | |
| `d7` | vibfreq | vibfreq | 2 | [1] Value | |
| `d8` | vibdepth | vibdepth | 2 | [1] Value | |
| `d9` | releaserate | release | 2 | [1] _Value_ | |
| `da` | envelope | cenvelope | 3 | [2] _Address_ | |
| `db` | transpose | ctp | 2 | [1] Semitones | |
| `dc` | panweight | panmix | 2 | [1] Weight | |
| `dd` | pan | cpan | 2 | [1] Value | |
| `de` | freqscale | freqscale | 3 | [2] Value | |
| `df` | vol | cvol | 2 | [1] Value | |
| `e0` | volexp | cexp | 2 | [1] Value | |
| `e1` | vibfreqgrad | vibfreqenv | 4 | [1] Start<br/> [1] Target <br/> [1] Time | |
| `e2` | vibdepthgrad | vibdepthenv | 4 | [1] Start<br/> [1] Target <br/> [1] Time | |
| `e3` | vibdelay | vibdelay | 2 | [1] Value | |
| `e4` | dyncall | dyncall | 1 |- | |
| `e5` | rvrbidx | reverbidx | 2 | [1] Value | |
| `e6` | samplebook | splvari | 2 | [1] Value | |
| `e7` | ldparams | ldcparams | 3 | [2] _Address_ | |
| `e8` | params | cparams | 9 | [1] Mute behavior <br/> [1] Note alloc <br/> [1] Priority <br/> [1] Transposition <br/> [1] Pan <br/> [1] Pan weight <br/> [1] Reverb <br/> [1] Reverb index| |
| `e9` | notepri | notepriority | 2 | [1] Value | |
| `ea` | stop | halt | 1 | - | |
| `eb` | fontinstr | bankinstr | 3 | [1] Bank <br/> [1] Program | |
| `ec` | | chanreset | 1 | - | |
| `ed` | gain | filgain | 2 | [1] Value | |
| `ee` | bendfine | cbend2 | 2 | [1] Amount | |