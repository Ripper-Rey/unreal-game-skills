---
name: game-sound
description: Use when adding, mixing or repairing sound in an Unreal Engine game - footsteps, voices, music, weather, animals, silence, loudness, sounds that repeat, come too late, drown speech, come from the wrong place or are missing in the packaged game.
---

# Sound that tells the story

New feature? Read `game-design-guide` first. Lips and faces during speech: `game-faces`.

## Five layers
| Layer | Job |
|---|---|
| Voices | Always understood |
| Player's own body | Steps, cloth, breath: weight and closeness |
| Things that matter | Threats, doors, hits: information |
| Place | Wind, insects, water, rain: where am I |
| Music | What to feel, used sparingly |

Give each layer its own sound class or submix with its own slider. Decide for every scene which **one** layer leads. If all lead, it is noise.

## Loudness
- Volume in decibels: dB = 20 x log10(factor). Half the factor is -6 dB. To the ear, "half as loud" is about -10 dB.
- Set voices first and leave them. Then steps and place 10 to 20 dB below, then music.
- A slider should not change the factor in a straight line. Square the slider value, or set it in dB.
- Aim for one loudness over the whole game, measured in LUFS with a meter. Common aims: about -24 LUFS for computer and console, about -18 for handhelds, true peaks at or under -1 dB. The -14 of music services is not meant for games. Check what your platform asks for, and measure a recording of half an hour of play, not one sound.
- Leave room: if everything is close to the limit, a loud blow cannot be louder.

## Make way for speech
When somebody speaks, lower music by 6 to 10 dB and place sounds by 3 to 6 dB, in 0.1 to 0.3 s, and come back in 0.5 to 1.5 s. Do it with a sound mix or a submix compressor that listens to the voices. Do not write over the player's own volume settings: lower a separate stage between the music and the main output. If the music audibly breathes after each line, make the return slower or the ratio smaller.

## Steps
1. Trigger at the real contact of the foot, not by a timer. Detect it from the foot's height and speed, or a notify in the clip.
2. Choose the sound by what is under the foot: physical material from a short trace.
3. At least 5 versions per ground. Never the same twice in a row.
4. Change pitch by about 5 % and volume by 1 to 2 dB.
5. Layers: heel, sole, cloth, and things like a dragged foot.
6. Loudness follows speed and weight. Others' steps are quieter than the player's.

The same list works for hooves and paws.

## Sound in space
- Inner radius: full loudness. Then a falling curve. Large things carry further.
- Distance also takes away high tones. Far thunder rumbles, near thunder cracks.
- Sound needs about 3 s per kilometre. Delay thunder and far explosions.
- Behind a wall: quieter and duller (`bEnableOcclusion` in the attenuation settings).
- In small rooms short echo, in halls long. In a forest almost none.
- Loudspeaker, phone and mask voices come from the device, with highs and lows cut. Attach them to the device, not to a person who happens to be near.

## Silence
Before something terrible, take sounds away one after the other: birds, insects, wind. One to two seconds of near silence are stronger than any loud noise. Fade, do not cut, unless the cut is the point.

## Music that follows the game
- **Layers:** several tracks of the same length and speed start together, and you only change how loud each one is. They never drift apart if one player runs them all, for example one MetaSound.
- **Sections:** calm, danger, flight. Change on the next bar, not at once (Quartz gives the musical clock in Unreal).
- **Accent:** one short sound on top for an event.
- Drive it with one value for danger from 0 to 1 that moves slowly. Go up at 0.6 and down at 0.4, otherwise the music flickers at the border.
- Fade layers in 0.5 to 1.5 s.
- Things that must be on the beat follow the clock of the sound, never the frame time.
- After a strong scene: no music at all for a while.

## Too many at once
Use sound concurrency: a limit per kind, and a rule for which one ends (the farthest, then the oldest). Always keep voices and threats. Ten of the same crash in one frame become one loud distortion.

## Faults
| You hear | Cause | Repair |
|---|---|---|
| Machine gun steps | One sample | More versions, small changes |
| Steps swim | Timer instead of contact | Trigger on the foot |
| Crackling at loud moments | Sum is over the limit | Lower the groups, not the master at the end |
| Voice lost in rain | No ducking, same tones | Lower rain, take out some of its 1 to 4 kHz |
| Hit feels weak | Sound comes late or has silence at the start | Trim the file, play on the contact frame |
| Sound missing in the packaged game | Asset found only by name in code | Real reference, or always-cook folder |
| Line never ends, scene waits | Speaker was removed | End the line when the speaker is gone, with a time limit |
| Sound stays slow after slow motion | Pitch not reset | One owner for time, see `game-fight-scenes` |

## Repair in Unreal
**Steps like a machine gun**
1. Count how often the step is triggered. If walk and run are blended, both clips send their notify. Use `TriggerWeightThreshold` of the notify, let the blend space send only the strongest clip's notifies, or ignore a second step of the same foot within 0.15 s.
2. Random choice without repeats: a Random node with "Randomize Without Replacement" in a Sound Cue, or a shuffled array in MetaSounds.
3. Small change of pitch and volume in the same asset.

**Speech drowned**
1. Send voices, music and place sounds to three submixes.
2. Put a dynamics processor on the place submix and let it listen to the voice submix. Start: threshold -35 dB, ratio 3 to 1, attack 0.1 s, release 0.8 s. Then set it by ear.
3. Simpler: a sound mix that lowers the rain class while a line plays. End it when the line ends **or is skipped**.
4. Measure the difference between voice and rain during the quietest line. 10 dB or more is easy to understand.

## Check
- Listen on headphones, on laptop speakers and very quietly. Speech must win each time.
- Close your eyes: where are you, and where is the threat?
- Turn the sound off: subtitles and pictures must carry every vital message.
- Record the loudest minute and look at the peaks.
- Write down source and licence of every file the moment you add it.
