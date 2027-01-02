---
name: game-design-guide
description: Use when planning, building or reviewing features for an Unreal Engine game, when someone brings a list of techniques to add, or when it is unclear whether an idea fits the game, who should build it or when it counts as done.
---

# Game design guide

**Planning with several people or helpers? Read `details.md` in this folder too:** judging an idea, the list of work, hand-overs, and what "done" needs.

Every technique has to serve the game. Before building, look for the project's own design notes and follow them. If there are none, ask for the few facts below and write them down in the project.

## Facts to know first
- Genre, camera and what the player does most of the time.
- Fixed decisions: things that must stay as they are.
- Things the game will not have.
- Target machine, resolution and frame time (60 frames per second is 16.6 ms).

## Topic skills
| Topic | Skill |
|---|---|
| Walking, running, jumping, climbing, fighting | `game-movement` |
| Terrain, sky, plants, rock, caves, rivers, fire, smoke, creatures | `game-world` |
| Planes, flying, cities seen from above | `game-flight` |
| Sea, boats, cloth, storms, lightning | `game-sea` |
| Rain, wet ground, puddles, fogged glass, wet cloth | `game-rain` |
| Flames, embers, sparks, hot metal, smoke in a room | `game-fire` |
| Spells, elemental projectiles, impact marks, camera shake | `game-spells` |
| Staged fights, weapon contact, slow motion, fight cameras | `game-fight-scenes` |
| Rigging and animating animals | `game-animals` |
| Materials, shadows, reflections, fog, glow, film look | `game-surface` |
| Scenes, shots, cuts, reveals, references from film | `game-directing` |
| Camera rigs, blends, focus, jitter, clipping | `game-camera` |
| Faces, eyes, lips, feelings, hair | `game-faces` |
| Sound, voices, steps, silence, loudness | `game-sound` |
| How enemies, animals and companions behave | `game-creature-ai` |
| Levels, ways, borders, hiding places | `game-level-design` |
| Hints, subtitles, menus, controls, saving | `game-interface` |
| Conversations, choices, remarks during play | `game-conversations` |
| Falling, stacking, thrown things, collisions | `game-physics` |
| C++, Blueprints, input code, the packaged game | `game-code` |
| Tests, faults, proof that something is done | `game-testing` |
| Frame time, memory, build size | `game-performance` |
| Building characters, heavy blows, breaking things | `game-impact` |

## When someone brings a list of techniques
1. Check in the project what already exists. Say "already there" only for what you found.
2. For each point write down: what it means in this game, its state, and how to check it.
3. Translate, don't copy. Keep the technique and change the subject: flocking written for fish can become birds.
4. Leave out what does not fit, and give the reason in one sentence.
5. Order by what the player notices most for the least frame time.

## Ask before
Turning on plugins, changing project settings, downloading, buying, signing in, deleting files or pushing.

## Done means
- Measured before and after, in the same view.
- An automatic test wherever something can be measured, and existing tests still pass. Never loosen a limit to pass.
- Frame time still inside the target.
- A picture or film from the player's camera, not only from the editor.
