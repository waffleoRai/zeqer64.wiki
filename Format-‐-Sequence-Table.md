# Zeqer Sequence Table
This table is used to store metadata about sequences in the workspace. There is some data duplication as some of these fields are also stored in the `META` block of the `USEQ` files. However, this table allows for quicker lookup.

**Byte Order:** Big-Endian

**Current Version:** 4 (As of 2023/07/31)

## File Format
### Header
Header Size: `0x10`
| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[8] | 8 | Magic Number | Identifier ("zeqrSEQt") |
| 0x08 | u16 | 2 | Flags | (Reserved) |
| 0x0A | s16 | 2 | Version | File version stored as a short. |
| 0x0C | s32 | 4 | Entry Count | Number of entries in the table. |

## Entry Format
### Format
| Offset | Type | Size | Field Name | Description | Versions |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | u32 | 4 | UID | Wave/sample instance ID. Should be unique for all samples.* |
| 0x04 | u16 | 2 | Flags | Flags about this sequence. (See below) |
| 0x06 | s8 | 1 | Medium | Medium enum for sample. See common sound enum page for more info. |
| 0x07 | s8 | 1 | Cache Policy | Cache policy enum for sample. See common sound enum page for more info. |
| 0x08 | u8[16] | 16 | MD5 | MD5 sum of the just the raw sequence data (encoded as it would appear on ROM). |
| 0x18 | u64 | 8 | Date Created | Timestamp for record creation (in epoch seconds). |
| 0x20 | u64 | 8 | Date Modified | Timestamp for record modification (in epoch seconds). |
| 0x28 | blob | 4+ | Bank Chunk | UID or UIDs of soundfonts (soundbanks) used to playback this sequence. |
| 0x2C** | VLS 2x2 | Var | Name | Name of sequence (UTF8). |
| Var | VLS 2x2 | Var | Tag String | Semicolon delimited list of tags stored as single string (UTF8). | 2+ |
| Var | VLS 2x2 | Var | Enum Stem | String to be used as basis for macro name in decomp build compatible output (ASCII). | 3+ |

\* UIDs of `0x00000000` (0) and `0xFFFFFFFF` (-1 signed) denote an empty UID field.

\*\* Will be further down if multi bank.

### Bank Chunk (Single Bank)
| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | u32 | 4 | Bank UID | UID of soundbank/soundfont used to play this seq. |

### Bank Chunk (Multi Bank)
| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | s16 | 2 | Bank Count | Number of banks/fonts linked to this seq. |
| 0x02 | u32 | 4n | Bank UID | UIDs (in order) for each bank/font linked. |


### Flags
| Bit(s) | Field | Versions |
| ----- | ----- | ----- |
| 0 | Multiple associated banks? |
| 1 | Program seq stored in project file? | 4+ |
| 2-7 | (Reserved) |
| 8 | Custom Seq | 4+ |
| 9 | In OoT | 4+ |
| 10 | In MM | 4+ |
| 11 | (Reserved) |
| 12-15 | Sequence Usage (See below) | 4+ |

### Sequence Usage Types
| Value | Description | Versions |
| ----- | ----- | ----- |
| 0 | Unset/Unknown | 4+ |
| 1 | BGM (Standard) | 4+ |
| 2 | BGM Program | 4+ |
| 3 | BGM Piece | 4+ |
| 4 | Jingle | 4+ |
| 5 | Ocarina Song | 4+ |
| 6 | Cutscene SFX | 4+ |
| 7 | Ambient SFX | 4+ |
| 8 | SFX Set | 4+ |
| 9 | In-game Music (eg. Zora band practice) | 4+ |