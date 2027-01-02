# Planning in detail

## Is an idea worth it
Answer five questions, one line each:
1. What will the player notice, in plain words?
2. In which scene, and for how many seconds?
3. What does it cost: frame time, days, risk?
4. What does it break or make harder later?
5. What is the smallest version that shows if it works?

If the first answer needs technical words, the idea is not ready.

## Smallest version first
Grey shapes, one scene, real camera, real controls. Decide on that. Most ideas that are dull in grey stay dull.

## Keep one list of work
- Each wish, fault and "later" gets a line with a fixed number at the moment it appears.
- States: running, next, open, later, waits for an answer, done.
- Done needs a date and a proof: test, number or picture.
- Half done stays open and says what is missing.
- If something is dropped, write who dropped it.

## Several helpers at once
- One owner per file and per scene. Two writers never work on the same file.
- Prepare side by side, build and measure one after another. Two builds or two measurements at the same time spoil each other.
- Hand over in writing: what changed, what was measured, what is not checked.
- After every merge, run all tests, not only your own. Faults appear at the seams.

## A scene sheet
```
Scene:            Feeling:
Player does:      Player learns:
Starts when:      Ends when:
Must not change:
Light, weather, sound:
Worst view for frame time:
Tests:
```

## Before you call it done
- [ ] Same view before and after, from the player's camera
- [ ] Number measured twice, limit kept
- [ ] New test failed before the change and passes after it
- [ ] All old tests pass and no limit was loosened
- [ ] Also tried: skip, pause, death, loading, low frame rate
- [ ] Packaged game tried if something is loaded by name
- [ ] What is not checked is written down

## Rules for honest reports
Say "measured", "seen in a picture" or "only read in the code". These are three different things. A cause counts as proven only when switching it off removes the fault.
