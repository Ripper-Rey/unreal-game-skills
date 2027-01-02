---
name: game-interface
description: Use when working on button hints, subtitles, menus, settings, controller support, saving and loading, checkpoints, text size, colour blindness, comfort settings or anything the player reads or presses in a game.
---

# What the player reads and presses

New feature? Read `game-design-guide` first. Camera comfort: `game-camera`. Volume: `game-sound`.

## Screen in a story game
Show as little as possible, as late as possible, and take it away again. For each element answer: when does it appear, when does it go, what happens if the player does not react?

## Button hints
- Appear when the action is possible, go at once when it is not.
- Show the right symbol for the device in use and change when the player picks up another one. Read the key from the input settings, never write it into the text.
- Next to the thing, but never over a face or the threat. Move below heads automatically and test it.
- After the player has done it three times, show it later or smaller.
- A hint in slow motion counts in real seconds.

## Subtitles
| What | Value to start with |
|---|---|
| Lines | 2 at most |
| Length | about 40 characters per line |
| Time | at least 1 s, about 15 characters per second |
| Size | can be read from the sofa: about 1/20 to 1/25 of the screen height, adjustable |
| Background | dark, see-through box or strong outline |
| Speaker | name when several talk or nobody is in view |
| Sounds | in brackets when they matter: (branches crack behind you) |

Every line needs a subtitle, and every subtitle that should be heard needs a voice. Test both lists against each other automatically.

## Readable for everybody
- Contrast of text to background at least 4.5 to 1.
- Never by colour alone: add shape, place or text.
- Holding or quickly tapping a button can be changed to one press.
- All buttons can be changed; find double use and offer to swap.
- Less camera movement, less flashing, adjustable text size, subtitles on from the first start.
- At most 3 strong flashes in one second anywhere.
- Ask for the important ones before the first scene.

## Menus
- Everything works with controller, mouse and keyboard. Something is always selected.
- Back always goes one step back. After closing, the old selection is there again.
- Settings act at once, with a way back. Screen settings return by themselves after 10 to 15 s if nobody confirms.
- "New game" asks before it replaces progress. The harmless answer is selected.
- Pause really stops time, sound, rumble and timers.
- Keep important things within the inner 90 % of the screen.

## Input feels good
- React in the same frame, even if only with a small movement or sound.
- Remember a press for about 0.1 to 0.15 s, so a slightly early press counts.
- Allow a jump for about 0.1 s after leaving the edge.
- Stick: dead zone of about 0.15 to 0.25, measured as a circle, and the rest spread over the full range.
- Put the meaning into actions (jump, grab), not buttons. In Unreal: Enhanced Input with one mapping context per situation; remove the old one when the situation ends.

## Saving
**Save state, not objects:** place in the story, place in the world, what has been done, settings separately.

1. Save at calm moments. Never during a fall, a fight or a cutscene.
2. Give every save a version number. Loading an old version fills in missing values.
3. Write to a new file first, then swap. Keep the last good one.
4. Save in the background (`AsyncSaveGameToSlot`) and show a small sign.
5. After loading, check: does the player stand on the ground, is nobody in the way, are story conditions complete?
6. Refer to things by a fixed name of your own, not by an object name that can change.

A scene that waits for something (a line, an arrival, an animation) needs a time limit and a way on. Otherwise one lost event stops the whole story.

## Faults
| You see | Cause | Repair |
|---|---|---|
| Controller loses the menu | Nothing selected after a change | Set selection on every opening |
| Hint for the wrong device | Device read only at the start | Listen for changes |
| Button does nothing after a scene | Mapping context missing or doubled | One owner who adds and removes |
| Press counts twice | Menu and game both read it | Menu takes the input |
| Save broken after an update | No version | Version and defaults |
| Story stands still | Waiting without a limit | Time limit, log entry |

## Check
Play one scene only with the controller, one only with the keyboard, one without sound, one in grey. Load a save from every checkpoint. Press skip and pause at ten random moments. Text at the largest size in the longest language.
