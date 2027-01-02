# Game skills for Claude Code

Twenty-four skills that help Claude Code build a 3D game in Unreal Engine 5. They give values to start from, recipes, common faults with their causes, and ways to measure if something worked.

They were made while building a third-person story game. Most engine names were looked up in the Unreal Engine 5.9 source. The code examples are short patterns and were not compiled as they stand. The numbers are starting points, so test them in your own game.

## Skills

### Start here

| Skill | What it covers |
|---|---|
| [game-design-guide](skills/game-design-guide/SKILL.md) | What to decide first, which skill to use, when something is done |
| [game-testing](skills/game-testing/SKILL.md) | Automatic tests, faults that come and go, honest proof |
| [game-performance](skills/game-performance/SKILL.md) | Frame time, memory and size of the finished game |
| [game-code](skills/game-code/SKILL.md) | C++, Blueprints, input, building and the finished game |

### Story and camera

| Skill | What it covers |
|---|---|
| [game-directing](skills/game-directing/SKILL.md) | Shots, cuts, reveals, scares and quiet moments |
| [game-camera](skills/game-camera/SKILL.md) | Follow, blends, focus, jitter, clipping and comfort |
| [game-fight-scenes](skills/game-fight-scenes/SKILL.md) | Weapon contact, slow motion, frozen moments and fight cameras |
| [game-faces](skills/game-faces/SKILL.md) | Eyes, feelings, speech, hair and light on a face |
| [game-conversations](skills/game-conversations/SKILL.md) | Talk, choices, remarks during play, one runner for all lines |
| [game-sound](skills/game-sound/SKILL.md) | Voices, steps, weather, silence and loudness |
| [game-interface](skills/game-interface/SKILL.md) | Hints, subtitles, menus, controls and saving |

### People and creatures

| Skill | What it covers |
|---|---|
| [game-movement](skills/game-movement/SKILL.md) | How characters walk, run, jump, climb, fight and fall |
| [game-impact](skills/game-impact/SKILL.md) | Building characters and staging heavy blows |
| [game-physics](skills/game-physics/SKILL.md) | Falling, stacking, collisions, weight and frame rate |
| [game-animals](skills/game-animals/SKILL.md) | Skeleton, muscles, gaits and stride timing of animals |
| [game-creature-ai](skills/game-creature-ai/SKILL.md) | Sight, hearing, stalking, charging, fleeing and companions |

### World and effects

| Skill | What it covers |
|---|---|
| [game-level-design](skills/game-level-design/SKILL.md) | Ways, landmarks, natural borders, locked areas and hiding places |
| [game-world](skills/game-world/SKILL.md) | Terrain, sky, plants, rock, caves, rivers and flocks |
| [game-surface](skills/game-surface/SKILL.md) | Materials, shadows, reflections, fog, glow and film look |
| [game-sea](skills/game-sea/SKILL.md) | Sea, boats, cloth, storms and lightning |
| [game-rain](skills/game-rain/SKILL.md) | Rain, wet ground, puddles, drips, fogged glass and wet cloth |
| [game-fire](skills/game-fire/SKILL.md) | Flames, firelight, embers, sparks, hot metal, steam and smoke |
| [game-flight](skills/game-flight/SKILL.md) | Planes, flying and towns seen from above |
| [game-spells](skills/game-spells/SKILL.md) | Casting, fire, lightning and ice projectiles, impact marks |

## Install

Copy the folders inside `skills/` into `.claude/skills/` of your project, so that you get for example `.claude/skills/game-world/SKILL.md`. Then start a new Claude Code session there. Copy all of them, because they refer to each other.

## Use

Ask for what you need, for example "the feet slide when my character runs" or "this rock looks like plastic". Claude picks the matching skill.

## Thanks

Some lessons in these skills were learned from [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) (Apache 2.0, by its own authors), among them audio, AI, level checks, saving, physics, input and packaging. They are written in new words and fitted to Unreal story games. If you work with other engines, look there.

## Licence

[MIT](LICENSE). You may use, change and share these skills, also in commercial games, as long as you keep the licence text.
