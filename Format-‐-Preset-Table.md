# Zeqer Preset Table
The preset table stores presets. This may include presets with or without all of the instrument articulation data.

**Byte Order:** Big-Endian

**Current Version:** 6 (As of 2023/07/16)

## File Format
### Header
Header Size: `0x18`
| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[8] | 8 | Magic Number | Identifier ("zeqrINSt") |
| 0x08 | u16 | 2 | Flags | (Reserved) |
| 0x0A | s16 | 2 | Version | File version stored as a short. |
| 0x0C | s32 | 4 | Envelope Count | Number of envelopes in envelope table. |
| 0x10 | s32 | 4 | Entry Count | Number of preset entries in the table. |
| 0x14 | u32 | 4 | Entry Block Offset | Offset to start of preset entries (relative to start of entire file) |

### Envelope Table

The envelope table is comprised of all envelope records stored serially. There is no offset table into the records; it was designed to be read all at once and indexed in memory.

| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | s16 | 2 | Size | Size of the following envelope, in bytes. |
| 0x02 | s16[n][2] | Var | Data | Envelope data (Envelopes consist of events comprised of pairs of shorts). |

## Entry Format

There are different types of presets that can be stored in an entry. All preset entries have a small common block at their start and a common block at the end with all of the string metadata. The middle block stores articulation data, if present. This varies depending upon the preset type.

### Common
| Offset | Type | Size | Field Name | Description | Versions |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | u32 | 4 | UID | Preset instance ID. Should be unique for all presets.* |
| 0x04 | u32 | 4 | Flags | Preset flags. Includes type of preset. See below for flag definitions. |
| 0x08 | blob | Var | Articulation Data | Instrument type specific articulation data, if present. |
| Var | VLS 2x2 | Var | Name | Name of sample (UTF8). |
| Var | VLS 2x2 | Var | Enum Stem | String to be used as basis for macro name in decomp build compatible output (ASCII). | 6+ |
| Var | VLS 2x2 | Var | Tag String | Semicolon delimited list of tags stored as single string (UTF8). | 2+ |

\* UIDs of `0x00000000` (0) and `0xFFFFFFFF` (-1 signed) denote an empty UID field. This applies to both preset UIDs and sample wave UID links.

### Standard Instrument
Record format mimics the canonical struct used in the ROM tables. The size off this record is always `0x20`, unless a version of the preset table that stores the enum stem in the articulation block is in use.

| Offset | Type | Size | Field Name | Description | Versions |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | u8 | 1 | (Reserved) | (Reserved) Padding to mimic canonical struct. |
| 0x01 | s8 | 1 | Key Range Low | Top note of the low region. 0 if low region not in use. |
| 0x02 | s8 | 1 | Key Range High | Bottom note of the high region. 127 if high region not in use. |
| 0x03 | u8 | 1 | Release | Release time scaler. Higher value means shorter release, generally. See Envelopes page for more. |
| 0x04 | u16 | 2 | (Reserved) | (Reserved) Canonical struct has 4 bytes for env offset. Not needed here. |
| 0x06 | s16 | 2 | Envelope Index | Index of envelope in above envelope table. -1 means broken link. |
| 0x08 | u32 | 4 | Low Wave UID | UID of sample for low region, or 0 if not in use. |
| 0x0C | f32 | 4 | Low Region Tune | Float describing tuning to use for low region sample. All 0 if low region not in use. |
| 0x10 | u32 | 4 | Mid Wave UID | UID of sample for main region. 0 or ~0 if link broken.|
| 0x14 | f32 | 4 | Mid Region Tune | Float describing tuning to use for main region sample. |
| 0x18 | u32 | 4 | High Wave UID | UID of sample for high region, or 0 if not in use. |
| 0x1C | f32 | 4 | High Region Tune | Float describing tuning to use for high region sample. All 0 if high region not in use. |
| 0x20 | VLS 2x2 | Var | Enum Stem | (Moved to common, but can be found here in older versions) | 3 - 5 |

### Single Drum
Single drums generally cannot be used as-is directly in the game engine as they must be assigned to some subset of the 64 percussion slots. However, storing drum presets is useful for making custom fonts and drumsets.

| Offset | Type | Size | Field Name | Description | Versions |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | u8 | 1 | Release | Release time scaler. Higher value means shorter release, generally. See Envelopes page for more. |
| 0x01 | s8 | 1 | Pan | Pan for drum to apply to region where this drum is assigned. |
| 0x02 | s16 | 2 | Envelope Index | Index of envelope in above envelope table. -1 means broken link. |
| 0x04 | u32 | 4 | Sample UID | UID of sample for drum. 0 or ~0 if link broken.|
| 0x08 | s8 | 1 | Unity Key | Unity key for tuning of this drum region. |
| 0x09 | s8 | 1 | Fine Tune | Fine tune (in cents) for tuning of this drum region. |
| 0x0A | VLS 2x2 | Var | Enum Stem | (Moved to common, but can be found here in older versions) | 5 Only |

### Percussion Set
The percussion set is stored in regions. This block also has its own string table so that each region can be given its own name and enum stem.

| Offset | Type | Size | Field Name | Description | Versions |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | s8 | 1 | Region Count | Number of region records |
| 0x01 | u8[3] | 3 | (Reserved) | Padding |
| 0x04 | RegionEntry[n] | 12n | Region Data | Table of region records. |
| Var | s32 | 4 | String Table Size | Size of the following string table, in bytes. | 4+ |

Region Entry Format:
| Offset | Type | Size | Field Name | Description | Versions |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | u8 | 1 | Release | Release time scaler. Higher value means shorter release, generally. See Envelopes page for more. |
| 0x01 | s8 | 1 | Pan | Pan for drum to apply to region where this drum is assigned. |
| 0x02 | s16 | 2 | Envelope Index | Index of envelope in above envelope table. -1 means broken link. |
| 0x04 | u32 | 4 | Sample UID | UID of sample for drum. 0 or ~0 if link broken.|
| 0x08 | s8 | 1 | Unity Key | Unity key for tuning of this drum region. | 4+ |
| 0x09 | s8 | 1 | Fine Tune | Fine tune (in cents) for tuning of this drum region. | 4+ |
| 0x0A | s8 | 1 | Min Note | Bottom note of region (MIDI, not perc slot). | 4+ |
| 0x0B | s8 | 1 | Max Note | Top note of region (MIDI, not perc slot). | 4+ |

String Table Entry Format:
| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Var | VLS 2x2 | Var | Enum Stem | String to be used as basis for macro name in decomp build compatible output (ASCII). |
| Var | VLS 2x2 | Var | Name Stem | Name stem for region (UTF8). |

## Flags & Enums
### Preset Common Flags
| Bit(s) | Field Name |
| ----- | ----- |
| 0 - 1 | Instrument Type Enum (See below) |
| 2 - 30 | (Reserved) |
| 31 | Has articulation data. If this flag is unset, there is no articulation block, and the preset is a "dummy preset". |

### Instrument Types
| Value | Type |
| ----- | ----- |
| 0 | Standard Instrument |
| 1 | Percussion Set |
| 2 | SFX Set (Not in use) |
| 3 | Single Drum |