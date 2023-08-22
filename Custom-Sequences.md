# Overview
# Import
# Safety Checks
Theoretically, our modern tools can import just about any properly formatted MML script or MIDI and convert/assemble it to a valid Nintendo 64 sound sequence. *However* whether it will actually play back in game (especially on original hardware), crash it, or brick your console entirely (?) is a completely different matter.

Remember that the Nintendo 64 has 4MB of RDRAM *total*. This is expanded to a whopping 8MB with the memory pak, but presence of the memory pak does not help a game that was not compiled to utilize it (I believe most versions of Ocarina of Time are restricted to 4MB regardless of whether you have extra memory). 

I will attempt to implement as many of these safety checks into Zeqer64 as I can, but it's good to go over them. If you want to write/import music into a Nintendo 64 game, you need to understand the limitations of the target audio engine. It sucks to write a jamming intricate arrangement only to realize it's got way too much going on for a machine from the mid 90's to handle.

## Tempo & Note Speed
As with graphics, audio has a target update interval. So while a game from this era may try to render 20-30 fps, it will also be trying to render blocks of audio samples for analog output at some target rate.

In Ocarina of Time, the audio update frequency is **180Hz for NTSC** (3 per vsync) and **200Hz for PAL** (4 per vsync) for an output sample rate of 32kHz. There is a configuration where the sample rate drops to 22050Hz, but I am not sure when this is used and if it affects update frequency.

Although the sequence resolution appears to be fixed at 48 tpqn (ticks per quarter note), the playback tempo is of course variable. So, tick length is entirely dependent upon the current playback state. Of course, the audio engine cannot update on the tick interval of every active sequence player, so it just calculates ticks passed at each update and determines whether it should advance a tick or not. At most musical tempos, ticks will be less frequent than updates (at 120 bpm w/ 48 tpqn, you get a tick rate of 96Hz). Thus I am not sure if the engine starts bugging out when the tick rate is *faster* than the audio update rate (ie. may need to advance more than 1 tick per update). 

The tempo in bpm that would yield a tick rate 180Hz is 225. 


## Voice Limits

## Size Limits