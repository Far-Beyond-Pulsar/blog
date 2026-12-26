---
title: "Two of our editors did nothing"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "physics", "rapier", "editor", "game-engine", "design", "pulsar"]
description: "For ten weeks you could make ice in our editor, watch a block slide off it in the preview, save it, put it in your level and stand on it as if it were carpet. The file was fine. Nothing read it. Here's how that happened, what it took to connect the wire, and what else was lying behind it."
thumbnail: ./assets/thumb.jpg
---

Our engine has an editor for physics materials. You pick one of 19 presets, such as concrete, rubber or ice, or you make your own. There's a slider for friction and one for bounce. In the middle a ball drops onto your material, and you can see every bounce and when it comes to rest. Next to it a block lies on a slope, and it tells you at what angle it starts to slide. There's undo. There are warnings if a number makes no sense.

There's a second one for collision layers. You name your layers, and in a grid you click which of them collide: bullets with enemies, but not with the player who fired them. It draws the same thing as a ring of lines. If two layers disagree about each other, it's marked in amber, with a button to repair it.

We wrote them right after the physics simulation itself, 6,700 lines of them.

Ten weeks later we read through the engine to find out what to work on next, and found that neither of them did anything in the simulation.

![The editor for physics materials, with our example for a bouncy ball. The presets are on the left, the ball and the slope are in the middle, and below them is what happens against every other material](./assets/material-editor.jpg)

## The preview was right, the game wasn't

The preview isn't a simulation. Bouncing balls and sliding blocks have known formulas, so the editor calculates them. That's why it follows the slider without a delay, and why it was correct from the first day.

The game does have a simulation. It uses [Rapier](https://rapier.rs), and Rapier knows all about friction and bounce. You only have to tell it. Our colliders had a field for the material's file and a field for the name of the layer. You could fill them in, they were saved with the level and loaded with the level, and then nothing looked at them. Rapier gave every surface what it gives to any surface nobody has described: a friction of 0.5 and no bounce.

So this is what you saw, and what you got:

![Bar chart of angles. Ice 1.1 in the preview, steel 24.2, concrete 36.9, rubber 47.7. In the game all of them 26.6 degrees.](./assets/slope.svg)

Our example for a bouncy ball, dropped from two metres, comes back up to 1.6 in the preview. In the game it landed with the enthusiasm of a sandbag.

And the layers:

![Two grids of seven layers. In the file, 14 of 28 pairs collide. In the simulation before the fix, all 28 did](./assets/layers.svg)

## It was written down

The most awkward part is that we knew. It said so in the plugin's own README, under "Current limits":

> `.physmat` materials and `.physlayers` filtering are not applied by the simulation yet: friction and restitution use Rapier defaults. The editors author the data, and the Masks panel shows exactly what the engine will read.

"Will read." The files came first, then the editors for the files, and the simulation was going to follow. That's a sensible order, and every piece of it was finished work, with tests. The tests checked that a file survives being loaded and saved. They checked that the panels draw. What we didn't have was a list of things that look finished and aren't.

Someone who uses the editor doesn't read "Current limits". They see a grid with check marks, and an editor that takes the trouble to warn them about a one-sided pair. That's a strong promise. They'll spend their evening looking for the mistake in their level.

If you build tools, a slider that does nothing is worse than no slider. With no slider, people know where they stand.

## Connecting it

It took less than a day. The core of it is small. A material becomes five calls:

```rust
pub fn apply(&self, collider: &mut Collider) {
    collider.set_friction(self.friction);
    collider.set_restitution(self.restitution);
    collider.set_friction_combine_rule(self.friction_rule);
    collider.set_restitution_combine_rule(self.restitution_rule);
    collider.set_density(self.density);
}
```

A layer becomes two numbers of 32 bits, one that says "I'm this" and one that says "I hit those". Rapier compares them for each pair, and both sides have to agree. This is why the editor makes such a fuss about one-sided pairs, and why there can't be more than 32 layers.

The rest is everything around it, and that's where the time went:

- **Which table?** A project can have several layer files. Now you choose one in the project's settings. If you don't, everything collides with everything, as before, so that no old level falls through its own floor.
- **What if a name is wrong?** If a collider is on the layer `Plyaer`, it's treated as `Default`, and the Problems panel tells you about it. Silence is how we got here.
- **What if you change it while playing?** The running level reads the files again. A crate that has gone to sleep on a floor has to wake up when that floor stops being solid for it, or it hangs in the air. There's a test for that one.
- **What about characters?** They had no layer at all. They do now, so your player can walk through what they should walk through.
- **What about a packaged game?** This one nearly got us again. The packager ships the files that a level mentions. No level mentions the layer table, only the project's settings do. So layers would have worked in the editor and done nothing in the finished game. The packager now follows the files in the settings as well, and a test packages a small project and drops a crate through a floor that it isn't supposed to touch.

:::compare
![Two crates reach a platform. The blue one is on a layer that ignores it](./assets/layers-1.jpg)
![About 14 frames later](./assets/layers-2.jpg)
:::



## Behind the wall

When you connect something for the first time, you find out what else was relying on it not being connected.

**Mass was added twice.** A body has a mass, and its description says "total mass". What we did was add it on top of what the colliders weigh by themselves. We hadn't noticed, because without a material a collider weighs one kilogram per cubic metre. That's lighter than air. Give the same crate a steel material, though, and it's 7,850 kilograms per cubic metre. You'd have written "100 kg" and got nearly eight tonnes. Now the number you write is the whole number. It does mean that bodies in existing levels are a little lighter than they were, so they may feel different.

**Characters left something behind.** If you removed a character from a level, its capsule stayed. You couldn't see it, but you'd have walked into it.

**Wind blew everything else away.** Our force fields push things for one step, and then the force has to be taken off again. They took it off every body in the level, at every step, whether they had pushed it or not. As long as nothing else pushed bodies with forces, that was harmless. We were about to let scripts do just that.

That was the other half of the work. A script or a Blueprint can now ask what's in front of it, and push it: rays, sweeps, overlaps, impulses, forces and blasts. And a ray that hits something says what it's made of, so the surface name in the material file has a use at last. Your footsteps can know that they're on wood.

There were 91 physics tests before and 116 after. The new ones don't check files. They drop things.

```rust
// 0.9 of the speed is 0.81 of the 3 m it fell, above 0.5.
assert!((2.4..3.2).contains(&highest), "bounces to {highest}");
assert!(dull_highest < 1.0, "does not bounce: {dull_highest}");
```

## What is not done

- We tested all of this without a screen. The tests pass and a packaged game obeys its layers, but at the time of writing we haven't sat down in the editor and used it from start to end.
- The text beside our example files says that `default.physmat` is what a collider without a material uses. It isn't. The file says friction 0.4 and bounce 0.2, and a collider without a file has 0.5 and 0. One of them has to change.
- The bones of a ragdoll are on the `Default` layer and have no material.
- Particles, smoke and water bounce off colliders too, but they don't ask for the layer.
