---
name: game-directing
description: Use when planning, building or reviewing a cutscene, reveal, chase, scare, fall or emotional moment in a game - shot length, camera height, cuts, focus pulls, silhouettes, faces, reaction shots, stillness afterwards, skipping - or when learning from a film or trailer as a reference.
---

# Directing scenes

New feature? Read `game-design-guide` first. How the camera rig works: `game-camera`. Silence and sound before a scare: `game-sound`. Fights and slow motion: `game-fight-scenes`. Faces: `game-faces`.

## Before anything is built
Fill in one row per moment. A row with an empty field is not ready.

**Feeling | Whose moment (one person) | What is shown first | Light behind whom | Shot, height, length | What stays hidden | Stillness after, in seconds**

## Rules that carry most scenes
1. **Effect before cause.** Shadow, dust, birds, a face that sees it. Then a part. The whole comes last, once and short, or never.
2. **One person's moment.** That face gets the longest shot. Take turns between the face and what it looks at.
3. **Eyes on the thing, not on the lens.** Put the camera beside the line between the two and stay on one side of it.
4. **Hold, burst, hold.** See the table of lengths.
5. **One strong light behind the threat.** People read the outline first.
6. **Size needs somebody small** in the same picture, a camera below the knee and slow movement.
7. **A hand, a foot, an eye** just before the contact, once or twice.
8. **The camera moves for a reason:** slowly closer for dread, still for grief, shake only at a contact.
9. **Focus says whom to look at.** One pull per moment, 0.4 to 1.2 s.
10. **Save the closest face.** Nothing before the peak comes as close.
11. **Ration the monster.** Outline, hand, breath, mouth. The eyes once, short.
12. **One everyday picture before every scare:** food, a joke, a shared blanket. We fear for people we have eaten with.

## Lengths to start from
| Moment | Seconds per shot |
|---|---|
| Arriving somewhere | 4 to 10 |
| Talk | 3 to 8, longer as it gets more honest |
| Dread | 2 to 6 |
| Peak of a fight or chase | 0.2 to 0.6, for 8 s at most |
| After the peak | one shot of 5 or more |
| Grief, farewell | 8 to 20, no cut |

Speed alone is not excitement. If every shot is short, nothing is.

## Example: monster in a cave, 30 seconds
| Seconds | Picture | Light | Sound |
|---|---|---|---|
| 0 to 5 | Two people share water. Wide, eye height | Lamp between them | Drips, quiet talk |
| 5 to 9 | One of them stops. Face, half close | Lamp from the side | Drips stop |
| 9 to 14 | What they see: dark passage, nothing moves | Weak light from a shaft far behind | Almost silence |
| 14 to 17 | Dust falls from the roof into the lamp light | Lamp | One deep scrape |
| 17 to 20 | The other face sees it first. Closest shot so far | Lamp flickers | Breath |
| 20 to 23 | Outline fills the passage. Camera at knee height | Shaft behind it | Breath answers |
| 23 to 25 | Claw, lamp falls, run: three short shots | Lamp rolls | Crash, scream |
| 25 to 30 | Dark. The lamp on the ground, nobody there | Lamp only | One drip |

Less time? Drop the dust, then the first face. Never drop the everyday picture or the stillness at the end.

**Light in a cave needs a source:** a hole in the roof, a lamp or torch on the ground behind the threat, wet walls that mirror it, daylight at a far exit.

## Height and size
| Camera | Says |
|---|---|
| Below the knee, looking up | It is stronger than you |
| Eye height | You are with this person |
| High, looking down | Small, lost, watched |
| Wide, person tiny | Alone |
| Through leaves or a door gap | Somebody is watching |
| Through the person's eyes, out of focus | Waking, hurt, afraid |

## Scenes the player controls
- Keep the stick with the player wherever a film would cut away, for example looking back in a chase.
- Lead the eye with light, movement, sound and the faces of others before you take the camera away.
- Give control back with the camera behind the person, in the direction they face.
- Button hints never lie on a face.
- Every cutscene can be skipped, and skipping leaves the world in the right state: places, doors, light, sound, controls and time (see `game-fight-scenes`).

## Learn from a reference
1. Lay the whole video out as small stills first. Find the moments.
2. For one moment write down each shot: length, height, size of the face, light, what moves.
3. Ask why it is felt. Write that as one sentence.
4. Use the reason, not the picture. Copy no design, logo or music.
5. Note how you measured. A still every two seconds cannot tell you the length of a half-second shot.

## Faults
| You feel | Cause | Repair |
|---|---|---|
| Nothing, although much happens | Nobody's face | Add a reaction shot after each event |
| Confusion | Line crossed, place not shown | One wide shot first |
| The monster is not scary | Shown whole, bright and early | Hide, backlight, shorten |
| The scene feels like a game cutscene | Same size and length for every shot | Change both |
| Sad scene feels rushed | Cut right after the last word | Hold 3 to 10 s |
| People look into nothing | Look target missing | See `game-faces` |

## Check
- List of all shots: longest, shortest, longest stretch of quick cuts, seconds of stillness after the peak.
- Without sound: can somebody tell who is afraid of what?
- A strip with start, middle and end of each shot.
- Less camera movement chosen in the settings: no shake, no push-in, scene still works.
- Frame time during blurred background and close faces, which are usually the slowest shots.
