# Ultra Bank Files
These files store the data and metadata for soundfonts/soundbanks. UBNK files store instrument and percussion information and UWSD files store sound effects.

**Byte Order:** Big-Endian

**Current Version:** 2.3 (bubnk), 2.0 (buwsd) (As of 2023/08/05)

## File Format (bubnk)
### Header
Header Size: `0x10`
| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[4] | 4 | Magic Number | Identifier ("UBNK") |
| 0x04 | u16 | 2 | Byte-Order Mark | Should be `0xFEFF` for Big-Endian |
| 0x06 | s8 | 1 | Major Version | Major version ID of file |
| 0x07 | s8 | 1 | Minor Version | Minor version ID of file |
| 0x08 | u32 | 4 | File Size | This is the size of the total file, including the full header. |
| 0x0C | s16 | 2 | Header Size | This is the size of the full header. |
| 0x0E | s16 | 2 | Chunk Count | Number of chunks in this file, after the header. |

### META Chunk
Bank metadata.
| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[4] | 4 | Magic Number | Chunk Identifier ("META") |
| 0x04 | u32 | 4 | Chunk Size | Size of chunk in bytes, after this field. |
| 0x08 | u32 | 4 | UID | UID of soundfont/soundbank. 0 if field empty. |
| 0x0C | s8 | 1 | Medium | Default load medium. (See common enums) |
| 0x0D | s8 | 1 | Cache Policy | Default cache policy. (See common enums) |
| 0x0E | u8 | 1 | Reference Flags | Flags describing how wave references are stored. (See below) |
| 0x0F | u8 | 1 | Wave Arc Count | Number of linked wave archives. 0 if these are not noted. |
| 0x10 | s8[n] | VAR | Wave Arc Indices | Indices of linked wave archives. |
| VAR | u8[] | 4 - (4%n) | (Padding) | Padding to multiple of 4 bytes. |
| VAR | u32 | 4 | WSD Link | UID of linked WSD file. 0 if field empty. (It is usually not needed) |

### ENVL Chunk
Describes all envelopes used by this bank.
| Offset | Type | Size | Field Name | Description | Versions |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[4] | 4 | Magic Number | Chunk Identifier ("ENVL") |
| 0x04 | u32 | 4 | Chunk Size | Size of chunk in bytes, after this field. |
| 0x08 | s16 | 2 | Envelope Count | Number of envelope entries in chunk. |
| 0x0A | s16[n] | 2n | Envelope Offset Table | Offset of envelope at each index relative to start of chunk (from "ENVL") |
| VAR | s16[n][m][2] | VAR | Envelope Data | Envelope data (see envelope page for how to read envelopes) |
| VAR | u8[] | 4 - (4 % size) | (Padding) | Padding to multiple of 4 bytes. | 2.2+ |

### INST Chunk
Articulation data for standard instruments. A Z64 soundbank has 126 standard instrument slots (0 - 125).
| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[4] | 4 | Magic Number | Chunk Identifier ("INST") |
| 0x04 | u32 | 4 | Chunk Size | Size of chunk in bytes, after this field. |
| 0x08 | s32 | 4 | Instrument Count | Number of unique instruments. |
| 0x0C | u16[126] | 252 | Instrument Table | Offset table - specifies offset from chunk start ("INST") to entry for instrument assigned to that program slot. 0 denotes an empty slot. |
| 0x88 | u8[4] | 4 | (Padding) | Padding to bring table size to 256. |
| 0x8C | InstEntry[n] | 32n | Instrument Data | Array of instrument data entries. Size will be the unique instrument count. |

### Instrument Record (InstEntry)
| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | u8 | 1 | (Padding) | Padding to allow instrument record format to mimic native struct format. |
| 0x01 | s8 | 1 | Low Region Top | Highest MIDI note of the low region (exclusive), if in use. Set to 0 if no low region. |
| 0x02 | s8 | 1 | High Region Bottom | Lowest MIDI note of the high region (exclusive), if in use. Set to 127 if no high region. |
| 0x03 | u8 | 1 | Release | Index into table of release times. Generally, a higher value means a shorter release. |
| 0x04 | s32 | 4 | Envelope Index | Index in ENVL chunk of envelope used for this instrument. -1 if unset. |
| 0x08 | u32 | 4 | Low Region Wave | Reference to sample to use for low region. Set to 0 if unused. |
| 0x0C | f32 | 4 | Low Region Tune | Low region tuning (playback speed at middle C). Set to 0 if unused. |
| 0x10 | u32 | 4 | Main Region Wave | Reference to sample to use for main region.|
| 0x14 | f32 | 4 | Main Region Tune | Main region tuning (playback speed at middle C). |
| 0x18 | u32 | 4 | High Region Wave | Reference to sample to use for high region. Set to 0 if unused. |
| 0x1C | f32 | 4 | High Region Tune | High region tuning (playback speed at middle C). Set to 0 if unused. |
