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
| Offset | Type | Size | Field Name | Description | Versions |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[4] | 4 | Magic Number | Chunk Identifier ("ENVL") |
| 0x04 | u32 | 4 | Chunk Size | Size of chunk in bytes, after this field. |
| 0x08 | s16 | 2 | Envelope Count | Number of envelope entries in chunk. |
| 0x0A | s16[n] | 2n | Envelope Offset Table | Offset of envelope at each index relative to start of chunk (from "ENVL) |
| VAR | s16[n][m][2] | VAR | Envelope Data | Envelope data (see envelope page for how to read envelopes) |
| VAR | u8[] | 4 - (4 % size) | (Padding) | Padding to multiple of 4 bytes. | 2.2+ |
