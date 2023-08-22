# Audio Specs Table
This is from OoT Debug (see `audio_init_params.c` for data, `z64audio.c` for struct def) (note: link to zeldaret repo).

## General
| Setting | Sample Rate | Voices | Players | Reverb Count | Rvb Settings Index | 
| ----- | ----- | ----- | ----- | ----- | ----- |
| Default | 32000 | 24 | 4 | 2 | 0 |
| (unk 01) | 32000 | 24 | 4 | 2 | 1 |
| (unk 02) | 32000 | 24 | 4 | 2 | 2 |
| (unk 03) | 32000 | 23 | 4 | 2 | 4 |
| (unk 04) | 32000 | 23 | 4 | 2 | 5 |
| (unk 05) | 32000 | 24 | 4 | 2 | 6 |
| (unk 06) | 32000 | 24 | 4 | 2 | 7 |
| (unk 07) | 32000 | 23 | 4 | 2 | 8 |
| (unk 08) | 32000 | 24 | 4 | 2 | 9 |
| (unk 09) | 32000 | 23 | 4 | 2 | 8 |
| (unk 10) | 32000 | 28 | 3 | 2 | 10 |
| (unk 11) | 32000 | 28 | 3 | 1 | 11 |
| (unk 12) | 32000 | 28 | 3 | 1 | 11 |
| (unk 13) | 32000 | 22 | 4 | 2 | 0 |
| (unk 14) | 32000 | 22 | 4 | 2 | 8 |
| (unk 15) | 32000 | 16 | 4 | 2 | 0 |
| (unk 16) | 22050 | 24 | 4 | 2 | 0 |
| (unk 17) | 32000 | 24 | 4 | 2 | 2 |

## Sample Buffer Sizes
| Setting | DMA (Short) |  DMA (Long) | WArc (Persist) | WArc (Temp) | Samples (Persist) | Samples (Temp) |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Default | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 01) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 02) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 03) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 04) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 05) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 06) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 07) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 08) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 09) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 10) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 11) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 12) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 13) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 14) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 15) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 16) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |
| (unk 17) | `0x300` (768 bytes) | `0x200` (512 bytes) | 0 | 0 | 0 | 0 |

## Font/Seq Buffer Sizes
| Setting | Seq (Persist) | Seq (Temp) | Font (Persist) | Font (Temp)
| ----- | ----- | ----- | ----- | ----- |
| Default | `0x7F0` (2032 bytes) | `0x4000` (16 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 01) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 02) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 03) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 04) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 05) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 06) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 07) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 08) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 09) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 10) | `0x7F0` (2032 bytes) | `0x2800` (~10 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 11) | 0 | `0x4000` (16kB) | `0x4800` (18 kB) | 0 |
| (unk 12) | 0 | `0x4000` (16kB) | 0 | `0x4800` (18 kB) |
| (unk 13) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 14) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 15) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 16) | `0x7F0` (2032 bytes) | `0x3800` (14 kB) | `0xE00` (3584 bytes) | `0x2880` (~10kB) |
| (unk 17) | `0x7F0` (2032 bytes) | `0x3600` (~13 kB) | `0xE00` (3584 bytes) | `0x2600` (~9.7kB) |