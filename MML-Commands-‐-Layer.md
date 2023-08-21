# Command Table
| Value(s) | Mnemonic (zeldaret) | Mnemonic (seq64) | Size | Parameters | Description |
| ----- | ----- | ----- | ----- | ----- | ----- |
| `00 - 3f` | | notedvg | 4-5 | [Cmd] Note <br/> [VLQ] _Time (ticks)_ <br/> [1] Velocity <br/> [1] _Gate_ |  |
| `40 - 7f` | | notedv | 3-4 | [Cmd] Note <br/> [VLQ] _Time (ticks)_ <br/> [1] Velocity |  |
| `80 - bf` | | notevg | 3 | [Cmd] Note <br/> [1] Velocity <br/> [1] _Gate_ |  |
| `c0` | | ldelay | 2-3 | [VLQ] _Time (ticks)_ |  |
| `c1` | | shortvel | 2 | [1] Value |  |
| `c2` | | ltp | 2 | [1] Semitones |  |
| `c3` | | shortdelay | 2-3 | [VLQ] _Time (ticks)_ |  |
| `c4` | | legatoon | 1 | - |  |
| `c5` | | legatooff | 1 | - |  |
| `c6` | | linst | 2 | [1] Program |  |
| `c7` | | portamento | 4 | [1] Mode <br/> [1] Target <br/> [1] Time |  |
| `c8` | | portamentooff | 1 | - |  |
| `c9` | | shortgate | 2 | [1] _Value_ |  |
| `ca` | | lpan  | 2 | [1] Value |  |
| `cb` | | lenvelope  | 4 | [1] _Address_ <br/> [1] _Release_|  |
| `cc` | | drumpanoff | 1 | - |  |
| `cd` | | reverbphase | 2 | [1] Value |  |
| `ce` | | lbend2 | 2 | [1] Amount |  |
| `cf` | | lrelease | 2 | [1] _Value_ |  |
| `d0 - df` | | shorttablevel | 1 | [CmdLo] _Index_ |  |
| `e0 - ef` | | shorttablegate| 1 | [CmdLo] _Index_ |  |

# Note Commands