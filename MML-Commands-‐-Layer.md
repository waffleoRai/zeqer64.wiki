# Command Table
Note layer commands change depending on whether the layer has been set to "short note mode" or not. Tables are separated thusly.

## Common Commands
| Value(s) | Mnemonic (zeldaret) | Mnemonic (seq64) | Size | Parameters | Description |
| ----- | ----- | ----- | ----- | ----- | ----- |
| `c0` | ldelay | ldelay | 2-3 | [VLQ] _Time (ticks)_ | **Layer delay.** Rest (This voice is silent for arg ticks) |
| `c1` | shortvel | shortvel | 2 | [1] Value | **Set short velocity:** Sets velocity for subsequent "short notes"  |
| `c2` | transpose | ltp | 2 | [1] Semitones | **Layer transpose.** Sets transposition of layer in semitones. Used for hitting notes outside main range.|
| `c3` | shortdelay | shortdelay | 2-3 | [VLQ] _Time (ticks)_ | **Set short delay:** Sets note length for subsequent "short notes" |
| `c4` | legato | legatoon | 1 | - | **Legato on.** Turns off envelope reset between notes. |
| `c5` | nolegato | legatooff | 1 | - | **Legato off.** Envelope returned to normal. |
| `c6` | instr | linst | 2 | [1] Program | **Layer set program (instrument):** Sets the instrument being used by this layer to the one at index in current soundfont. |
| `c7` | portamento | portamento | 4 | [1] Mode <br/> [1] Target <br/> [1] Time | **Portamento on** |
| `c8` | noportamento | portamentooff | 1 | - | **Portamento off** |
| `c9` | shortgate | shortgate | 2 | [1] _Value_ | **Set short gate:** Sets gate for subsequent "short notes" |
| `ca` | notepan | lpan  | 2 | [1] Value | **Layer set pan:** Sets pan for this layer. |
| `cb` | envelope | lenvelope  | 4 | [1] _Address_ <br/> [1] _Release_| **Layer envelope:** Sets envelope for layer to data at specified address.|
| `cc` | nodrumpan | drumpanoff | 1 | - | **Drum pan off:** Ignore pan values specified by drum instruments. |
| `cd` | stereo | reverbphase | 2 | [1] Value | **Reverb phase:** |
| `ce` | bendfine | lbend2 | 2 | [1] Amount | **Layer bend 2:** Set alternate pitchbend range? |
| `cf` | releaserate | lrelease | 2 | [1] _Value_ | **Layer release:** Set release value for layer. Overrides instrument release. |
| `d0 - df` | ldshortvel | shorttablevel | 1 | [CmdLo] _Index_ | **Short velocity from table:** Set short note velocity from velocity table. |
| `e0 - ef` | ldshortgate | shorttablegate| 1 | [CmdLo] _Index_ | **Short gate from table:** Set short note gate value from gate table. |

## Notes - Normal Mode
| Value(s) | Mnemonic (zeldaret) | Mnemonic (seq64) | Size | Parameters | Description |
| ----- | ----- | ----- | ----- | ----- | ----- |
| `00 - 3f` | notedvg | notedvg | 4-5 | [Cmd] Note <br/> [VLQ] _Time (ticks)_ <br/> [1] Velocity <br/> [1] _Gate_ | **Play Note (NTVG):** Note specified by command byte. |
| `40 - 7f` | notedv | notedv | 3-4 | [Cmd] Note <br/> [VLQ] _Time (ticks)_ <br/> [1] Velocity | **Play Note (NTV):** Note specified by `command byte - 0x40`. Gate parameter takes on value of previous note.|
| `80 - bf` | notevg | notevg | 3 | [Cmd] Note <br/> [1] Velocity <br/> [1] _Gate_ | **Play Note (NVG):** Note specified by `command byte - 0x80`. Time parameter takes on value of previous note.|

## Notes - Short Note Mode
| Value(s) | Mnemonic (zeldaret) | Mnemonic (seq64) | Size | Parameters | Description |
| ----- | ----- | ----- | ----- | ----- | ----- |
| `00 - 3f` | shortdvg | snoted | 2-3 | [Cmd] Note <br/> [VLQ] _Time (ticks)_ | **Play Short Note:** Note specified by command byte, only delay specified. |
| `40 - 7f` | shortdv | snotedef | 1 | [Cmd] Note | **Play Short Note:** Note specified by `command byte - 0x40`. Delay used is value set by `shortdelay` Gate parameter takes on value of previous note.|
| `80 - bf` | shortvg | snotelast | 1 | [Cmd] Note | **Play Short Note:** Note specified by `command byte - 0x80`. Time parameter takes on value of previous `snoted` note.|
