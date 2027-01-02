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
| Size | at least 26 pixels high at 1080p on a television, 18 on a monitor (Xbox guideline), larger is better, up to 200 % by setting |
| Background | dark, see-through box or strong outline |
| Speaker | name when several talk or nobody is in view |
| Sounds | in brackets when they matter: (branches crack behind you) |

Every line needs a subtitle, and every subtitle that should be heard needs a voice. Test both lists against each other automatically.

## Readable for everybody
- Contrast of text to background at least 4.5 to 1.
- Never by colour alone: add shape, place or text.
- Holding or quickly tapping a button can be changed to one press.
- All buttons can be changed; find double use and offer to swap. The way back to the menu can never be unbound. Unreal binds keys by letter, not by position. W, A, S, D lie awkwardly on a French keyboard, so offer a ready Z, Q, S, D layout.
- Up and down, left and right can be inverted separately. Speed of looking and dead zone are settings.
- Less camera movement, less flashing, adjustable text size, subtitles on from the first start.
- At most 3 strong flashes in one second anywhere.
- Ask for the important ones before the first scene.

## Menus
- Everything works with controller, mouse and keyboard. Something is always selected.
- Back always goes one step back. After closing, the old selection is there again.
- Keep open screens as a stack: only the top one takes input. Separate yes/no variables for each menu break at the third one.
- A question on top must hold the selection. Otherwise the stick reaches the buttons behind it.
- Moving the mouse may change the selection but never leave nothing selected.
- The screen shows what it is told: read the value once when opening, then wait for changes instead of asking every frame.
- Settings act at once, with a way back. Screen settings return by themselves after 10 to 15 s if nobody confirms.
- "New game" asks before it replaces progress. The harmless answer is selected.
- Pause really stops time, sound, rumble and timers.
- Keep important things within the inner 90 % of the screen.

## Input feels good
- React in the same frame, even if only with a small movement or sound.
- Remember a press for about 0.1 to 0.2 s, so a slightly early press counts. Count in game time, use it once, and forget it on death, pause, cutscene and loading.
- Allow a jump for about 0.1 s after leaving the edge.
- Stick: dead zone of about 0.15 to 0.25, measured as a circle, and the rest spread over the full range.
- Put the meaning into actions (jump, grab), not buttons. In Unreal: Enhanced Input with one mapping context per situation; remove the old one when the situation ends.

## Saving
**Save state, not objects:** place in the story, place in the world, what has been done, settings separately.

1. Save at calm moments. Never during a fall, a fight or a cutscene.
2. Give every save a version number from the first day. Old ones are lifted step by step, 1 to 2, 2 to 3, and these steps are never deleted. A save from a newer game is refused with a clear message.
3. Never overwrite the only good save. With Unreal slots: write to two in turn, each with a counter, and load the newest that is complete. The automatic save never touches the player's own slots.
4. Save in the background (`AsyncSaveGameToSlot`) and show a small sign.
5. After loading, check: does the player stand on the ground, is nobody in the way, are story conditions complete?
6. Save what cannot be worked out again: decisions, places, things owned, the random seed. Work out the rest when loading.
7. Check what you loaded: numbers possible, names still known? If not, take the older save and say so.
8. Refer to things by a fixed name of your own, not by an object name that can change.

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
Play one scene only with the controller, one only with the keyboard, one without sound, one in grey. Load a save from every checkpoint, one real save from every published version, and one that was cut off in the middle. Press skip and pause at ten random moments. Text at the largest size in the longest language.
