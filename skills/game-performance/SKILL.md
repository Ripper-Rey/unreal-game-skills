---
name: game-performance
description: Use when an Unreal Engine scene is slow, stutters or uses too much memory or disk, or when adding models, plants, lights, particles, textures or sounds, setting LODs, or packaging a game.
---

# Speed and size

Read `game-design-guide` first.

**Measure, change one thing, measure again**: same view, running game, target resolution. `stat unit` shows whether the game thread, the render thread or the graphics card is the slow part. `stat gpu` and Unreal Insights show where the time goes. Do not optimise before you know which one it is.

| Technique | What it saves | In Unreal |
|---|---|---|
| Frustum culling | Drawing what is outside the view | Built in. Look for objects with huge bounds |
| Occlusion culling | Drawing what is hidden | Built in. Same check |
| Instancing | Draw calls for repeated things | Instanced or hierarchical instanced static meshes |
| Levels of detail | Triangles far away | Nanite or simpler versions. Hair needs its own steps |
| Impostors | Whole trees or buildings at the horizon | Flat pictures for far things |
| Light baking | Live light on things that never change | Only if the light really stays still. Otherwise avoid redrawing shadows that have not moved |
| Pooling | Stutter from creating and deleting | Reuse particles, debris and enemies |
| Compression | Memory and disk | Per model and texture, compared close up |
| Trim sheets | Many small textures | One shared texture for walls, frames and panels |
| Packing only what is used | Size of the finished game | Check which maps and folders are cooked, use the Size Map |
| Made sounds | Sound files | Good for hums and wind, poor for voices and animals |
| Made from a seed | Stored layouts | Save the result when loading must always look the same |

## Rules
- A faster scene that looks worse from the player's camera is not a gain. Compare pictures.
- Report the whole frame as well as the one part you changed.
- A sun that moves every frame redraws shadows every frame. Move it in small steps.
- Leaving files out of the finished game is safe. Deleting them from the project needs the owner's yes.
