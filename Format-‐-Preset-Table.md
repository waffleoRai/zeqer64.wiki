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
| 0x04 | u16 | 2 | Flags | Preset flags. Includes type of preset. See below for flag definitions. |

### Standard Instrument
### Single Drum
### Percussion Set

## Flags & Enums
### Preset Common Flags