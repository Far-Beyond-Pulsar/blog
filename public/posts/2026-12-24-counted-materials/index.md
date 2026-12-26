---
title: "The test counted materials. The picture showed the bug."
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "rendering", "testing", "skinned-meshes", "materials", "pulsar"]
description: "A character with a red shirt, blue trousers and metal boots came out red from head to toe. We had already fixed that, and the tests were green. The tests counted the materials we'd loaded. None of them looked at the character."
thumbnail: ./assets/thumb.jpg
---

For a long time, a skinned mesh in our engine had one material. If the artist had given the shirt, the skin and the trousers a material each, you got the shirt's, and the rest of the person was wrong. So we changed that. Now every part would have its own, and the tests passed.

Then we drew a character.

![The same character with four materials. Left, after our first fix. Right, after the second one. Drawn in software, without a graphics card](./assets/before-after.png)

On the left is the engine with the fix in it. The person has a red shirt, red skin, red trousers and red boots.

## Two halves of a fix

A mesh is cut into sections, one for each material. A section is a range of triangles and the number of a slot. The slot says which material. To draw a character with four materials, two things have to be right:

1. The scene needs a row for each of the four materials, so that there's something to look up.
2. Each section has to look up its own row.

Our first change did number one. Before it, a skinned mesh published only a single row. After it, there were four, loaded and correct.

This is what the drawing side looked like:

```rust
let sections = component
    .mesh_sections
    .iter()
    .map(|section| MeshSectionDraw {
        first_index: section.first_index,
        index_count: section.index_count,
        material_slot: 0,
        _pad: 0,
        bounds: [0.0; 4],
    })
    .collect::<Vec<_>>();
```

The third field. Every section, whatever it is, asks for slot 0. It made sense when there was only one row to ask for. Then we made four and nobody told this function.

![Four sections of a mesh with slots 0 to 3. The material table has four rows. Before, all four sections pointed at row 0. After, each points at its own](./assets/slots.svg)

The tests we'd written for the first change asked how many material rows a mesh with several slots publishes. That's a fair question and the answer was right. It's only not the question anybody has when they give a character blue trousers.

We'd got the old fault wrong too. We thought that the parts of the other slots had been skipped, so that you saw a person with holes. They were drawn, in the default material. We'd read that from the code and taken it for a fact. One look would have told us.

## What the picture cost

Not much, and that's the uncomfortable part.

We write a lot of this on a cloud machine that has no graphics card. It has Mesa's lavapipe, a Vulkan driver that does everything on the processor. It's far too slow to play on and quite good enough for one frame of a person standing on a floor.

The first try showed a floor with nobody on it. That was our script. The mesh's id wasn't in the test project's index, so the mesh had never been loaded, and there was nobody to draw. The picture told us that as well, straight away. A test on the number of rows would have needed somebody to think of it.

The second try was the red man.

## The fix

It's shorter than the bug. A static mesh, a chair for example, had always done this right. It had its own copy of the same loop, with `section.material_slot` in the third field. So there's one conversion now, and both use it:

```rust
impl From<&MeshSection> for MeshSectionDraw {
    /// The section with its own material slot, bounded by its instance.
    fn from(section: &MeshSection) -> Self {
        Self {
            first_index: section.first_index,
            index_count: section.index_count,
            material_slot: section.material_slot,
            _pad: 0,
            bounds: [0.0; 4],
        }
    }
}
```

Then we went looking for the same thought elsewhere, and found it in the ray-traced scene. When a ray hits a character, something has to say what the ray has hit, and that something took the mesh's first material for the whole body. In a mirror, the person would have been red there too, after we'd fixed them in front of it. It had one more effect. If the first material was glass, the whole person was left out of the ray-traced scene, because glass is handled apart. A character with a visor would have lost their reflection.

Static and skinned meshes now go through one function there as well, which gives every section the material and the surface of its own slot. How we tested that part, on a machine that can't trace rays, is [a story of its own](/2026-12-24-ray-tracing-without-the-hardware).

## A test that looks

The test that came out of this starts from files, like a game does. It takes the example person from our mesh editor, cuts them at the waist, and names a red material for the upper half and a blue one for the lower half. It puts them in a level with a sun, has the editor's renderer draw the level into 256 by 256 pixels, and counts:

```rust
red[half] += usize::from(r > 40 && r / 2 > b);
blue[half] += usize::from(b > 40 && b / 2 > r);
```

There must be more than 1,000 red pixels above the waist and more than 1,000 blue ones below. And the wrong colour in each half must be less than a fiftieth of the right one. We leave out the rows right at the waist, where a triangle can belong to either side.

There's no stored picture to compare with. If someone changes the sun or the exposure, this test doesn't care, as long as red is still red. It knows nothing about rows, slots or sections, either. You could rewrite everything between the file and the screen, and it would still ask the only question that matters: are the trousers blue?

We kept the unit test for the section numbers too. It fails in a millisecond and says exactly where. But it's the second line now.

## What is not done

- All of this was drawn in software. We haven't measured what a character with several materials costs on a real card. Each section was already a draw of its own, so it should be the same.
- The test has two colours and one pose. The four-material person at the top is a picture we looked at. It isn't a test.
- A section that names a slot the mesh doesn't have isn't drawn. The mesh check reports it, but in the picture it's a hole.
- We haven't gone back through our older tests to see which others count things that a picture would show better. We know there are some.
