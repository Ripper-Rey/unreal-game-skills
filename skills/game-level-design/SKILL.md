---
name: game-level-design
description: Use when laying out a level, island or open world in Unreal Engine - paths, landmarks, blocked ways, natural barriers, locked areas, climbing and jumping distances, hiding places, pacing, players who get lost or stuck, or holes at the edge of the map.
---

# Places that lead the player

New feature? Read `game-design-guide` first. How the land looks: `game-world`. Who lives there: `game-creature-ai`.

## Measure the player first
Write these down from the running game, not from the settings:

| Measure | Use |
|---|---|
| Walking, running and hurt speed | Length of ways in seconds |
| Highest step without jumping | Stairs, roots, stones |
| Steepest slope that can be walked | Hills and barriers |
| Jump height and width, standing and running | Gaps |
| Highest ledge that can be climbed | Cliffs |
| Width of the body plus the camera | Doors, caves |

Design with three groups: surely possible (up to 70 or 80 % of the measure; optional challenges up to 95 %), surely impossible (150 % and more), and nothing between. Places that look almost possible waste the player's time.

Distances in seconds: 5 to 15 s between small things worth seeing, 30 to 60 s between important ones at running speed.

## Plan on paper
1. List of moments with their strength from 0 to 10. Quiet ones between the strong ones.
2. Bubbles for places, lines for ways. Write on each line what opens it.
3. Check: can every key be reached without the door it opens? Can the player always get back, or is the way back closed on purpose?
4. Only then a map to scale.

Build it in grey, walk it, change it. Decorate when walking it is already interesting.

## Teach before you test
Each new thing comes four times: alone and harmless, then with a little movement, then in an unexpected way, and only then in danger. Mark in the list of moments where each ability is met first. If its first time is in a chase, move it.

Strength goes up like a saw: every peak a little higher, with rest between, and rest right before the highest. More than two strong moments in a row make people numb.

## Let a small program check the plan
Write places and ways as data: from, to, what it needs, what the place gives. One direction per line, so a cliff to jump down is one line and a door is two. Then search from the start with "place + things I have" as the state. It reports:
- goals that cannot be reached, for example a key behind its own door
- places you can enter but never leave
- keys that nothing needs

It finds in a second what testers find after hours. Run it again after every change.

## Lead without arrows
| Tool | How |
|---|---|
| Landmark | One tall, clear shape seen from many places |
| Light | Bright way, darker sides |
| Frame | Gap between trees or rocks with something behind it |
| Lines | Fallen trunks, ridges, rivers that point there |
| Movement | Birds, smoke, flag |
| Traces | Footprints, broken branches, things people lost |
| Sound | Water, voices, fire |
| Height | From above the player sees the next goal and plans |

Before each fork show both ways. Put the goal in view when the player arrives, not behind them.

## Borders that belong to the world
Every edge needs a visible reason: cliff, deep water, fallen tree, thick growth, big rocks, landslide. An invisible wall may stand just behind it or fill a gap between two visible rocks. It may not stand alone in the open.

- A barrier must be clearly higher or steeper than what the player can master.
- Close small gaps too: a body slips through where two collision shapes do not overlap. Overlap them by at least half a body width.
- Look for ways over it: a stone beside a wall is a step.
- Deep water: let the player turn round with a sign (cold, current), then bring them back gently.
- Steep hills: make the slope too steep for walking on its whole length, and test jumping up it.

## Players get out: repair
1. Make it visible: `show Collision` in the running game, or the Player Collision view in the editor. What you see is often larger or smaller than the rock.
2. Close the gap with something the eye accepts: a third rock, roots, a trunk. Put a blocking volume behind it from below the ground to above the highest jump.
3. Check both neighbours of the gap too, and from above.
4. Keep a net behind everything: a volume outside the border that brings the person back to the last safe place, and a fall limit (`KillZ`) below the map.
5. Let the walker test run again.

**Walker test:** put a start point every 5 m along the border, on the inside. From each one walk in 16 directions for 10 s, once straight and once jumping all the time. Write down place and direction whenever the person is outside the border, falls more than 5 m, or moves less than 50 cm in 2 s. Speed the game up only as far as the results stay the same.

## Locked until later
Show the locked place early, with a barrier whose solution is understandable: a trunk somebody strong could lift, water that could fall. When it opens, show it. The player must see the change, or go past it on the way.

## Hiding and chasing
- Hiding places can be recognised from the outside: same shape of plant, same darkness.
- At least two ways out of each place where the player can be caught.
- In a chase the way is always readable two seconds ahead at full speed.
- Turns in a chase follow a pattern: see it, decide, act. Not two decisions in one second.
- Obstacles the player must jump have the same look each time.

## Open areas
- Three things worth going to are in view from each of them.
- Make some ways into loops so nobody walks the same way back.
- Density changes: thick, clearing, view, thick.
- Save and wake-up places are safe for at least ten seconds.

## Faults
| You see | Cause | Repair |
|---|---|---|
| Testers run the wrong way | The wrong way is brighter or wider | Change light and width before adding a sign |
| Testers stop and turn round | No goal in view | Landmark or sound |
| Stuck between stones | Gap as wide as the body | Fill or widen |
| Place feels empty | Distances made for driving | Measure in seconds on foot |
| Place feels small | Everything visible at once | Bend the way, use hills |
| Story missed | The player looked elsewhere | Put it where they must slow down |

## Check
- **Walker test:** an automatic person tries to leave in every direction from many points, also jumping. List each place where it gets out or stays stuck.
- **Key test:** go through all orders in which doors and keys can be used.
- **Float test:** trace down under roots and stones.
- **Fresh eyes:** watch somebody who does not know the level. Say nothing. Mark each stop longer than 5 s.
- Frame time at the widest view.
