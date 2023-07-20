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

### META Chunk
This chunk describes the metadata attached to the sample. It is technically optional as the fields may be recalculated or set to default values, but there's really no reason to not include it, especially since the codec is specified here.

Channel count is not specified because UWAVs are always mono.

| Offset | Type | Size | Field Name | Description | Version |
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[4] | 4 | Chunk ID | Identifier ("META") |
| 0x04 | u32 | 4 | Chunk Data Size | Size of data, in bytes, of the full chunk *after* this field. |
| 0x08 | u32 | 4 | Sample GUID | Optional, set to 0 if unused. |
| 0x0C | s8 | 1 | Medium | System enum - specifies how wave data is stored for playback on N64. |
| 0x0D | s8 | 1 | Codec | Enum specifying codec used for audio data contained in this file. See below for values.  |
| 0x0E | u16 | 2 | (Reserved) | Padding  | 1.1+ |
| 0x10 | u32 | 4 | Base Sample Rate | Integer value in hz. Estimated from tuning value in soundfonts. |
| 0x14 | u32 | 4 | Audio Data Size | Size in bytes of raw audio data. This is without any padding added to the end of the DATA chunk. |
| 0x18 | s32 | 4 | Frame Count | Number of audio frames in audio data. |

### ADPC Chunk
This chunk contains the ADPCM table, if required. An ADPCM table is required for ADP9 and ADP5 codecs. To understand the table layout and meaning, see the V-ADPCM page.

| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[4] | 4 | Chunk ID | Identifier ("ADPC") |
| 0x04 | u32 | 4 | Chunk Data Size | Size of data, in bytes, of the full chunk *after* this field. |
| 0x08 | s32 | 4 | Order | Order of ADPCM table (ie. how many frames back needed to derive uncompressed value) |
| 0x0C | s32 | 4 | Predictor Count | Number of predictor tables present |
| 0x10 | s16[P][O][8] | O * P * 8 | Coefficient Table | Each "predictor table" can be thought of as a s16 table with order columns and 8 rows. |

### LOOP Chunk
This chunk contains the loop information in the same order as the N64 native structure. If this chunk is absent, assume the sample is a one-shot.

| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[4] | 4 | Chunk ID | Identifier ("LOOP") |
| 0x04 | u32 | 4 | Chunk Data Size | Size of data, in bytes, of the full chunk *after* this field. |
| 0x08 | s32 | 4 | Loop Start | Frame index of loop start. |
| 0x0C | s32 | 4 | Loop End | Frame index of loop start. |
| 0x10 | s32 | 4 | Loop Count | Number of times loop should be played. -1 if infinite. 0 if one-shot. |
| 0x14 | s32 | 4 | (Padding) | Alignment padding, or unknown. |
| 0x18 | s16[16] | 32 | Loop State | PCM values of the 16 samples preceding loop point. Not present if one-shot. |

### DATA Chunk
This chunk contains the audio data encoded however was specified in the META chunk, or 16-bit PCM default.

| Offset | Type | Size | Field Name | Description |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 0x00 | char[4] | 4 | Chunk ID | Identifier ("DATA") |
| 0x04 | u32 | 4 | Chunk Data Size | Size of data, in bytes, of the full chunk *after* this field. |
| 0x08 | blob | Var | Audio Data | Audio data, padded to four bytes. |

## Enum Values
### Codecs
On ROMs, ADP9 is predominately used while some smaller samples, usually SFX, are encoded with ADP5. No samples on ROM are stored as PCM, though the engine does appear to have code for handling it.

| Value | ID | Description |
| ----------- | ----------- | ----------- |
| 0 | ADP9 | 4-bit ADPCM in 9-byte blocks containing 16 samples. |
| 1 | PCM8 | 8-bit signed PCM |
| 2 | MPCM | In-memory signed 16-bit PCM |
| 3 | ADP5 | 2-bit ADPCM in 5-byte blocks containing 16 samples. |
| 4 | RVRB | 16-bit signed PCM, reverb |
| 5 | PCMS | 16-bit signed PCM |