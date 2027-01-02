---
name: game-faces
description: Use when working on faces in a game - emotions, eyes, blinking, gaze, lip movement, smiles, crying, hair near the face, stiff or dead-looking people, people staring into nothing, or lighting a face in Unreal Engine.
---

# Living faces

New feature? Read `game-design-guide` first. Camera on a face: `game-camera`, `game-directing`. Skin material: `game-surface`. Order and choice of lines: `game-conversations`.

## Order of what people notice
1. Eyes: where they look, and whether they live
2. Timing of changes
3. Mouth during speech
4. Brows
5. Skin and hair

Work in this order. Better skin does not repair dead eyes.

## Eyes
| What | Values to start from |
|---|---|
| Blink | every 2 to 6 s, irregular; closing about 0.1 s, opening about 0.2 s |
| Eye jump | 0.03 to 0.08 s, then still; never a slow slide, except when following something |
| Time on one point | 0.3 to 3 s |
| Eyes alone | up to about 15 to 20 degrees, then the head joins |
| Head follows | starts 0.05 to 0.2 s after the eyes |
| Talking | the listener looks at the speaker more than the speaker at the listener |

- Lids follow the eye: looking down lowers the upper lid. Without this, white shows above the iris and the person looks shocked.
- White under the iris means the head should have moved up instead of the eyes.
- Look from eye to eye to mouth, not at one fixed point between the eyes.
- Blink at a thought, at a turn of the head, at the end of a sentence. Few blinks: tense. Many: nervous.
- Both eyes meet at the thing. For near things they turn inward.
- Put a small bright reflection in the eyes. Without one they look dead, which can also be used on purpose.

Look targets have an order: what the scene demands, then a speaker, then something that moves, then idle glances. If a target is gone, go back to idle. Never keep looking at an empty place.

## Feelings
A feeling is a change, not a mask.
- **Onset:** surprise 0.1 to 0.2 s, anger 0.3 to 0.5 s, sadness 1 to 3 s.
- **Hold** is never still: small changes, breath, blink.
- **Fade** slower than the onset.
- Left and right differ slightly in time and strength.
- Brow first, then eyes, then mouth reads natural for many feelings.
- Show the attempt to hide it. Somebody who tries not to cry is stronger than tears.

| Feeling | Signs |
|---|---|
| Real smile | Cheeks rise, outer eye corners wrinkle, lower lid lifts |
| Polite smile | Mouth only, ends too suddenly |
| Uneasy smile | Mouth smiles, eyes stay still and open, it lasts too long |
| Fear | Brows up and together, upper lids high, lips pulled sideways |
| Anger | Brows down and together, lids tense, lips pressed or square |
| Sadness | Inner brows up, lids heavy, corners of the mouth down |
| Disgust | Nose wrinkled, upper lip up |
| Tired | Lids low, slow blinks, little change |

Strong faces need small steps: try 40 % first. Game faces are usually overdone.

## A person who listens
Listening is work, not waiting. Small answers to the words: a brow, a short nod, lips that open and close again, a swallow, a breath that stops. They come 0.2 to 0.6 s after the word that touches the person.

**Sad while listening, ten seconds** (everything at 30 to 50 % strength):

| Second | What happens |
|---|---|
| 0 to 2 | Looks at the speaker, blinks once |
| 2 | The word that hurts: blinking stops, breath stops |
| 2.5 to 4 | Inner brows rise slowly, lids get heavier |
| 4 | Eyes drop first, then the head by 5 to 10 degrees, shoulders sink a little |
| 5 to 7 | Swallow, lips pressed together, one slow blink |
| 7.5 | Breath comes back, deeper |
| 8 to 10 | Looks up again, only for a moment, then past the speaker |

Looking away is part of sadness, so here it wins over the rule that listeners watch the speaker.

## Where to build it in Unreal
- **One scene:** Sequencer with the face control rig. Animate eyes and brows on their own track, so speech does not overwrite them.
- **Everyday life in play:** curves in the animation blueprint for blink, gaze and small feelings, added over the body animation.
- **Speech from a recording:** create the animation from the sound, then correct M, B, P and the eyes by hand.
- Face shapes have names that depend on the character. List the curves of your own face first; do not guess them. In the common 52-shape naming, sadness uses `browInnerUp`, `mouthFrownLeft`, `mouthFrownRight`, and a real smile `mouthSmile...` together with `cheekSquint...`.
- If nothing moves, check in this order: does the curve arrive at the face mesh, does another layer overwrite it, is the face at a far level of detail?

## Speech
- Lips must close for M, B and P. This is the one mistake everybody sees. F and V: lower lip to upper teeth.
- The mouth starts up to 0.1 s before the sound.
- Do not open for every letter. Follow the syllables, strong ones more.
- Jaw and lips are separate. Quiet speech moves lips, shouting moves the jaw.
- Breathe in before a long line.
- The body speaks too: head nods on stressed words, hands a little before them.
- The voice belongs to one person or device. Check that nobody else's mouth moves with it.

## Light on a face
One main light from the side and a little above, weak fill, light in the eyes. From below: threat or camp fire. Hard side light changes an expression: brows turn grey, a small smile turns into a grin. Judge every expression in the light of its scene.

## Hair and forehead
- The hairline needs short fine hairs and slight see-through, never a hard edge.
- After any change to hair look from the front, side, back, above and in wind.
- Keep hair out of the eyes at the strongest expression and the fastest turn.

## Keep the person
Once a face is accepted, freeze it: save pictures from fixed angles under fixed light and compare after every change. Ask for consent before you use a real person's face or voice.

## Faults
| You see | Cause | Repair |
|---|---|---|
| Doll | No eye jumps, no blinking | Eyes first |
| Everybody stares | Same target, same time | Different start, glances away |
| Cross-eyed or through people | Target at the wrong distance | Target on the eyes of the other |
| Mouth looks pasted on | Teeth as bright as outside, no shadow behind the lips | Darken the inner mouth, keep a soft shadow on the teeth |
| Mouth moves without sense | Loudness drives only the jaw | Lip closing and shapes by sound |
| Cheeks break in a smile | Shape made without the eyes | Combine cheek and lid |

## Check
Close picture at start, peak and end of each feeling. Cover the mouth: do the eyes still say it? Play the speech without sound: can you see the M, B and P? Show two people the face without the story and ask what the person feels.
