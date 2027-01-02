---
name: game-testing
description: Use when testing or debugging an Unreal Engine game - automation tests, faults that come and go, things that break only at low frame rate, in the packaged game or after skipping, measuring before and after, test films and pictures, or judging whether something is really finished.
---

# Testing a game

New feature? Read `game-design-guide` first. Frame time: `game-performance`.

## What a test can see and what it cannot
| Can be measured | Needs eyes |
|---|---|
| Slip, gaps, angles, speed, time | Is it beautiful |
| Person stands on the ground | Does the face feel alive |
| Scene ends, also when skipped | Is the joke funny |
| Frame time, memory | Is the scare scary |
| Line has voice and subtitle | Does the voice fit |

Test the left side automatically. For the right side make pictures and films that are easy to judge: same place, same moment, before and after side by side.

## A new test must fail first
Put rules into plain functions without a world; they can be tested in milliseconds. Use a small test map only for what needs actors.

Write the test, run it on the old version, see it fail for the right reason. Then repair. A test that was never red proves nothing. Never loosen a limit to make it green; if the limit was wrong, say so and explain why.

## A simple test in Unreal
```cpp
#include "Misc/AutomationTest.h"

IMPLEMENT_SIMPLE_AUTOMATION_TEST(FJumpHeightTest, "MyGame.Move.JumpHeight",
    EAutomationTestFlags::EditorContext | EAutomationTestFlags::ProductFilter)

bool FJumpHeightTest::RunTest(const FString& Parameters)
{
    const float Height = MeasureJumpHeight();   // your own helper
    TestTrue(FString::Printf(TEXT("Jump is %.1f cm, wanted 85 to 95"), Height),
             Height >= 85.f && Height <= 95.f);
    return true;
}
```
Run from the command line:
```
UnrealEditor-Cmd.exe <project>.uproject -ExecCmds="Automation RunTests MyGame.Move; Quit" -unattended -nullrhi -log
```
`-nullrhi` draws nothing: quick, but useless for pictures, frame time and everything that depends on drawing. Put the measured number into the message, not only "failed". Read in the log how many tests really ran. In 5.9 a name that matches nothing gives an error, but a name that is too narrow quietly runs fewer than you think.

For things that take time use latent commands that check every frame and give up after a limit.

## Time steps
Run movement, springs, cameras and physics with fixed steps of 1/20, 1/60 and 1/120 s, and with single frames of 0.2 and 0.5 s. Results should be nearly equal. Two limits of the engine to know: simulated physics advances at most 1/30 s per frame by default, so below 30 frames per second it runs slow unless substepping is on; and the world cuts one frame to 0.4 s, so test longer steps by calling your own code directly.

This finds faults that appear only on slow computers, while loading or in fast-forward.

## Faults that come and go
1. Write down everything about the run where it happened: time, frame rate, order, save, settings.
2. Make it happen more often: fast-forward, low frame rate, loop, fixed random number.
3. Name two or three possible causes and what would tell them apart.
4. Change one thing. Switch the suspect off: the fault goes. On again: it comes back. Only then is the cause proven.
5. Usual suspects: order of updates, something deleted while still in use, an event that arrives before somebody listens, leftovers from the scene before.

Report honestly what is "proven", "likely" and "only read in the code".

## Seams
Game still slow after a skip: `game-fight-scenes`.

Most faults live where two parts meet. Always test:
- end of one scene, start of the next
- skipping at the first, middle and last second
- pause, menu and death during slow motion, a fall, a talk
- loading at every save point
- the clip before and after a changed clip
- two people of different size in the same embrace or fight
- the packaged game, because files found only by name can be missing there

## Pictures and films
- Fixed camera, time, weather, exposure and resolution.
- File name with scene, moment, version and date.
- Mark what changed. Nobody finds it otherwise.
- Look at the picture yourself before you show it. Empty or black films happen often.
- Compare at full size and as a small thumbnail.

## Fresh eyes
Give the game to somebody without the story, the known faults or the plans. Ask for three lists: what broke, what confused, what was felt. Do not explain while they play. Sort afterwards: fault, wish, taste.

## Report
```
Changed:
Measured before / after (runs, limit):
Tests: passed, failed, really run
Seen in pictures:
Not checked:
```
The last line is never left out. If nothing is left unchecked, write "nothing known".
