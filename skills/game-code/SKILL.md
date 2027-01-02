---
name: game-code
description: Use when writing or repairing Unreal Engine C++ or Blueprints for a game - crashes on a pointer, missing include or unresolved symbol, Live Coding trouble, Blueprints that load half the game, Accessed None, input that does nothing, spawning effects, or packaging - build fails, black screen, map or sound missing in the finished game.
---

# Code that holds, and a game that starts

New feature? Read `game-design-guide` first. Tests: `game-testing`. Speed: `game-performance`.

## Before writing
Read what is there: engine version in the `.uproject`, modules and `Build.cs`, the base classes, and how this project already does the same thing. Extend that way. A second way beside the first is the start of most trouble.

## Pointers and deleted objects
The engine deletes objects nobody holds. It only sees holders that are marked.

| You want | Write |
|---|---|
| Keep it alive | `UPROPERTY() TObjectPtr<UThing> Thing;` also for arrays and maps |
| Watch it, it may die | `TWeakObjectPtr<AActor>`, ask `IsValid()` before each use |
| Hold it from a class that is no UObject | `TStrongObjectPtr<UThing>` |
| Load it later | `TSoftObjectPtr<UThing>` with asynchronous loading |

Holding does not prevent `Destroy()`. A destroyed actor is gone, and the marked pointer becomes empty at the next clean-up. So ask `IsValid(Thing)` for actors and components.

A plain pointer as a member is the most common cause of random crashes. Asking `IsValid` does not help there, because the address itself is stale.

Everything that runs **later** needs care: timers, delegates, finished loading, end of a sound. The object may be gone. Use weak pointers or `CreateWeakLambda`, and unbind in `EndPlay`.

## Order of waking up
- Constructor: only default parts and values. There is no world yet.
- `BeginPlay`: the order between actors is not fixed. If A needs B, ask for B, and otherwise wait for B's message.
- Whoever listens late has missed the message. So: first read the present state, then listen for changes.
- Call `Super::` in every overridden engine function.

## Updates every frame
Ask first: can an event or a timer do it? A door needs no Tick. If Tick is needed, switch it on only while something happens. Looking for things (`GetAllActorsOfClass`) never belongs in a Tick.

## Blueprints
| Need | Use | Why |
|---|---|---|
| "Do this, whoever you are" (open, take, hit) | Interface | No dependency |
| "This has happened" for many listeners | Event Dispatcher | The sender knows nobody |
| One exact type I own | Cast | It loads that class and everything it refers to |

- A chain of casts makes a tiny Blueprint load half the game. Look at it with the Size Map or Reference Viewer.
- "Accessed None": never set, or already deleted. Find out which before adding a check everywhere.
- Construction Script runs at each change in the editor. Do not spawn or start timers there.
- Level Blueprint only for things that exist once in this level.
- Loops over many things and mathematics: C++.

## Input
1. One action per intention, with the right value type. A wrong type gives no error, parts are just missing: a stick set up as a single number loses up and down.
2. Keys live in mapping contexts. Add the context when the player controls the person (`PawnClientRestart` or in the player controller), not in the `BeginPlay` of the pawn: a pawn spawned during play has no controller yet. Contexts belong to the player and survive a respawn, so remove the old one when you change. What a key does is bound to the body: bind it in `SetupPlayerInputComponent`, which runs for each new body.
3. `Started` once per press, `Triggered` every frame while held, `Completed` on release. This holds without a trigger on the action. With Pressed, `Triggered` comes once and `Completed` right after it, although the key is still down. With Hold, letting go too early gives `Canceled`.
4. Nothing arrives? Type `showdebug enhancedinput`: is the context there, does another one with higher priority take the key, does a menu hold the input?

## Effects from code
- Only values in the `User` group can be set from outside.
- The spawn function can return nothing. Check it.
- With `AutoRelease` the effect belongs to the pool again after it ends. Do not keep the pointer. To keep control use `ManualRelease`, or no pool.
- `SpawnSystemAttached` exists twice, and the last values are in a **different order**. With a scale: pooling before auto-activate. Without: auto-activate before pooling. Look at the header.
- `fx.Niagara.Debug.Hud Enabled=1` shows what is alive.

## Building
- Close the editor for a full build. Live Coding is good for changes inside functions. After changes in headers build fully, even if it seemed to work.
- `.generated.h` is the last include in the header.
- "Unresolved external": the module is missing in `Build.cs`. The folder of the header names it.
- The **first** error counts. The rest often follows from it.
- Warnings in your own files are repaired at once.

## The finished game
```
RunUAT.bat BuildCookRun -project="<full path>.uproject" -noP4 -platform=Win64 -clientconfig=Development -build -cook -stage -pak -archive -archivedirectory="<folder>"
```
1. Set the start map. While nothing is listed for cooking, Unreal cooks the whole project. As soon as you list one map, only the listed things and what they refer to go in. So then list **all** maps opened by name, and all folders with things loaded by name.
2. Check the content before: `UnrealEditor-Cmd.exe <project> -run=DataValidation -unattended`.
3. First Development, which writes a log. Then Shipping, which writes none. A fault that appears only in Shipping: try `bUseLoggingInShipping = true` in the `Target.cs` of the game to get a log. That, and the Test configuration, may need an engine built from source; the engine from the launcher offers no Test.
4. A successful build proves only that it was built. Start it from its own folder, best on a computer without Unreal: start, play, save, quit, load.
5. The game needs its own way to quit. The console is gone in Shipping.
6. The first cook takes long. That is no hang; watch the log.

## Faults
| You see | Usual cause |
|---|---|
| Random crash, never at the same place | Unmarked pointer, or a late call to something deleted |
| Crash only when leaving the level | Timer or delegate not unbound |
| New variable is missing in the editor | Live Coding after a header change |
| Value in the placed object is not the new default | The object has saved its own old value |
| Works in the editor, black screen in the game | Start map missing or not cooked |
| Sound, picture or effect missing in the game | Loaded only by name |
| Works at first, not after dying | Bindings or references were set up once, for the old body |
| Menu closes, keys are dead | Input mode still on the menu, or context removed |

## Check
- Full build without warnings in changed files, tests green, number of tests as expected.
- Die, load, change level, and leave the level in the middle of everything.
- Log of the packaged game: no "Error", no missing files.
- Say what was built, what was run and what was only read.
