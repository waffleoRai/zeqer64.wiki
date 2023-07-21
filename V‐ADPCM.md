# Overview
V-ADPCM is the codec used in the N64 SDK (and thus many in-house N64 games) for audio data storage. Audio samples are stored compressed on the ROM (headerless, in the case of Zelda 64 at least) and decompressed (I believe with the help of the RSP) at runtime as they are used. This greatly saves both ROM space and RAM over the standard 16-bit PCM (a little under 1:4 or 1:8 compression ratio), which is pretty important for a machine with 4MB of memory (or 8MB if you have one of them fancy expansion paks).

## What is ADPCM?

## How does V-ADPCM work?

# Technical Info

## Data Format

## ADPCM Table Format

## Decoding Process