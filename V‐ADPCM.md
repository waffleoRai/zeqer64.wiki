# Overview
V-ADPCM is the codec used in the N64 SDK (and thus many in-house N64 games) for audio data storage. Audio samples are stored compressed on the ROM (headerless, in the case of Zelda 64 at least) and decompressed (I believe with the help of the RSP) at runtime as they are used. This greatly saves both ROM space and RAM over the standard 16-bit PCM (a little under 1:4 or 1:8 compression ratio), which is pretty important for a machine with 4MB of memory (or 8MB if you have one of them fancy expansion paks).

This page will go over both the general logic of V-ADPCM and how to decode it. (Encoding ADPCM, at least generating a table, is a bit of a pain so I won't cover it for now).

## What is ADPCM?
ADPCM is the acronym for "Adaptive Differential Pulse Code Modulation". It's kind of intimidatingly technical sounding if you are not familiar with digital audio stuff or signal processing, but basically it's just a way to compress Pulse Code Modulation (PCM) audio data (which is usually just the default encoding - each value represents a sound level so to speak at some constant point in time) by storing the something resembling the difference between samples instead of the full sample values.

ADPCM compression encodings are very lossy.

## How does V-ADPCM work?

# Technical Info

## Data Format

## ADPCM Table Format

## Decoding Process