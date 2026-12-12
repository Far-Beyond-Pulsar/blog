---
title: "Two Dimensions, One Engine: How a 2D Level Renders Next to a 3D One"
date: "2026-12-09"
author: ["tristanpoland"]
tags: ["rust", "helio", "2d", "sprites", "radiance-cascades", "lighting", "level-editor", "rendering", "pulsar"]
description: "A 2D level and a 3D level open in the same editor and draw through the same renderer. How the 2D side works: sprites as scene rows, a GPU cull and sort, an instanced batch, parallax, sheet animation, radiance cascade lighting, a selection outline alpha-aware picking and a Blueprint-driven character, with measured frame costs next to a 3D level."
thumbnail: ./assets/thumb.png
---

Most engines that do both 2D and 3D do them as two engines wearing one logo. The 2D side has its own scene, its own renderer, its own editor, and the 3D side has theirs. Pulsar tries something else: a 2D level is a different kind of file (`.level2d`, next to `.level`), but it is opened by the same level editor, stored in the same scene database, drawn by the same renderer, and lit by a lighting feature that lives in a plugin and is selected by the level's render pipeline.

This post is the tour of how that works, with a small pixel-art cave as the example, followed by what it costs to draw. The cave is 141 objects: four layers of parallax background in repeating segments, a floor, gems, bats, ghosts, slimes, fireflies and a set of coloured lights. The numbers come from the editor on one machine, and the post says plainly what they do and do not mean.

![The cave level in the 2D level editor viewport, lit](./assets/cave-lit.jpg)

> [!IMPORTANT]
> Every number here was measured on one RTX 4090 in a Windows machine that was also running other programs, in a release build of the editor, in the editor's viewport. They describe that machine and that session. Section 10 lists what we did not measure or verify. The art is CC0 (SpritePilot's free packs: cave backgrounds, creatures, effects, environment and pickups), so nothing in the screenshots needs a licence.

## 1. What a 2D Level Is

A `.level2d` is the same JSON scene a `.level` is, with different content. There is no second scene format and no second database: the objects live in SceneDB as entities with components, exactly like a mesh in a 3D level. The difference is which components they carry and which render pipeline the level selects.

A 2D object is an entity with a transform and a `SpriteComponent`. The component says which image to draw, how big the sprite is in world units, its tint, its pivot, which sheet frame it shows, whether it animates, and a **parallax factor**: how much it follows the camera. A background layer has a factor near 1 (it hardly moves relative to the screen); a sprite in the play field has 0 (it is fixed in the world). Lights are a `Light2D` component, and shadow casters an `Occluder2D`. Physics for 2D is its own plugin (`pulsar.physics2d`, built on Rapier); section 8 uses it for a playable character.

Three plugins carry all of this: `pulsar.sprites` (the component, the draw passes), `pulsar.light2d` (lights, occluders, the lighting passes) and `pulsar.physics2d`. The editor and the engine core know none of them. When the level editor opens a `.level2d` it asks a registry which kind of level that extension is, and the sprites plugin answers: here is the default camera, here is the pipeline to use. That is how one editor can open both file types without containing a line about sprites.

## 2. How a Frame Is Built

Rendering in Helio is a graph of passes in named slots, and a **render pipeline** is a preset that fills the slots. A 3D level's pipeline fills them with a deferred renderer: geometry into a G-buffer, lighting, global illumination, temporal resolve. The 2D pipeline (`Sprites2D`) fills the same slots differently:

1. **Prepare**: scene rows are uploaded, as for any pipeline.
2. **Canvas**: the sprite cull (a compute pass), then the sprite batch (a draw), then the lighting passes, in that order.
3. **Selection mask**: a short phase that exists only in the editor, described in section 7.
4. **Display**: the selection outline, then the gizmos and overlays.
5. **Output**: the frame goes to the screen.

The important thing to take from this is what is *absent*. There is no G-buffer, no depth pre-pass, no deferred lighting and no temporal resolve in a 2D frame. A sprite is a coloured, alpha-blended quad, and its depth is just a number used to order it. The engine does not run a 3D frame and ignore it; the pipeline does not contain those passes.

## 3. A Sprite Is a Row in a Buffer

Like every object kind, sprites reach the GPU as **rows**. SceneDB keeps components in packed columns, and a plugin declares which fields of a component are mirrored into a GPU buffer. The sprite plugin declares a *source* row per `SpriteComponent`, and a derivation joins that row with the entity's transform into an *instance* row. Rows keep the index of the component that produced them, so the renderer can find the entity behind any row. That matters again for selection.

An instance row is 80 bytes: position, size, rotation, tint, the atlas rectangle, the parallax factor, a texture index and a few flags. The editor never builds a list of sprites to draw. It writes changed rows, and the GPU has the whole pool.

All images go through one texture table (a bindless array), so a sprite names its image with an index and the whole level draws without rebinding textures per sprite.

## 4. Cull, Sort, Draw

Two passes draw every sprite.

**The cull** is a compute pass with one thread per slot in the pool. A thread reads its row, discards it if the sprite is not alive or its rectangle is outside the view, and otherwise appends it to a compact list with an atomic counter. The same atomic is the instance count of an *indirect draw*, so the CPU never learns how many sprites are visible. A radix sort then orders the survivors by depth, back to front, so alpha blending composes correctly. The sort's dispatches are also indirect, sized from the GPU's own count, so a camera zoomed in on a handful of sprites does not pay for a pool of tens of thousands.

**The batch** is one instanced draw: six vertices per sprite, an instance per visible row, vertices expanded in the shader from the row. One draw call draws the cave. Adding another thousand sprites adds rows, not draw calls.

Two features sit inside these passes.

**Parallax.** A layer that follows the camera by a factor is drawn at `position + camera_centre * camera_follow` where `camera_follow = 1 - parallax`. The cull applies the same offset when it tests the view, so a layer scrolling at a different speed is culled where it appears, not where it was authored. In the editor this is *switched off*: parallax is a game effect, and a level editor that moves things as the camera moves makes it impossible to place them. The batch and the cull both read an editor flag the host sets (`set_editor_mode`), and in a game it is on.

**Sheet animation.** A sprite sheet is a grid of frames. A global clock steps the `atlas_frame` of animated rows, so a bat's wings flap without any CPU involvement per frame; the row says how many frames and how fast, and the clock does the rest.

## 5. Lighting: Radiance Cascades in Two Dimensions

The cave is lit, and the lights are cheap. The lighting feature in `pulsar.light2d` implements 2D **radiance cascades**, a global illumination technique that has become popular for 2D games because it computes, for every pixel, the light arriving from everything in the scene (emitters and occluders) at a cost that does not depend on how many lights there are.

The idea is to compute radiance at several scales at once. A fine level has many probes (one per few pixels) that each look at a very short interval of every direction. A coarse level has few probes that each look far, over many directions. Together, the intervals of consecutive levels tile each ray from zero length out to the whole scene, so a ray that is short and detailed at the fine level continues, through the next coarser level, to wherever it was going. Each level merges in the result of the one above it, and the finest level is the answer.

Our implementation (ported from the reference WebGL one, as a set of compute passes) has these steps every frame:

1. Rebuild a small **scene texture**: emitters write their colour, occluders write a mask.
2. A **jump flood** turns that into a distance field.
3. The cascades run from coarsest to finest, each ray sphere-tracing through the distance field (it jumps by the distance to the nearest occluder, so empty space costs a handful of steps) and merging in its parent.
4. A **composite** pass multiplies the canvas by `ambient + radiance × exposure`. It uses a blend of `dst × src` so it needs no read of the framebuffer.

The light texture is deliberately lower resolution than the screen. Light is soft and low in frequency, and a lower resolution keeps the cascade count, and so the number of compute dispatches, small. The level's ambient colour sets how dark an unlit corner is; in the cave it is a deep purple.

In the cave, 20 crystal lights, 12 mushroom lights, 4 lanterns and 12 firefly emitters light the scene. The glow you can see around the fireflies in the screenshot above is light, not sprite art.

## 6. One Editor, Two File Types

The part that took longest was not the renderer; it was making the shared editor behave for a second kind of level.

- **Opening.** `.level2d` is a registered level kind. The level editor opens it by extension, and fills in the level's pipeline (`Sprites2D`) if the file does not name one.
- **Camera.** A 2D level opens with an orthographic camera looking down the Z axis, not a perspective fly camera. The kind registers its default camera; the editor and the game both read it.
- **Background.** The editor shows slate with a grid behind the sprites, because an empty 2D level should look like a canvas and not like a sky.
- **Default level and included levels.** The project settings have a default level picker, and it lists `.level2d` files too. There is also a list of **included levels**, additive to the default: the default level is always in it, and the set is what packaging uses to decide which levels (and so which assets) go into a build. A 2D level and a 3D level can be in the same game.

## 7. Selection: Outline and Picking

Selecting a sprite needed two things that 3D already had.

**The outline.** In 3D, selected objects are drawn into a mask and a post pass draws an outline around the mask. We reused the idea. In the editor only, the pipeline has a short *selection mask* phase after the canvas. A sprite pass reads the same rows, keeps those whose object is flagged selected (the owner index kept by the join gives the entity), and draws their quads into the shared mask depth. The existing outline pass then draws its outline, and the gizmo goes on top. A game contains none of this: the pass only exists in the editor build of the graph.

![A selected ghost with the outline drawn around its quad](./assets/cave-selected.jpg)

**Picking.** Clicking in the viewport finds the object under the cursor. For a mesh, the picker intersects a ray with its triangles. For a sprite the natural shape is a rectangle, but a sprite is usually mostly transparent: a ghost's rectangle is mostly empty air, and with rectangle picking the transparent corner of a foreground sprite swallowed clicks that were meant for the wall behind it.

So the sprites plugin registers a pick function with the content geometry registry. For a sprite it maps the hit point into the image and reads the alpha, and answers *hit*, *miss* or *use the box*. When the pixel is transparent the answer is a miss, and the click goes through to what is behind. Where sprites overlap, the nearest in draw order wins. We checked it live: a transparent area of a sprite selected the sprite behind it, and an opaque one selected itself.

## 8. Playing It: A Blueprint Character

A level that can only be looked at in an editor is half a game, so the cave got a character: a beetle (the art packs have no hero) that walks, turns to face the way it walks, jumps, and is followed by the camera.

![The cave in a running game: the beetle mid-jump, the camera following it](./assets/cave-played.jpg)

The work is split the way a 3D character is split in Pulsar: input and decisions in a Blueprint, motion in native code.

- **Input.** Two input actions, `Move` (a 1D axis on A/D and the arrow keys) and `Jump` (Space, W, up), in an input map. Nothing about them is 2D.
- **The Blueprint.** A `Player2D` class carries the sprite, a rigid body, a box collider, a camera and the character component. Its graph handles two events. *On Move triggered* writes the axis value into the character's `move_input` and flips the sprite to face the direction; *On Move completed* writes zero. *On Jump triggered* sets `jump`. That is all the gameplay the graph holds, and changing how the beetle feels is an edit to the graph or to the component's properties.
- **The component.** `Character2D` lives in the physics plugin. Before each physics step it sets the body's horizontal velocity from `move_input` and `walk_speed`, and, if a jump was asked for and the body is on the ground, its vertical velocity to `jump_speed`. After the step it decides whether the body is on the ground from its contacts (one whose normal is within about 53 degrees of straight up counts), and it clears the jump request: a jump pressed in the air is dropped rather than kept for the landing.
- **The camera.** The class's camera is orthographic, with a half-height of 7 world units (the editor shows 10), so the beetle is a readable size. The character component places it every step: centred on the character, slightly above it, and then clamped so that the view rectangle stays inside the level's bounds. Near a wall the camera stops and the beetle walks towards the edge of the screen; at the top of a jump the camera rises only as far as the ceiling allows. You do not see past the end of the map.

Two things went wrong on the way, and both are worth knowing.

The cave's floor collider had been placed for an early version of the level and covered about a quarter of its width; the rest of the floor was art with nothing under it. The gems, once we made them dynamic, fell through the gap. The floor now spans the level, with walls at both ends.

The second was quieter. The input axis reaches a Blueprint as a 64-bit float, and `move_input` is a 32-bit one. The graph wired one to the other, compiled and ran: the *Move* event fired on every frame the key was held, and the character never moved, because the property never received the value. An explicit conversion node fixed it. The compiler should refuse that wire or insert the conversion itself, and that is on the list to fix.

## 9. What It Costs

We measured the cave and, in the same editor session, the 3D level (a cathedral interior) that ships as the template. Both were open in the editor, drawing at the editor's own presentation rate, and recorded with the profiler's GPU timers and frame scopes.

![The 3D level in the same editor: a cathedral with lit candles, stained glass and a deferred, ray-traced lighting stack](./assets/cathedral.jpg)

**The 2D cave, 141 objects:**

| Pass | GPU time per frame |
|---|---|
| Radiance cascades (distance field and cascades) | 1.35 ms |
| Sprite cull and sort | 0.58 ms |
| Sprite batch (the draw) | 0.45 ms |
| Lighting composite | 0.13 ms |
| Selection mask (editor only) | 0.04 ms |
| **GPU frame, mean** | **3.68 ms** |

The CPU side of the frame (the `helio_frame` scope) was about 2.3 ms.

**The 3D cathedral:** GPU frame mean 21.0 ms (median 19.0, 95th percentile 38.2), CPU frame about 4.2 ms. The biggest passes were the deferred lighting at 3.05 ms, the radiance denoiser at 1.66, the radiance cache at 1.62, the reflection lighting at 1.43, pixel history at 1.41 and the G-buffer at 1.34.

Read these carefully.

- The two levels do not do the same work, and the comparison is not a contest. The cathedral is traced global illumination with denoisers and reflections; the cave is a quad per sprite. The point is that both run through the same graph, the same profiler and the same editor, and that a 2D level's cost is the sum of its few passes.
- Lighting is the largest part of the 2D frame. The sprites themselves, cull plus draw, were about 1 ms. The radiance cascades take more than all the sprite work together, because their cost is per pixel of the light texture, not per sprite or per light.
- Neither level was presenting at the display's refresh rate. The editor drew both at about 8 Hz while keep-rendering was on, and we did not find out why. A GPU frame time measured at that rate comes from a GPU that is mostly idle, and clocks may differ from a sustained load; the 3D level's spread (median 19 ms, p95 38 ms) may partly reflect that. So the numbers are the cost of a frame as the GPU executed it, and not a statement that the editor sustains `1000 / 3.68` frames per second. We have not run either level at a sustained uncapped rate.
- 141 objects is small. A game scene of a few thousand sprites would stress the cull and the sort more, and we have not measured one. By the design, the draw count does not grow with the sprite count, and the GPU work does.

## 10. What We Have Not Verified

A post that says only what works is an advertisement, so here is the rest.

- **Playing a `.level2d`.** We ran the cave as a game from the editor (Build & Run) and drove the character with injected key presses: it walked both ways and jumped, and the camera followed it. The clamp at the edge of the map is unit tested, but we did not capture the camera stopped at a wall. We did not play it by hand for any length of time, and we did not tune the jump. Play in the editor's own viewport was not tested.
- **Packaging.** The included levels list drives what is cooked, and the code is tested. We have not run a packaged build that contains a `.level2d`.
- **Scripts that load levels.** The Blueprint "Load Level" node's picker lists only `.level` files today.
- **Physics beyond the character.** The floor, walls, character and gems collide. Nothing hurts the beetle, the creatures are not physics bodies, and the pickups are only props.
- **The camera on other screens.** The side limits of the camera clamp are computed for a configured aspect ratio (2.39:1, the screen we tested on). A window of another shape could show a sliver past the edge until the clamp reads the real one.
- **Sustained rate.** Section 9.
- **Per-level ambient.** The ambient colour is a plugin setting, not a per-level one.
- **The lighting toggle.** We tried to capture the cave with lighting switched off for a comparison picture, and the capture was identical to the lit one, so there is no such picture here. Either the toggle does not reach this pipeline or the capture did not honour it; we have not looked into which.

## 11. Looking Back

What made this tractable was not a 2D renderer. It was that every seam in the engine was already a registration: a level kind, a camera, a render pipeline, a row layout, a pick function, an outline mask. A 2D game needed new content for each seam and, almost nowhere, a change to the seam itself. The exceptions were small and each one is a general improvement: the editor flag for effects that should not run while editing, the pick function that can say "miss", and the included levels list. The playable character was the same story: an input map and a Blueprint of the kind a 3D character uses, and one small native component in the 2D physics plugin.

What we expect to change next is the unglamorous part: a camera clamp that reads the window, a Blueprint compiler that refuses a silent float narrowing, a packaged build of the cave, and a sustained, uncapped measurement of a scene with thousands of sprites.

## 12. Credits

- SpritePilot, for the free CC0 pixel art packs used in the cave: [spritepilot.com](https://spritepilot.com/free-game-assets). The screenshots are renders; no asset files are redistributed with this post.
- Alexander Sannikov, for radiance cascades, and the [radiance-cascades.com](https://radiance-cascades.com) reference implementation our compute passes were ported from.
