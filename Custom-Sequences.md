# Overview

# Import

## Medium

## Cache Policy

Soundfont and sequence data need to be loaded into memory for use. Loaded samples, soundfonts, and sequences are cached under one of three categories (from longest to shortest longevity): permanent, persistent, or temporary. The permanent cache is mostly for sound effects - audio that is used so frequently that it makes no sense to constantly be loading and unloading it. The temporary cache is short-term, used mostly for audio needed in that immediate scene (including BGM). The persistent cache is presumably for audio that is meant to persist between scenes, but isn't so frequently used that it needs to be kept in permanent cache.

General rules of thumb for sequences:
* BGM is almost always temporary (the only exception I see on a quick scan is Kaepora Gaebora's Theme, which is persistent. I think there's a joke there, but I cannot fathom what it would be.)
* Ocarina songs are usually persistent
* Fanfares are usually persistent, though some lesser used or larger ones are temporary
* Primary SFX program is permanent
* Cutscene SFX sequences and ambient SFX are temporary

# Safety Checks
Theoretically, our modern tools can import just about any properly formatted MML script or MIDI and convert/assemble it to a valid Nintendo 64 sound sequence. *However* whether it will actually play back in game (especially on original hardware), crash it, or brick your console entirely (?) is a completely different matter.

Remember that the Nintendo 64 has 4MB of RDRAM *total*. This is expanded to a whopping 8MB with the memory pak, but presence of the memory pak does not help a game that was not compiled to utilize it (I believe most versions of Ocarina of Time are restricted to 4MB regardless of whether you have extra memory). 

I will attempt to implement as many of these safety checks into Zeqer64 as I can, but it's good to go over them. If you want to write/import music into a Nintendo 64 game, you need to understand the limitations of the target audio engine. It sucks to write a jamming intricate arrangement only to realize it's got way too much going on for a machine from the mid 90's to handle.

## Tempo & Note Speed
As with graphics, audio has a target update interval. So while a game from this era may try to render 20-30 fps, it will also be trying to render blocks of audio samples for analog output at some target rate.

In Ocarina of Time, the audio update frequency is **180Hz for NTSC** (3 per vsync) and **200Hz for PAL** (4 per vsync) for an output sample rate of 32kHz. There is a configuration where the sample rate drops to 22050Hz, but I am not sure when this is used and if it affects update frequency.

Although the sequence resolution appears to be fixed at 48 tpqn (ticks per quarter note), the playback tempo is of course variable. So, tick length is entirely dependent upon the current playback state. Of course, the audio engine cannot update on the tick interval of every active sequence player, so it just calculates ticks passed at each update and determines whether it should advance a tick or not. At most musical tempos, ticks will be less frequent than updates (at 120 bpm w/ 48 tpqn, you get a tick rate of 96Hz). Thus I am not sure if the engine starts bugging out when the tick rate is *faster* than the audio update rate (ie. may need to advance more than 1 tick per update). 

The tempo in bpm that would yield a tick rate of 180Hz is 225. Though the parameter for the tempo command can go up to 255 bpm (being an unsigned byte), I would strongly advise not exceeding 225 to maintain compatibility with both NTSC and PAL (unless you are testing).

(However if you have tried it and gotten it to work okay, please let me know and I will update this section!)

I have also had issues with rapid note playback within a single layer. Notes were 12 ticks per (string of 16th notes) at around 150 bpm. Sequence played fine in overworld, but opening the menu crashed the game. I still have not figured out why, but my best guess is that it has to do with the change in graphics frame rate between the menu and game.

**TLDR**
* Do not exceed 225 bpm in tempo for a sequence
* Be careful with rapid notes

## Voice Limits

Most digital synthesizers have a limit on the number of "voices" (simultaneous notes, audio streams) that can be active at a time. The PlayStation 1 SPU for example has 24 hardware voices. The Nintendo 64, however, does not have an SPU. It can utilize its RSP for audio signal processing, but the audio work area, heap, output buffer, and voice channels are all defined by software and chunked out of general use RDRAM. 

Fortunately, and also unfortunately, this means that the number of total voices available for audio playback is variable depending upon the `AudioSpec` settings last used to refresh the audio heap. There is a default setting, but I think scenes can set their own set of specs - meaning that some areas of the game have more audio resources than others.

Ocarina of Time allocates 16 - 28 total voices (most often 24). You could, of course, customize this for a recomp to create spec sets with more voices available. Again however, remember that memory is very tight. In spec sets where 28 voices are allocated, only 3 sequence players are available instead of the usual 4. 

So, you need to make sure that your custom sequence does not have too many voices active simultaneously across all channels. Remember that some voices should stay free for SFX and ambient sounds too (though I believe if the audio engine runs out of voices, it will just mute lower priority layers until it has voice slots available again). My attempts at voice tracking have indicated that 18 is the highest number of voices an overworld BGM sequence has is 18 in Majora's Mask and 17 in Ocarina of Time. Shoot for that as your maximum.

Also keep track of how many simultaneous notes are playing on a channel. A channel has up to 4 layers (ie. voices)(see `SequenceChannel.layers`). Oddly, there are sequences (even in OoT) that use layers with indices of 4+ and the MML appears to accommodate up to 8 per channel. I am not sure how these fifth through eighth layers are stored or used during playback as the struct only has space for 4 layer pointers? 

In any case, it's probably a good idea to not use more than 4 layers per channel unless you know what you are doing.

**TLDR**
* Don't use more than about 17 simultaneous voices at any time across the entire sequence
* Don't use more than 4 simultaneous voices per channel

## Size Limits

Audio spec settings (which may be scene dependent) determine the size of the temporary and persistent caches. The size of the permanent cache is hardcoded to the size of the sound effects files it wants to load (see `session_config.c`).

Obviously, you need to make sure that your sequences and fonts *fit* into their target cache. For the majority of configurations, the size of the caches is as follows:

```
Soundfont (Persistent): ~3kb
Soundfont (Temporary): ~10kb
Sequence (Persistent): Just under 2kb
Sequence (Temporary): ~14kb
```

Pretty much no BGM sequence is going to fit in the typical persistent cache, though some BGM soundfonts *might*. 

Because the main sound effect programs and soundfonts are in the permanent cache, you probably don't have to worry about sharing temporary cache with them. However, the program sequence and soundfont for environmental ambient sounds are loaded into temporary cache. So, if you want to use the environmental sounds program (rain, critters, thunder, etc.) or font at the same time as your BGM, you need to account for their chunky sizes too.

**TLDR**
* Don't use multiple fonts for a sequence unless for some reason you really need to.
* Keep soundfonts as small as possible so that they don't take up much memory when loaded.
* Don't let your sequence files get too large.

