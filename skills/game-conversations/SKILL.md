---
name: game-conversations
description: Use when building talk in a game - conversations, dialogue choices, branching, conditions, short remarks during play, companions who chat or repeat themselves, lines that overlap, get cut off, never end or must be translated, or a talk that leaves the player stuck.
---

# Conversations

New feature? Read `game-design-guide` first. Faces and lips: `game-faces`. Loudness of speech: `game-sound`. Subtitles: `game-interface`. Shots during a talk: `game-directing`.

## Which kind do you need
| Kind | Example | Build it as |
|---|---|---|
| Scene | Everybody stands still, the story moves on | Sequencer, lines on a track |
| Talk while walking | Two people chat on the path | A list of lines with conditions, played one after another |
| Remark | "Careful, it's slippery" | Pool of lines per event, with pauses |
| Choice | The player answers | Small graph: line, choices, where each leads |

Choices, conditions and a few flags need only a data table and a small runner. Take a finished writing tool (Ink, Yarn Spinner) when writers need loops, memory of what was said and many branches. Check first if its Unreal version is finished. Never invent your own script language.

## One line is one record
| Field | Why |
|---|---|
| Fixed ID, for example `cave_017` | Ties voice, subtitle, translation and face together. Never reuse or renumber |
| Speaker | Who moves their mouth, whose colour or name is shown |
| Text | From a string table, never typed into code |
| Sound file, length | Length drives the subtitle and the next step |
| Feeling and strength | For face and voice |
| Condition | When it may be said |
| How often | Once, once per visit, or any time |
| Importance | Who wins when two lines want to play |

Use the IDs from the first day. Adding them later means touching everything again.

## The runner
One object plays all talk. Everyone else asks it.

1. Is the condition true, is the speaker there, alive and near enough?
2. Is somebody talking? More important: fade the old line out in about 0.1 s. Equal: wait, for a few seconds at most. Less important: drop it.
3. Start sound, subtitle, face and look target **together**.
4. Wait for the end of the sound, with a time limit: length + 1 s.
5. Pause before the next line: 0.2 to 0.6 s in everyday talk, longer before something hard to say, slightly overlapping in a quarrel.
6. End in **one** function for all cases: finished, skipped, interrupted, speaker gone. It clears subtitle, face, gaze and lowered music, and tells the story to go on.

Most stuck stories come from a way out that skips step 6.

## Choices
- Write the consequence on the **choice**, not on the line it leads to. A line can be visited twice, then the price is paid twice.
- Show what the choice means. Nobody likes to pick "Yes" and hear an insult.
- Two to four choices. The harmless one is selected, and a press that was meant to skip the line must not pick: ignore input for about 0.3 s.
- Always one way out. Check conditions: can all choices be hidden at once?
- Waiting is an answer too. If silence counts, show the time clearly and let the player turn the limit off.
- Save what was chosen as a named fact ("told the truth"), not as "choice 3".

## Talk during play
- Stop during danger, and take it up again with a short "As I was saying", or drop it. Do not start the long line again from the beginning.
- Remarks: at least 20 to 40 s between two of them, each only once until all in the pool are used.
- Never repeat a hint sooner than the player needs it: first after about 30 s without progress, clearer after 90 s.
- Companions talk to each other as well, not only to the player.
- Distance: the player walks away, so the speaker gets louder, catches up, or stops. Decide which.

## Writing for the ear
- Read every line aloud. If you run out of breath, split it.
- People do not say what both already know.
- Each person has their own words, sentence length and way to dodge a question.
- Say half of it and let a look do the rest.
- Translations can be a third longer. Leave room in the subtitle and in the timing, and do not build sentences out of pieces.

## Faults
| You see or hear | Cause | Repair |
|---|---|---|
| Story stands still after a line | End was never reported | One end function, time limit |
| Two people speak at once | Every actor plays its own lines | One runner |
| Same remark again and again | Random without memory | Shuffle, play all before repeating |
| Talk runs on after death or loading | Runner was not stopped | Stop it on both |
| Mouth of the wrong person moves | Speaker found by position or order | Speaker by fixed name |
| Player is stuck without an answer | All choices hidden | Test for it, always one without a condition |
| Name or number missing in the text | Placeholder misspelled | Test every text with real values |

## Check
Let a small program go through the data and report:
- lines without sound, text or speaker, and sound files without a line
- places that lead nowhere, and places nobody can reach
- conditions with a name that nothing ever sets
- choices that can all be hidden at the same time

Then walk every branch automatically once. Interrupt each long talk at the start, in the middle and in the last word. Play it once without sound and once without subtitles.
