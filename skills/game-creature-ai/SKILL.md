---
name: game-creature-ai
description: Use when building or repairing how enemies, animals or companions behave in Unreal Engine - sight, hearing, patrol, stalking, charging, searching, fleeing, following, navigation, state trees, behavior trees, enemies that stand still, see through walls or feel unfair.
---

# Creatures that seem to think

New feature? Read `game-design-guide` first. Their bodies: `game-animals`. Flocks: `game-world`.

## Design the experience first
Write down what the player should feel and learn at each step:

| State | Player sees or hears | Player can do | Leaves when |
|---|---|---|---|
| Calm | Eats, wanders | Watch, sneak past | notices something |
| Suspicious | Head up, stops, listens | Freeze, hide | sure, or 3 to 8 s pass |
| Stalking | Slow, low, pauses | Back off, distract | near enough, or lost |
| Threat | Loud sign, 0.6 s or more | Dodge, get behind something | always attacks or breaks off |
| Attack | Fast, in a fixed direction | Dodge sideways | hit or missed |
| Recovery | Turns, slides, shakes | Strike, run | 1 to 2 s |
| Search | Goes to the last known place | Stay hidden | 10 to 20 s |
| Give up | Snorts, returns | Breathe | home |

Suspicion is what makes it feel clever. Without that state it is a switch.

## Senses
Give each creature one value, **awareness** from 0 to 1. It rises with sight, noise and smell, faster when near, and falls slowly. Start values: full in 0.5 s at 3 m, in 4 s at 20 m, empty again in 10 to 20 s; a sneaking player counts half. States change at fixed values: about 0.3 suspicious, 1.0 found. Use a lower value to go back (for example 0.15), otherwise it flickers between two states.

Setting up sight in Unreal:
```cpp
Sight->SightRadius = 2000.f;
Sight->LoseSightRadius = 2500.f;              // larger, or it flickers at the edge
Sight->PeripheralVisionAngleDegrees = 60.f;   // half the angle: 120 degrees in total
Sight->DetectionByAffiliation.bDetectEnemies = true;
Sight->DetectionByAffiliation.bDetectNeutrals = true;
Sight->DetectionByAffiliation.bDetectFriendlies = true;
Perception->ConfigureSense(*Sight);
```
In 5.9 only "enemies" is switched on by default; neutral and friendly are off. A player without a team counts as neutral, so without teams nothing is ever seen. This is the first thing to check when a creature is blind.

Hearing: `UAISense_Hearing::ReportNoiseEvent(World, Place, Loudness, Instigator, MaxRange, Tag)`. Send it from steps, falls and thrown things. Loudness by speed and ground. Hearing has its own three affiliation switches with the same defaults.

Look 5 to 10 times a second, not every frame, and not all creatures in the same frame. Cheap questions first: distance, then angle, then the trace. Decisions read only the written result (sees, heard, last place); they never trace themselves. Between seeing and reacting leave 0.2 to 0.5 s.

Several points on the player's body should be tested for sight, for example head, chest and feet. One point gives unfair results behind a low wall. In C++ the player answers this through `IAISightTargetInterface::CanBeSeenFrom`.

## State tree or behavior tree
- Clear states with clear changes, as in the table: State Tree or a small state machine in code.
- Many possible actions by priority that interrupt each other: Behavior Tree.
- Keep timing, distances and speeds in data, not inside the nodes.
- Stay at least 0.5 s in each state. More than two changes a second is a fault.
- Ways out that count everywhere (dead, stunned) are checked in one place before all states.
- Behavior Tree: a branch is interrupted by a changed key only if its decorator says so (Observer Aborts). None (shown as "Nothing") is the default and the usual reason why a creature finishes its walk first.
- Task nodes written in C++ are shared by all creatures with the same tree. Values of one run kept in a member variable get mixed up as soon as there are two creatures. Use the node memory, or set `bCreateNodeInstance = true`. Blueprint tasks have their own copy for each creature, but reset their variables at every start.
- Every task must be able to end: done, failed or interrupted. In each of the three it cleans up speed, sound and animation.

## Movement
- Test if a target can be reached before walking there. Project the point onto the navigation mesh first.
- A charge does not follow the path: lock the direction at the start, allow a small turn (20 to 40 degrees per second), stop at obstacles. That is why dodging works.
- Big creatures need their own navigation agent size. Otherwise they get stuck on trees that the mesh ignores.
- Stuck check: less than 50 cm in 1 s although it wants to move. Then: step back, new path, other target. Count how often.
- Turning takes time and space in proportion to size.
- Look for a new way only when the goal has moved 1 to 2 m, or every 0.25 to 0.5 s. Twice failed: do something else.
- A waypoint counts as reached within the distance covered in one frame, or the creature circles around it.
- Avoid first, then follow the way. If both are simply added up, they can cancel out and it stands still in front of the tree.

## Animals that flee
Look up first. Then run when the player comes near, quickly or loudly. Direction: away from the player, but bent toward cover and around obstacles. Run further than needed, stop, look back. One that starts makes the others start a little later.

## Companions
- Walk beside or slightly behind, never in the line of the camera or in doors.
- Match the player's speed in steps, with some delay.
- Out of sight and far behind: put them nearby, outside the view.
- They react to what happens: look, point, duck. That is worth more than fighting.

## Fair
- First attack after the player enters never comes from behind the camera.
- Only one or two attack at a time, the others circle.
- After a failed escape the player understands why.
- Difficulty changes times (threat, recovery) before health.

## Faults
| You see | Cause | Repair |
|---|---|---|
| Stands still | No navigation mesh, no controller, or the tree never started | Show the mesh (press P in the editor view), check the controller |
| Blind | See the list below | In this order |
| Sees through bushes or walls | Wrong trace channel, leaves do not block | Own channel for sight |
| Twitches between states | Same value for in and out | Two values |
| Runs on the spot at a tree | Agent size, no stuck check | See Movement |
| Always knows where you are | Uses the player's place, not the last known one | Save the last place seen |
| Falls asleep off screen | Updates stop when not rendered | Keep logic separate from animation |

## It never notices the player: go through this in order
Open the Gameplay Debugger in the running game (apostrophe key) with the creature in view, and switch on its perception part.

| Step | If it fails you see |
|---|---|
| 1. An AI controller possesses the creature, also when it is spawned (`Auto Possess AI`) | No controller name |
| 2. The perception component is on that controller and has a sight sense | No sight cone |
| 3. "Neutral" is switched on if you use no teams, for sight **and** for hearing | Cone is there, player inside, nothing happens |
| 4. The cone points forward and starts at the eyes | Cone in the ground, or sideways |
| 5. Nothing blocks the sight channel, not even the creature's own body or an unseen box | Works at some places only |
| 6. `OnTargetPerceptionUpdated` is bound, and the function is a `UFUNCTION` | Debugger sees the player, your log stays empty |
| 7. The function writes the key the tree reads, spelled the same | Log is right, state does not change |
| 8. The tree runs and its condition is checked again when the key changes | Key is right, creature goes on walking |

Pawns count as sight sources by default. Only a player who is not a pawn, or a changed project setting, needs a stimuli source.

## Check
- One automatic test per change of state, with fixed time steps.
- A walker that goes past at 5, 10 and 20 m, slow and fast: note when it is noticed.
- Draw sight, last known place and state above the head while testing.
- 50 attacks in a loop: how many hit a player who dodges correctly? It should be none.
