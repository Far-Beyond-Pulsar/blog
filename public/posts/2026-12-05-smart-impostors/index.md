---
title: "Smart Impostors: Drawing Distant Meshes from a Baked Atlas by Ray Marching"
date: "2026-12-05"
author: ["tristanpoland"]
tags: ["rust", "helio", "impostors", "foliage", "octahedral", "ray-marching", "shadows", "rendering", "pulsar"]
description: "How Pulsar draws far away meshes from a baked octahedral atlas: the view layout, how an asset is prepared, the switch rule shared by every culling pass, the ray march that writes real G-buffer surfaces, shadows, the settings and debug views, and a forest running on it."
thumbnail: ./assets/thumb.png
---

A forest is the hardest thing we ask a renderer to draw. Every tree is a few million triangles of thin, alpha-cut leaves that overlap in depth, move in the wind, and have to be shadowed by the sun and lit by the sky. A few hundred of them fill the screen, a few thousand fill the view, and past a certain distance a tree covers less area than the triangles it is built from. At that point the geometry is almost entirely wasted: nobody can see the triangles, and the renderer still has to cull them, rasterise them, shade them and, worse, draw them again into every shadow cascade.

This post describes our answer, as it stands today. A mesh with impostors switched on is photographed once, from a grid of directions, into an atlas that stores for every texel its colour, its depth, its surface normal and its material. When the mesh is small on screen the renderer stops drawing its triangles and draws a box instead. Each pixel of that box marches a ray through the atlas, finds the surface the baked views describe, and writes a real G-buffer surface and a real depth, so the rest of the frame (lighting, shadows, global illumination, temporal resolve) cannot tell the difference between a tree and its stand-in. We call the result a smart impostor to separate it from a flat billboard, which is a picture, and from the impostors of older engines, which are pictures with a depth offset.

We wrote it for the forest case, but nothing in the design knows what a tree is. The same atlas draws rocks, buildings, bushes and anything that is rigid, which is why the system lives in the meshes plugin and not in the foliage code.

This is a description of a working system and of its limits. The forest that drives it runs well in the editor today, and section 13 shows it. Where something is not built, the post says so.

> [!IMPORTANT]
> Every figure in this post was measured on one RTX 4090 in a Windows machine that was also running other programs, in release builds of the engine. The milliseconds describe that machine. We label the conditions of each number, and where we have not measured something we say that instead of estimating it. Images are captures from the engine, from the editor's viewport or from its test harness.

## 1. Why Not Just Use Level of Detail

An engine already has a way to draw things cheaply when they are far away: level of detail. Replace the mesh with a simpler mesh. For a rock or a wall that works well, because simplification keeps the silhouette and discards detail nobody could see.

Foliage breaks the assumption. A tree's leaves are not a surface. They are thousands of small, separate cards, and each one is an island: it shares no edge with the card next to it. A mesh simplifier collapses edges, so a mesh made of islands has few edges to collapse and nothing to merge. Remove half the leaves and the tree loses half its density. Merge leaves into larger ones and the tree grows opaque. The coverage of the canopy, the thing the eye reads from far away, does not scale with triangle count.

Our own virtual geometry system is a good test of this. It draws clustered, hierarchical level of detail and is excellent on solid meshes, but on the trees we tried its coarsest cuts still show between 18 and 88 percent of their triangles, depending on the tree, because the hierarchy cannot simplify what has no shared edges. On one tree of 1.68 million triangles the simplifier stopped at about 104 thousand, because nearly all of the geometry was floating leaf islands, and on another, of 365 thousand triangles, at about 146 thousand, with most of the vertices locked.

The usual escape is to give up on triangles at a distance and draw a picture. The question is what picture. A single billboard facing the camera is cheap and obviously flat. A set of billboards, one per viewing angle, is better but pops when it switches and has no depth, so it cannot sit correctly in a scene full of other trees. What we want is a representation that costs a roughly fixed amount per pixel it covers, whatever the triangle count of the original, and that is correct enough in depth, lighting and shadow to be mixed freely with real geometry.

## 2. Prior Work, and What We Took

The idea that an image can stand in for geometry is older than real-time rendering of forests. Maciel and Shirley described textured clusters standing in for groups of objects in 1995, in *Visual Navigation of Large Environments Using Textured Clusters*. Schaufler and Stürzlinger built dynamically generated impostors as an image cache for virtual reality in 1996, and Schaufler's nailboards (1997) added a depth value per texel so that an impostor intersects the geometry around it correctly. Tom Forsyth wrote up runtime-refreshed impostors as used in a shipped game, StarTopia, in an article from 2001, [Impostors: Adding Clutter](https://tomforsyth1000.github.io/papers/gem_imp_filt.html). Those impostors are rendered at runtime and reused for a few frames, which is a different trade from ours: ours are baked once and used for as long as the mesh does not change.

The nearest relative to our ray march in the academic literature is Eric Risser's [True Impostors](https://developer.nvidia.com/gpugems/gpugems3/part-iv-image-effects/chapter-21-true-impostors), in GPU Gems 3. A billboard's pixel shader casts a ray through volumes stored in textures, so that the billboard shows the right thing from any angle. Bruneton and Neyret's 2012 paper, [Real-time Realistic Rendering and Lighting of Forests](https://doi.org/10.1111/j.1467-8659.2012.03016.x), is the strongest published treatment of forests specifically: nearby trees as depth fields with light fields, a distant forest drawn from shader maps on the terrain, and a seamless transition between the two.

The best-known and most openly documented production implementation of octahedral impostors that we found is Epic Games', through Ryan Brucks' Impostor Baker. Epic's [documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/impostor-baker-plugin-in-unreal-engine) describes full-sphere, upper-hemisphere and traditional billboard impostors, blending of the three nearest captured frames, and parallax modes. An [80 Level article from April 2018](https://80.lv/articles/impostor-baker-for-ue4) introduces the plugin and credits Brucks as its creator, and its [source](https://github.com/ictusbrucks/ImpostorBaker) is public. Brucks' GDC 2018 talk, announced as [a session on realistic foliage impostors and forest rendering](https://www.gamedeveloper.com/art/make-like-a-tree-and-leave-time-at-gdc-2018-for-this-talk-on-ue4-foliage-rendering), covered pixel depth offset for shadows and intersections and a more expensive ray-marched variant. We did not find a way to say what any shipped title does in its distance bands, and we are not going to guess. We also did not call anyone the first: the octahedral layout we use is a long way downstream of the 1990s work above, and Epic's is the most widely used implementation of it that we know of.

The design that came closest to what we wanted is [SmartImposter](https://github.com/SamG-Coder/SmartImposter), an open source (MIT licence) Rust and Vulkan forest renderer that draws millions of plants from octahedral impostors whose parallax is evaluated by hardware ray tracing. A [WebGPU version](https://github.com/SamG-Coder/SmartImposter-WebGPU) of it exists as well. We took several things from SmartImposter's design, and they are the reason this system is called by the same word. The view mapping, the cropping of every frame to what the mesh can cover, the coverage-weighted mip chain, the "shell" of solid behind each baked surface, the rule that only a free-to-solid crossing counts as a hit, the stochastic choice of one view and one coverage test per crossing, and the idea of storing the spread of the normals so that foliage can be lit properly are all in its README and shaders, and our shaders keep its copyright notice where they follow its code.

We differ from it in the part that matters for an engine. SmartImposter intersects an axis-aligned box with a ray tracing shader, which needs ray tracing hardware and a ray tracing pipeline. Ours rasterises a proxy box and marches in the fragment shader, which runs on any GPU the rest of the renderer runs on, writes depth and G-buffer data like any other geometry, and works in the shadow pass and the visibility passes that the rest of the engine already has. The bake is also ours: it traces our own bounding volume hierarchy in a compute shader and evaluates our materials with the same evaluator the engine's ray tracer uses, so material graphs, cut-outs and textures are captured as they are drawn.

We have not copied any image from either repository into this post.

## 3. The Idea in One Page

An impostor atlas is a grid of 12 by 12 orthographic photographs of a mesh. Each photograph looks at the mesh from a direction on the upper hemisphere (for a rooted mesh) or the whole sphere (for anything else), and the directions are laid out so that neighbouring cells of the grid are neighbouring directions. A photograph is not just a colour. It stores depth, coverage, normal, roughness, metallic, transmission and ambient occlusion, one value of each at every texel.

At runtime the renderer decides per instance, per view, whether it should draw triangles or the atlas. For an instance that takes the atlas, nothing is drawn at the mesh's own geometry. A box that encloses the mesh is drawn instead. In every fragment of that box the shader builds the ray from the eye through the pixel, converts it into the frame of one of the three photographs nearest to the viewing direction, and walks it through the box in a few tens of steps, comparing the ray's depth with the depth stored in the photograph. At the first place the ray goes from free to inside, it refines the crossing, reads the other maps there, and writes them to the G-buffer along with the depth.

Three properties follow from this, and the rest of the post is about how they are kept.

First, the cost per instance depends on how many pixels it covers and not on its triangle count: to first order, a tree of two million triangles and one of two thousand cost the same when each covers 50 pixels. Second, because the box writes true depth and the march honours the surface, impostors sit correctly among other impostors, among real trees, and among the terrain. Third, because the output is a G-buffer, the lighting pass has nothing to know: sun, local lights, sky, probes and reflections shade it exactly as they shade a mesh.

| Stage | What happens | Where it lives |
|---|---|---|
| Turn it on | A switch on the mesh asset seeds a property on each instance | Mesh asset settings and the static mesh component |
| Prepare | Views are traced by a compute shader, materials evaluated, texels filtered, mips built, off the frame | The meshes plugin: bake crates and the preparation thread |
| Store | One file beside the mesh, or the capped cache | The impostor store |
| Choose | One function of projected size decides per view | The mesh API's representation contract |
| Draw | A box per instance, one march per fragment, into the G-buffer | The `ImpostorGBuffer` pass |
| Shadow | Rays against the triangles, or the same march into the sun's far shadow faces | The sun ray pass, or the impostor shadow drawer |

## 4. The Octahedral View Layout

How do we choose the directions of the photographs? We want a set that covers the sphere (or the hemisphere) evenly, and we want the cell to look up for a direction to be cheap and to give the three nearest photographs without searching.

The octahedral mapping does both. Take a unit direction $d$ and normalise it by its L1 norm, which puts it on the surface of an octahedron:

$$
\hat d = \frac{d}{|d_x| + |d_y| + |d_z|}
$$

The upper half of the octahedron projects to the square by dropping $y$: the point is $(\hat d_x, \hat d_z)$, remapped from $[-1,1]$ to $[0,1]$. The lower half is unfolded into the corners, with the signs reflected:

$$
p = \begin{cases}
(\hat d_x,\ \hat d_z) & \hat d_y \ge 0\\[2pt]
\big((1-|\hat d_z|)\,\operatorname{sgn}\hat d_x,\ (1-|\hat d_x|)\,\operatorname{sgn}\hat d_z\big) & \hat d_y < 0
\end{cases}
$$

The decode is the same arithmetic run backwards. Because an octahedron's faces are flat and equal, the grid cells of the square are cells of nearly equal solid angle, which is not true of a latitude-longitude layout, whose cells bunch together at the poles.

A mesh that stands on the ground is never looked at from below, and storing views from below would spend a third of the atlas on directions that never occur. For those meshes the atlas uses the hemi-octahedral layout, which keeps only the upper half and rotates the square by 45 degrees so that all of it is used:

$$
u = \tfrac12\,(\hat d_x + \hat d_z) + \tfrac12,\qquad v = \tfrac12\,(\hat d_x - \hat d_z) + \tfrac12
$$

with $d_y$ clamped to zero before the normalisation. Meshes that are rooted use this by default (`Hemisphere`), and everything else gets the full octahedron (`Sphere`). Both live in `helio-impostor-format`, and the encode and decode exist twice, in Rust for the baker and in WGSL for the draw, with a test that checks that they round-trip over a few hundred directions on the sphere.

An atlas of $N \times N$ views, $N = 12$ by default, places a view at each grid point: the view $(i, j)$ looks at the mesh from direction $f(i,j) = \operatorname{decode}\big(\tfrac{i}{N-1}, \tfrac{j}{N-1}\big)$. A viewing direction $d$ lands between grid points, at $a = \operatorname{encode}(d)\,(N-1)$. The four grid points around $a$ form a square, and we split it on its diagonal, so the three corners of the triangle that contains $a$ are the three views that surround the direction. Their barycentric weights come directly from the fractional part $f = a - \lfloor a \rfloor$:

$$
w = \begin{cases}
(1-f_x-f_y,\ f_x,\ f_y) & f_x + f_y < 1\\[2pt]
(f_x+f_y-1,\ 1-f_y,\ 1-f_x) & \text{otherwise}
\end{cases}
$$

Those three views and their weights are all the information the renderer needs to turn a direction into photographs. Section 8 explains why we then use only one of the three at a time.

Each photograph is orthographic, looks along the negative of its direction, and is the square view of the mesh's bounding sphere. The basis of the view uses world up as its up, except for the one view that looks straight down, where the up vector would be degenerate and the basis switches to $-z$. Because every frame sees the same bounding sphere at the same scale, a texel is the same size in every view, a fact the march relies on.

:::gallery
![The colour map of an atlas of a tree, 12 by 12 views of the upper hemisphere; each cell is one orthographic view of the tree](./assets/atlas/atlas_colour.jpg)
![The depth and coverage map of the same atlas, displayed with depth in red and coverage in green, so a texel with no surface is dark](./assets/atlas/atlas_depth_coverage.jpg)
:::

## 5. What an Atlas Holds

An atlas is four RGBA8 textures of the same size, which hold the surface in these channels.

| Map | Red | Green | Blue | Alpha |
|---|---|---|---|---|
| Colour | $\sqrt{\text{albedo}_r}$ | $\sqrt{\text{albedo}_g}$ | $\sqrt{\text{albedo}_b}$ | ambient occlusion |
| Depth | depth along the view, $-1$ to $1$ radii | coverage | unused | unused |
| Normal | octahedral object-space normal, x | normal, y | unused | unused |
| Surface | normal spread | roughness | metallic | transmission |

Albedo is stored as its square root so that eight bits go further in the dark, and squared again when it is read. The normal is stored object-space and octahedrally encoded, which is why the view layout and the normal encoding share their arithmetic. The surface map's red channel is the interesting one, and it exists because of leaves.

A leaf texel in a distant view covers many leaves, each with its own normal. Averaging the normals gives a vector shorter than one, because normals that disagree cancel, and the length of the average tells you how much they disagree. Lighting that average as if it were a single surface normal makes the foliage too dark: in our tests, lit that way, a tree came out at 0.74 of the luminance of the same tree drawn with triangles. We store the average and its length, and at runtime draw one normal per sample from the cone of directions that has that average, which brings the luminance ratio to between 0.98 and 1.05 on two trees. Section 8 shows the draw.

:::gallery
![The normal map of the same atlas: object-space octahedral normals, colour coded](./assets/atlas/atlas_normal.jpg)
![The surface map of the same atlas: normal spread, roughness, metallic and transmission](./assets/atlas/atlas_surface.jpg)
:::

### 5.1 Cropping, Resolution and Mips

A mesh does not fill its bounding sphere, and a tree fills a tall narrow part of it. Storing a square frame for every view wastes most of the texels on empty space. Instead the baker finds how far the mesh reaches from the sphere's centre in any view and crops every frame to that reach, rounded up to whole blocks of the coarsest mip level, with a margin. A mesh that fills its sphere gains nothing from the crop, and the sizes below are those of uncropped frames.

How many texels a frame gets follows the size of the mesh. By default a texel is 5.5 centimetres on the mesh, so that a large tree and a small shrub are equally sharp at the same distance, and the frame is capped at 448 texels, which is what a 16 m tree asks for. A project can instead give every mesh the same frame size, and the forest in section 13 does that with 256. The mip chain continues while a level is at least eight texels across and a multiple of four, so that every level is made of whole compression blocks.

On disk an atlas is the four RGBA8 maps as they came out of the bake. At a 256 texel frame that is $12 \times 12 \times 256^2$ texels at sixteen bytes each, 144 MiB for the top level and 192 MiB with the mips, and at 448 it is about three times that.

On the GPU it is block compressed: colour and material as BC7, depth with coverage and the normal as BC5, and the material map starting one level coarser, which is 3.25 bytes a texel against 16. A 256 texel atlas then takes 39 MiB of video memory. The compression happens as the file is loaded, so the files did not have to change, and a device that cannot sample BC formats keeps the raw maps.

The mips are not box filtered. Averaging the depth of a texel next to an empty one gives a depth that belongs to neither, so every level is built weighted by coverage: a texel with no surface contributes nothing, and its neighbours' colour, depth and normal are averaged only among the texels that have surface. The same averaging applies to the normal: the more the normals that went into a coarser texel disagree, the shorter their average, so the spread channel matters more at the coarse levels, which is where distant foliage is read from.

After the mips are built the edges of each level are dilated outward by up to eight texels. Bilinear filtering at the edge of a leaf would otherwise blend in the background colour, which gives the characteristic dark fringe of an alpha-cut object, and dilation lets the filter read a plausible colour a texel past the silhouette.

## 6. Turning It On and Preparing the Asset

### 6.1 The Switch

The editor's way to turn impostors on is a setting on the mesh asset. The mesh's details panel carries it, in the same way that the setting for virtual geometry is carried. When an instance of the mesh is placed in a level, the asset's setting seeds a property of the static mesh component, `impostor`, and from then on the instance's own property decides, so a level can turn impostors off for one tree or on for a mesh whose asset left them off.

Switching it on starts the whole chain with no further action. A host in the meshes plugin follows the change journal of the scene, and for every instance that wants an impostor it loads the stored atlas if one is current and asks for one to be made if none is. Until it is ready the mesh draws as it did before, so nothing about a scene changes while the work runs, and a mesh whose atlas could not be made keeps drawing triangles and raises a finding in the Problems panel with the reason.

### 6.2 Preparing

Some assets need data made from them before they can be used at full quality, and an impostor atlas is one. We call making it *preparing* the asset, and it is a system of the engine, not of the impostors: a plugin declares what an asset still needs, and an asset that needs nothing costs nothing. Virtual geometry is prepared the same way.

Only two things prepare: the editor and packaging. A packaged game never bakes an atlas, and a player's machine never pays for one. Packaging asks about every asset it is about to ship, prepares what is missing, and fails with the reason if something cannot be prepared.

The work runs on a thread of its own. Each job is an editor task with its own progress and log, so you can see what is being made and why it is taking as long as it is. The bake builds a small scene holding the one mesh, with its materials and streamed textures loaded the way a level loads them, and drives the GPU from there. No viewport frame records bake work, and the speed of a bake is not tied to the frame rate of anything on screen. That matters more than it sounds: driven back to back, two grass meshes of 8,090 and 13,140 triangles bake in about 1.2 seconds each, where the same meshes took 18 to 85 seconds when batches advanced with the viewport's frames. A test imports a torus and prepares it end to end, 28.9 million texels, in 4.6 seconds, and asking again takes 0.3 seconds and starts no task. The first bake of a session also waits for the material programs to compile, about 20 seconds in our forest.

A bake that is interrupted carries on. Accepted batches are written to the project's capped cache every couple of seconds, checked against the mesh, the options, the materials and the textures, and removed once the atlas is saved, so closing the editor halfway through loses about two seconds of work.

### 6.3 Where an Atlas Lives

An atlas is large, so where it is stored matters. It is not embedded in the `.mesh` file, because every load of the mesh would then read the whole file, atlas included, even for a mesh that is only ever drawn near.

An atlas is a separate file next to the mesh: `tree.mesh.impostor` holds the atlas for the mesh's own materials, and `tree.mesh.<variant>.impostor` holds one for each set of materials that an instance assigns over them. The files are part of the project and ship with the mesh when the game is packaged. Where a file cannot be written next to the mesh (a generated mesh, a source format that has not been imported, a read-only folder), the atlas goes to the project's capped cache, whose size is a declared limit like every other thing the engine writes to disk.

A file begins with the `PIMP` marker, a format version, and an identity of three parts.

| Part | Covers | Changes when |
|---|---|---|
| shape | the geometry, the sections, the baker and format revision | the mesh is edited or the baker changes |
| content | the shape, the slots, and the file the atlas belongs to | the above, or the slot assignment changes |
| materials | the definitions of the materials and the bytes of the files they read | a material or one of its textures changes |

The editor accepts a stored atlas only when its content and its materials both match, and it prepares a new one when a material it was baked from changes: an impostor that outlived a change of leaf texture would show the old leaf until someone noticed. A packaged game has no source materials to compare against, so it checks the shape and the baker only and uses the file that shipped.

Loading is spread out so that an atlas arriving does not cost a frame. Its textures go to the GPU a few megabytes at a time, the mesh keeps drawing its triangles until the last part is up, no copy is kept in main memory afterwards, and every renderer on the device shares the one set of textures.

### 6.4 The Bake

An atlas is made on the GPU, by a compute shader. The CPU builds a bounding volume hierarchy of the mesh (a binned surface-area-heuristic build) and plans the views; the GPU traces the primary rays of a batch of texels through that hierarchy with a software walk, evaluates the materials at the hits and filters the result into texels. Only the finished texels are read back to the CPU, which builds the mip chain.

By default there is a 12 by 12 grid and three sub-samples per texel on each axis, nine rays per texel. The bake can also trace occlusion rays from each hit into the mesh itself, which darkens the inside of a crown, but the default is none: the geometry the impostor takes over from has no such term, and the frame's own global illumination and ambient occlusion apply to both, so an unoccluded atlas is the one that matches.

Two parts of the bake exist because the thing being baked is foliage.

**Cut-outs.** A ray that reaches a leaf texel the material rejects (alpha below its threshold) has not hit anything. The bake traces such a ray on from the rejected hit and tries again, layer after layer: a ray through forty overlapping sheets with holes in each must find the first sheet where it does not pass. Each layer costs a trace, a material evaluation and a resolve whether or not any ray gets that far, so the shader reports the deepest layer that had a ray, later batches record only a few more than that, and only a batch that runs out is traced again with twice as many, up to 192.

**Materials.** The bake does not approximate the surface: at every hit it runs the material the way the engine's own ray tracer does, through one shared compute evaluator (`helio_mats::compute`), so the same graph produces the same albedo, roughness, metallic, normal and transmission in the bake as in the frame, normal maps and textures included. The evaluator is given explicit texture coordinate gradients, because a compute bake has no screen-space derivatives to take them from.

Textures are the part that could make a bake wrong without anyone noticing. A texture that has not finished streaming is a blurry low-resolution texture, and an atlas baked from it would carry that blur for ever. A batch is therefore accepted only when every level it read was resident both when it was sent and when it came back; otherwise the levels are requested and the batch runs again. A bake whose textures never reach the level it asked for gives up after two minutes without progress, saves no atlas and says why.

## 7. Choosing an Impostor

Whether an instance is drawn from its triangles or its atlas is decided every frame, for every view, by a function of the projected size of the instance's bounding sphere. A sphere of radius $r$ at distance $d$ in a view $H$ pixels high whose projection has $P_{11} = 1/\tan(\varphi/2)$, with vertical field of view $\varphi$, has a diameter on screen of

$$
\text{size}_{px} \;=\; \frac{r\,P_{11}\,H}{d}
$$

pixels. The function the engine evaluates is the ratio of that to the switch size $S$ (512 pixels by default):

$$
\rho \;=\; \frac{r\,|P_{11}|\,H}{S\,d}, \qquad \text{an impostor draws the instance when } 0 \le \rho \le 1.
$$

Inside the sphere, the ratio is treated as enormous so a mesh around the camera never turns into an impostor; with no impostor switch set, it is negative and nothing switches; and an orthographic view does not use distance, because its pixels are the same size everywhere. For a tree of 9 m bounding radius in a view 1440 pixels high with a 60 degree vertical field of view the switch distance is about 44 m, and for a bounding radius of 16 m about 78 m.

The switch size is the one number that trades sharpness against geometry. A larger value hands over nearer the camera, so fewer trees are drawn from triangles, and an impostor larger on screen than its atlas frame looks softer than the mesh would. Our forest uses 640. The march reads the atlas a little finer than a strict one texel per pixel (section 8.2), which recovers much of the sharpness.

Here is the trade on one of our forest cameras, in the editor, with virtual geometry off so that everything nearer than the switch is drawn from full triangle meshes. The first frame switches at 256 pixels and the second at 640.

:::compare
![A tree beside the river with the switch at 256 pixels: far more trees drawn from their full meshes](./assets/switch/switch_256.jpg)
![The same camera with the switch at 640 pixels: only the nearest trees drawn from their meshes](./assets/switch/switch_640.jpg)
:::

| Editor viewport, RTX 4090, camera still | Switch 256 | Switch 640 |
|---|---|---|
| This camera: GPU frame, vertices submitted | 65.0 ms, 888 million | 23.8 ms, 189 million |
| A camera in the open meadow: GPU frame, vertices submitted | 38.5 ms, 449 million | 16.8 ms, 71 million |

Both frames hold the same forest, and the difference between them is hard to find by eye, while the geometry submitted falls by a factor of five or six. These figures are for comparing the two settings; they were taken partway through the performance work and are not the frame times of the engine as it is now.

### 7.1 One Function, Three Callers

There is one danger in a system where two representations draw a thing. A mesh that is drawn by both would be doubled; a mesh drawn by neither would vanish. The way to avoid both is for the callers to ask the same question of the same data. The function above is a WGSL function in the mesh API (`mesh_impostor_switch_ratio`), and it is called by:

- the geometry cull, which skips instances that the function says an impostor takes;
- the impostor cull, which draws exactly the instances the same function says it takes;
- the cluster cull of virtual geometry, which skips them when a virtual geometry instance has an impostor ready.

Both culls evaluate it against the same camera, at the same bounds, in the same frame, so an instance has exactly one drawer in a view. The virtual geometry instance is marked in a bit the instance derivation sets by looking up whether an impostor is ready for it (`VG_INST_IMPOSTOR`), and the cluster cull consults it. An instance outside the root space, and the copy of an instance seen through a portal, keep drawing their clusters.

Sharing the function has a second benefit that matters for shadows, covered in section 10: the shadow pass can ask what a given receiver would draw at a given distance without maintaining a second copy of the rule.

### 7.2 Transitions and What the Cull Does Not Do

The hand-over is instant by default. A project can set a dissolve band, a range of sizes just outside the switch in which the mesh and its impostor are both drawn and each pixel belongs to exactly one of them by an ordered dither, shifted per instance so neighbouring trees do not dissolve in step. Every drawer evaluates the same integer arithmetic, so no pixel is drawn twice or left out. The band costs both representations while a tree is inside it, so it is off unless asked for. There is also a draw distance, past which an impostor is not drawn at all.

The impostor cull is a compute pass over every section row of every instance that has an impostor, and it tests the frustum, the draw distance and the switch rule. It does not test occlusion: a tree behind a hill is still marched where the hill's pixels will overwrite it. Section 14 lists this.

## 8. The March

### 8.1 The Proxy

An impostor is drawn as the bounding box of its baked mesh, padded by a texel, as twelve triangles per instance drawn from a list the cull wrote. The vertex shader transforms the box's corners by the instance's own transform, with the mirror case handled by flipping the winding, and passes the box point in mesh space to the fragment.

The fragment shader's job is to find, along the ray from the eye through this pixel, the surface the atlas stores. If it finds none the fragment is discarded, and the box leaves no trace; that is how a leafy tree has holes. If it finds one, it writes the depth of the hit with `frag_depth`. This costs early depth testing for the box, which is a real expense and one we list in the limits.

### 8.2 Setting Up the Ray

The ray is built in mesh space, the space the atlas is defined in: the eye, and the direction from the eye to the box point, transformed back through the instance's transform and its coordinate space. For an orthographic view (a shadow face, for instance) the direction is the view's forward direction and the origin is placed behind the box by four radii.

The pixel's size at the mesh is the distance to the mesh centre times the angular size of a pixel,

$$
\text{footprint} = \frac{2\,\|e - c\|}{|P_{11}|\,H},
$$

and the level of the atlas to read follows from how many texels that footprint spans, with a bias:

$$
\ell = \operatorname{clamp}\!\Big(\log_2 \frac{\text{footprint}}{\tau} + b,\ 0,\ \text{mips}-1\Big),\qquad \tau = \frac{2R}{\text{square}}, \quad b = -0.75.
$$

The negative bias reads finer than one texel per pixel and lets the temporal resolve deal with the extra detail. Colour, normal and material are blended between the two levels around $\ell$, so there is no step in sharpness as a tree moves away, while the depth march stays on the nearest whole level. A distant tree reads a coarse level and samples a smaller area of memory, which is both cheaper and less aliased. The level is chosen once per fragment, not per step.

### 8.3 Picking a View

Blending the three nearest photographs is what other implementations do for the colour of a fragment, and it ghosts: the blend of a leaf seen from two directions is two half-transparent leaves. We pick one. The three weights $w_i$ from section 4 are sharpened to $w_i^4$ and normalised, and a random number picks one of the three views with that probability. Near a view, its weight dominates and the pick is nearly deterministic; between views, the pick varies from pixel to pixel and from frame to frame. A single frame has a little noise at transitions, and the temporal resolve that the frame already runs averages the picks of successive frames into a smooth blend without any ghost in any single frame.

The random numbers are a hash of the pixel, the frame number and the instance. A second one draws the coverage threshold, and a third and fourth draw the normal. All four are fresh each frame for the G-buffer, which is what lets the temporal resolve integrate them.

### 8.4 Walking the Depth

In the frame of the picked view, the ray is a line in a box whose $x$ and $y$ run from 0 to 1 across the photograph and whose $z$ is depth in bounding radii, positive towards the viewer. Position along the ray is linear in $t$, so the ray is $s(t) = s_0 + t\,\Delta s$ in those coordinates, computed once per fragment.

A point $s$ is solid in this view when it lies behind the stored surface and in front of its back face:

$$
\text{solid}(s) \iff \text{coverage}(s_{xy}) > 0 \ \wedge\ s_z \le z(s_{xy}) \ \wedge\ s_z \ge z(s_{xy}) - \sigma, \qquad \sigma = 0.3.
$$

The last term is the shell. A photograph records only the surface nearest to its camera, so behind a leaf it knows nothing. Treating everything behind the leaf as solid to the back of the bounding box would make the leaf a long extruded wall seen from the side; treating it as nothing would let rays that pass the leaf's edge slip through without hitting at a grazing view. We give each surface a thickness of 0.3 of the radius: thick enough that a ray at a grazing angle that would otherwise pass between samples is caught, thin enough that it cannot make walls. The thickness differs from SmartImposter's: on three trees, a shell of 0.3 raised coverage by 2 to 5 percent against 0.12 with equal or lower coverage error, so we use the thicker one.

The march takes between 6 and 64 steps, and the count adapts to the ray: enough that no step crosses most of the shell in depth, and enough that no step crosses more than two texels sideways:

$$
n = \operatorname{clamp}\!\left(\left\lceil \max\!\Big(\frac{|\Delta s_z|\,(t_1 - t_0)}{0.8\,\sigma},\ \frac{\|\Delta s_{xy}\cdot \text{frame}_\ell\|\,(t_1 - t_0)}{2}\Big)\right\rceil,\ 6,\ 64\right)
$$

where $[t_0, t_1]$ is the ray's span inside the box, and $\text{frame}_\ell$ is the frame size in texels at the level read.

Much of a tree's box is empty, and a march through empty space costs as much as any other. For every view the atlas therefore carries the rectangle of the frame that has any coverage and the range of depths in it, and the ray's span is cut to that small box before the first texture read. A ray through an empty corner costs one buffer read instead of a march.

A surface is only where the ray goes from free to solid, in that order, after the first step. A ray that enters the box already behind the stored depth would otherwise hit the side walls of the extruded silhouette, a wall that does not exist. At a crossing the march refines the position with six steps of bisection between the last free and the first solid sample, so the final position is accurate to $1/64$ of one step, and then reads the atlas there.

The final test is coverage. The coverage channel at the hit is a number between 0 and 1: the share of the texel's sub-samples that found a surface. A texel on the edge of a leaf is half covered. We draw a threshold $\theta = 0.03 + 0.94\,\xi$ for a random $\xi$, and the hit counts only if the coverage exceeds $\theta$. The fragment is therefore discarded for a half-covered texel half the time, so a thin feature fades out through the proportion of the pixels that discard, and the temporal resolve turns that proportion into a smooth edge. The limits 0.03 and 0.97 keep the nearly empty and nearly solid cases from being decided by noise. If the test fails, the march continues along the ray, so a ray that passes through a half-covered leaf edge can still hit the leaf behind it.

### 8.5 The Normal

On a hit the march reads the four maps at the hit's coordinates and has the albedo (the colour map squared), the ambient occlusion, the roughness, the metallic and the transmission. For the normal, it decodes the stored average $\bar n$ and its length $\ell_n$ (the spread), and returns a direction drawn uniformly from the cap of directions around $\bar n$ whose mean is $\bar n$ itself.

A uniform cap with half-angle $\theta_{max}$ has the mean direction along its axis of $\tfrac12(1 + \cos\theta_{max})$, so for a cap that averages to length $\ell_n$ we need $\cos\theta_{max} = 2\ell_n - 1$. Drawing a direction on that cap, with $\xi_1,\xi_2$ uniform:

$$
\cos\theta = 1 - \xi_1\,(2 - 2\ell_n),\qquad \phi = 2\pi\,\xi_2,
$$

$$
n = \bar n \cos\theta + (e_1 \cos\phi + e_2 \sin\phi)\sin\theta,
$$

with $e_1, e_2$ a basis perpendicular to $\bar n$ (the Duff et al. construction, which the CPU reference shares). A texel with a spread of 1 returns its axis exactly. A texel of a canopy, whose normals disagree, returns something anywhere in a wide cap. Lit by the sun, the average over frames is that of the triangles' normals, which is why the luminance ratio against triangles comes out at about one rather than at 0.74. The cost is noise at one frame, which the temporal resolve removes. The `drawn_leaf_normals` setting turns the draw off and lights the axis instead, which is smoother and darker; it is on by default.

### 8.6 Into the G-Buffer

A hit writes what any mesh fragment writes. The albedo, the roughness (clamped to the engine's minimum of 0.045 so a baked zero does not produce a singular highlight), the metallic, the ambient occlusion, and the transmission, as an albedo-tinted transmission term, so a leaf lit from behind glows as an impostor as it does as a mesh. The normal is rotated back through the instance's normal matrix and coordinate space into the frame's space.

The depth written is that of the hit, not of the box, and the motion vector is computed the way geometry computes it: the hit point in mesh space is carried through the previous frame's transform and the previous frame's camera, and the difference of the two screen positions is the velocity, with a bit saying whether the instance itself moved. A tree that does not move writes the camera's motion alone. This is what lets the temporal resolve and any motion-vector consumer treat an impostor as a surface, not as a decal, and a moving camera does not make the impostor shimmer against geometry.

## 9. Where It Sits in the Frame

The impostor drawer is a node in the G-buffer phase, ordered before virtual geometry's raster, and it uses the G-buffer targets and the depth buffer that all the passes share, so no copy is made. After the G-buffer, nothing in the frame is specific to impostors.

The deferred lighting pass reads the G-buffer and shades an impostor pixel with the sun, the local lights, the sky and the global illumination, exactly as it shades a pixel from triangles. Screen-space ambient occlusion reads the true depth and normal the march wrote, so crowns darken between each other and at the trunks whichever way they were drawn. The ray-traced parts of the frame, global illumination and the sun's rays, trace the scene's triangles and not the atlas, so a tree drawn as an impostor still occludes and bounces light as the mesh it stands for.

The temporal resolve is what the per-pixel randomness of the view, the coverage threshold and the normal is designed for: it needs a history to be smooth, and the motion vectors above let it have one. An instance with both virtual geometry and impostors on is drawn by one of them in a view, by the rule of section 7.1. The impostor itself does not run a material. It reads the bake's result, which is why a changed material has to be prepared again (section 6.3), and why a material that animates is frozen at its baked state. A mesh with deforming or translucent materials gets a finding in the Problems panel rather than an atlas.

## 10. Shadows

A forest's shadows are as much of a problem as its trees. Where the hardware has ray queries, which is the default path, the sun is traced: from every surface in the G-buffer a few rays go to points of the sun's disk against the scene's acceleration structure, and their share that arrives is the shadow. The edge is hard where a shadow touches its caster and soft under a tall crown, with no depth bias and no shadow texel to alias. Leaves are cut out by their alpha as the raster cuts them.

The rays see triangles, whichever way a tree was drawn, so an impostor tree casts the shadow of its real mesh. That costs memory for the acceleration structure, one entry per distinct mesh and one instance per tree, but no draw. While nothing else asks for the sun's shadow maps, they are not drawn at all.

One lesson came with this. A ray is not a view, so texture streaming never saw it ask for anything, and the alpha of a leaf texture that no raster was sampling (its tree off screen, or drawn as an impostor) would drift to a coarse level where thin leaves read as holes. Leaf shadows came and went with where the camera had been. The rays now ask for the textures they cut out with, and the shadows stay put.

### 10.1 Without Ray Queries: Impostors as Shadow Casters

On hardware without ray queries, and for anything that samples the shadow maps (fog, transparent layers), the sun's cascades are drawn, and a tree 300 m away would still cost all of its triangles in a far cascade. So the impostor also casts the sun's far shadows: the shadow pass draws the same proxy box into a cascade's depth map, marches along the light's ray instead of the eye's, and writes the depth of the hit.

The condition under which an atlas may cast into a face is the interesting part, because an atlas is an approximation and a mesh must never be shadowed by its own approximation: the depth in an atlas has an error of a few texels, which as a shadow caster for the mesh itself would produce acne or leaking all over the tree. The pass therefore decides per face, on the GPU, and an instance casts through its atlas into a face only if all of these hold:

1. the face is orthographic, which is the case for the sun's cascades;
2. no receiver that reads this face can be a triangle of this instance. At the nearest distance from the eye at which any receiver could read the face (the cascade's own near boundary, less the instance's radius) the view already draws the instance as its impostor, tested with the geometry cull's own function;
3. a texel of the face is no finer than a texel of the atlas.

The second condition is the one that makes it work without a bias. If every pixel that reads the shadow of a tree is itself drawn as an impostor, a tree is never shadowed through its own atlas depth. Because the decision depends on distance from the eye and not on where the camera looks, cached shadow faces stay valid as the camera moves. For a shadow, the view of the atlas and the coverage threshold are hashed from the texel of the light plane and the instance, and not from the frame, so redrawing a cached face gives the same depth every time.

The cost is the reason to do it. Walking 900 frames through a forest of 1,840 trees on shadow maps at 2560 by 1440, with the setting toggled between interleaved runs, impostor casters took the 95th percentile of GPU frame time from about 52 ms to about 24 ms and the worst frame from about 101 ms to 47. The same walk also showed that a large cached face should not be redrawn in one frame, so a face whose casters exceed a triangle budget is now drawn a slice a frame into a back tile and swapped in whole.

There is also a third route, off in our forest, that leaves the atlas trees out of the cascades altogether and traces a ray from every surface towards the sun through the atlases themselves.

## 11. Settings

The system has one group of settings, Mesh Impostors, split into Selection, Quality, Bake, Memory, Shadows and Debug, and a switch on every mesh. These are the ones worth knowing; all are under `impostors.`.

| Setting | Default | What it does |
|---|---|---|
| `enabled` | on | Draw meshes that have impostors on from their atlas where they are small on screen |
| `switch_pixels` | 512 | The width on screen at or under which a mesh is drawn as its impostor |
| `dissolve_band` | 0 (off) | A band outside the switch where mesh and impostor dissolve into each other |
| `draw_distance` | 0 (none) | Past this distance impostors are not drawn |
| `drawn_leaf_normals` | on | Draw each sample's normal from the texel's spread, keeping foliage as bright as its triangles |
| `depth_shell` | 0.3 | How deep the solid behind a baked surface is, in bounding radii |
| `mip_bias`, `trilinear` | -0.75, on | How sharply the atlas is read, and whether levels are blended |
| `max_march_steps`, `refine_steps` | 64, 6 | The cost and precision of the march |
| `bake_views` | 12 | Views a side of the view grid |
| `bake_texel_cm`, `bake_max_resolution` | 5.5, 448 | Frame size from the mesh's size, with a ceiling (0: a fixed `bake_resolution`) |
| `bake_occlusion_rays` | 0 | Occlusion baked into the atlas |
| `atlas_compression` | on | Block compressed atlases on the GPU |
| `atlas_budget_mb` | 0 (none) | The most video memory atlases may take; meshes past it keep their geometry |
| `atlas_upload_mb` | 4 | How much of a loading atlas goes to the GPU in a frame |
| `cast_shadows` | on | Cast far sun shadows from atlases when shadow maps are drawn |
| `count_pixels` | off | Count marched fragments, shaded pixels and march samples into the frame statistics |

A change that a bake depends on prepares every atlas again, and the setting's description in the editor says so before you make it.

## 12. Seeing What It Is Doing

An effect that reconstructs surfaces in a shader needs ways to look inside it, because most of what can go wrong looks the same from outside: a tree that is a little too soft, too dark, too noisy, or simply gone. The renderer has a group of debug views for impostors. These are all from one camera above a larger forest we built to stress the system, with virtual geometry on for the near trees.

The representation view colours every pixel by what drew it, which answers the first question about any picture: am I looking at triangles or at an atlas? Blue is an ordinary mesh, green is virtual geometry and orange is an impostor. The switch band view beside it colours each instance by how wide it is on screen compared with the switch size, which shows where the hand-over is about to happen.

:::gallery
![Representation per pixel: the ground in blue, near trees in green as virtual geometry, far trees in orange as impostors](./assets/debug/representation.jpg)
![Switch band: each tree coloured by its width on screen relative to the switch size](./assets/debug/switch_band.jpg)
:::

The next two are about cost. March steps shows how many depth samples were taken at each pixel, over all the boxes there, and overdraw how many box fragments were marched. Both run from blue to red, and both are hottest along the far ridge, where boxes stack many deep. It is the picture of the occlusion culling we do not have yet.

:::gallery
![March samples per pixel, red where distant boxes stack up](./assets/debug/march_steps.jpg)
![Box fragments marched per pixel](./assets/debug/overdraw.jpg)
:::

Hit and miss separates pixels where a march found a visible surface (green) from those whose hits were all hidden (yellow) and those where every march missed (red), which is mostly the empty margin of each box. The picked view colours each pixel by which of the baked photographs it read, so the stochastic choice of section 8.3 shows as a fine speckle between neighbouring views.

:::gallery
![Hit or miss: visible hits in green, hidden hits in yellow, misses in red around each box](./assets/debug/hit_miss.jpg)
![The atlas view each pixel picked, one colour per view](./assets/debug/view_pick.jpg)
:::

The atlas channels can be shown one at a time, drawn in place on the trees that read them, and so can the level read, blue being the finest.

:::gallery
![The albedo the atlas holds, drawn in place](./assets/debug/albedo.jpg)
![The normals drawn from the atlas, colour coded](./assets/debug/normal.jpg)
![The atlas level each pixel read](./assets/debug/mip.jpg)
:::

Frame statistics sit beside them: instances drawn as impostors and as geometry, instances culled, atlases resident, pending and failed, their bytes, and with `count_pixels` on, the fragments marched, the pixels shaded and the samples taken.

## 13. In the Forest

The level behind this work is a river valley: a few thousand trees of alder, aspen, beech and hazel, grass clumps, ferns and shrubs, textured ground, one sun and a sky with clouds. Trees and grass have impostors on, 33 atlases in all. The project uses a switch size of 640, 256 texel frames, temporal super resolution at its balanced preset, virtual geometry off and the sun traced by rays.

![Standing in the meadow, looking into the forest](./assets/forest/walk.jpg)

![A young tree beside the river, drawn from its mesh, with the forest behind it](./assets/forest/grove.jpg)

![The river valley from above](./assets/forest/valley.jpg)

![A wooded slope seen from high up](./assets/forest/vista.jpg)

The 33 atlases take 1.26 GiB of video memory, 39 MiB each, where the same atlases uncompressed would take 6.2 GiB.

## 14. Limits and What Is Not Good Yet

**Memory and disk.** An atlas is 39 MiB of video memory at a 256 texel frame and about three times that at 448, for every distinct baked mesh and material set. There is no streaming of mip levels: an atlas is resident whole while it is used. The files are not compressed, 192 MiB and up per mesh, which is a lot to keep in a project.

**Softness.** An impostor is drawn from a fixed number of texels, so a mesh that covers more of the screen than its frame has texels is sharper as triangles. A switch size above the frame size, as our forest's 640 over 256, accepts that in exchange for drawing far fewer triangles.

**Transitions.** The switch is instant unless a dissolve band is set, and there is no hysteresis, so a tree can be seen to change representation as the camera passes the switch distance.

**No occlusion culling of impostors.** The cull is by frustum and distance, so impostors behind hills or other trees are still marched, and a march that writes depth cannot be rejected early. Testing impostors against the depth pyramid is the next item on our list, and it is not built.

**Rays still see triangles.** Traced sun shadows and global illumination keep the full meshes in the acceleration structure, so impostors save nothing there. The structure leaves out instances that are both far away and tiny on screen, which also removes their shadows. And a ray that starts on an impostor pixel starts from a reconstructed surface, which differs from the triangles it is traced against by a little; we have not measured how much that shows.

**CPU cost at scale (by our reading of the code).** Each instance's atlas key is serialised and hashed on every write. That is no problem at tens of thousands of instances; at hundreds of thousands it will be.

**What an atlas cannot hold.** A mesh that deforms (skinned, morphed, wind-animated) or that has translucent materials cannot be baked as a single static picture, and the host raises a finding instead of an atlas. Wind in particular is not applied to impostors, so a forest in a gale has moving near trees and still far ones.

**Packaging and the editor.** Packaging prepares what an asset's own settings ask for; an impostor switched on only on a level instance is made when the level is opened in the editor, and packaging warns rather than makes it. An instance seen through a portal keeps drawing its geometry. There is no selection outline and no picking against an impostor, and impostors in an XR view have not been checked.

**The shell is a compromise.** A shell of 0.3 radii gave the best coverage on the three trees we measured, and a thicker shell makes thin parts slightly fatter from the side; we have not measured how much on other shapes.

**Evidence.** The error comparisons in this post are on specific meshes and cameras. We have not run a general error sweep over many assets.

## 15. Looking Back at the Design

An impostor of this kind is a few decisions that fit together, and it is useful to say what they are, because each one is something a reader building a similar system can take or reject.

One decision is that the stand-in produces surfaces, not pictures. Everything downstream is unchanged because the G-buffer cannot tell. A second is that the choice between representations is one function of one quantity that every pass calls, so that no pass can disagree about who draws what. A third is that randomness is spent on views, coverage and normals per fragment per frame, and a pass the frame already runs (temporal resolve) pays it back. A fourth is that the bake uses the engine's own material evaluator and its own streaming, so there is no second description of a material to get out of step. A fifth is that an atlas is something an asset is prepared with: made by the editor or by packaging, stored beside the mesh with an identity that says what it was made from, and simply trusted by a shipped game.

What we expect to change is smaller than what is there: culling impostors against the depth pyramid, streaming atlas levels to a budget, and storing the compressed blocks on disk.

## 16. Credits and Further Reading

- Ryan Brucks and Epic Games, for the Impostor Baker and the documentation of octahedral impostors: [documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/impostor-baker-plugin-in-unreal-engine), [80 Level on the plugin](https://80.lv/articles/impostor-baker-for-ue4), [source](https://github.com/ictusbrucks/ImpostorBaker).
- SamG-Coder, for [SmartImposter](https://github.com/SamG-Coder/SmartImposter) (MIT) and [SmartImposter-WebGPU](https://github.com/SamG-Coder/SmartImposter-WebGPU). Our shaders and format follow its view mapping, cropping, coverage-weighted mips, shell, crossing rule and stochastic reconstruction, and keep its copyright notice where they follow its code.
- P. Maciel and P. Shirley, *Visual Navigation of Large Environments Using Textured Clusters*, Symposium on Interactive 3D Graphics, 1995 ([DOI](https://doi.org/10.1145/199404.199420)).
- G. Schaufler and W. Stürzlinger, *A Three Dimensional Image Cache for Virtual Reality*, Computer Graphics Forum, 1996 ([DOI](https://doi.org/10.1111/1467-8659.1530227)); G. Schaufler, *Nailboards: A Rendering Primitive for Image Caching in Dynamic Scenes*, Rendering Techniques '97.
- T. Forsyth, [Impostors: Adding Clutter](https://tomforsyth1000.github.io/papers/gem_imp_filt.html), 2001.
- E. Risser, [True Impostors](https://developer.nvidia.com/gpugems/gpugems3/part-iv-image-effects/chapter-21-true-impostors), GPU Gems 3, 2007.
- E. Bruneton and F. Neyret, [Real-time Realistic Rendering and Lighting of Forests](https://doi.org/10.1111/j.1467-8659.2012.03016.x), Computer Graphics Forum, 2012.
- The tree in the atlas figures is a CC0 model from Poly Haven, as are the forest's ferns and shrubs. Its trees, grass and ground are Fab marketplace assets under their licences; the screenshots are renders, and no asset files are redistributed with this post.
- The global illumination that lights these frames is described in [How Global Illumination Works in Pulsar, Held Up Against a Path Tracer](/2026-12-05-global-illumination-against-a-path-tracer) and [Indirect Light at a Pixel](/2026-11-25-indirect-light-at-a-pixel).
