# Zeqer Wave Sample
Storage format for wave samples. Called "Ultra Wave" and tagged "UWAV" as a nod to later Nintendo system file formats. Purpose is to combine wave audio data with metadata and ADPCM table into a single file for ease of use.

**Byte Order:** Big-Endian

**Current Version:** 1.1 (As of 2023/07/20)

## File Format
The "Ultra" file formats used in Zeqer64 are designed to resemble the RIFF block style SDK formats used by later Nintendo systems such as the Wii, DS, 3DS, and Wii U. For systems with the memory to spare such as a modern PC, this allows for easier loading and replacement of individual chunks.

These specifications only refer to Ultra formats as used in Zeqer64. It is highly likely others in the community have had the same cute idea and may have alternate formats and specifications designed for their tools.

### Header
Header Size: `0x10`
| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[4] | 4 | Magic Number | Identifier ("UWAV") |
| 0x04 | u16 | 2 | Byte Order Mark | Should always be `0xFEFF` to mark Big-Endian |
| 0x06 | s8 | 1 | Major Version | File format version (major) |
| 0x07 | s8 | 1 | Minor Version | File format version (minor) |
| 0x08 | u32 | 4 | File Size | Total file size including full header |
| 0x0C | u16 | 2 | Header Size | Full header size. Should always be `0x10`. |
| 0x0E | u16 | 2 | Chunk Count | Total number of chunks after header |

###META Chunk
This chunk describes the metadata attached to the sample. It is technically optional as the fields may be recalculated or set to default values, but there's really no reason to not include it, especially since the codec is specified here.

| Offset | Type | Size | Field Name | Description | Version |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[4] | 4 | Chunk ID | Identifier ("META") |
| 0x04 | u32 | 4 | Chunk Data Size | Size of data, in bytes, of the full chunk *after* this field. |
| 0x08 | u32 | 4 | Sample GUID | Optional, set to 0 if unused. |
| 0x0C | s8 | 1 | Medium | System enum - specifies how wave data is stored for playback on N64. |
| 0x0D | s8 | 1 | Codec | Enum specifying codec used for audio data contained in this file. See below for values.  |
| 0x0E | u16 | 2 | (Reserved) | Padding  | 1.1+ |
| 0x10 | u32 | 4 | Base Sample Rate | Integer value in hz. Estimated from tuning value in soundfonts. |
