---
title: "The music was in another room, and it sounded like it was in ours"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "audio", "portals", "acoustics", "quasar", "spatial-audio", "testing", "pulsar"]
description: "You could look through a portal in Pulsar and walk through it, but you couldn't hear through it. Now you can. We tested it against a doorway in the same place, and 95% of 300 sounds come from within one degree of where the doorway puts them. Then we listened, and it was wrong. Sound goes through one portal and not yet through two."
thumbnail: ./assets/thumb.jpg
---

Stand in front of a portal in our engine and you see another place. There's a room behind it, with its own light and its own furniture, and it may be on the other side of the level. You can step through the opening, and the picture doesn't break off. [We've written about how that works.](/2026-09-18-folding-space)

Put a radio in that other room and step back out. Until now you'd hear nothing. You could see the radio, four metres in front of you, playing.

The sound system wasn't wrong about anything it knew. The radio was at its place in the level, twenty-four metres of solid wall away. Our sounds had just learned to go around corners and to get weaker behind walls, and a sound behind twenty-four metres of wall is silent. The portal was a picture on that wall.

## Telling sound about portals

We have a rule that no plugin knows about another plugin. Portals are one plugin and audio is one, and neither may name the other. (If you turn portals off in a project, they're gone, and the sound system must build and work as if they'd never been there.)

So what does a portal tell the world? Only this:

```rust
/// Two openings that are one: what goes in at `entry` comes out of `exit`.
pub struct Passage {
    pub entry: Opening,
    pub exit: Opening,
}

pub struct Opening {
    pub centre: Vector,
    /// As one looks at it, right, up, and out of it towards whoever looks.
    pub axes: [Vector; 3],
    /// Metres from the centre to its right and upper side.
    pub half: [f64; 2],
}
```

It's a rectangle to go in at, and a rectangle to come out of. It says nothing about rendering, link numbers or what the frame looks like. A pair of portals gives two of these, one for each direction. The type lives in a small crate that already describes what's solid in a level, because that's the crate which physics, sound and characters all read. Anything else that joins two places can register passages too. A lift that jumps between floors would be one, and the sound system wouldn't have to learn what a lift is.

## Where is the radio?

The nice thing about a portal is that the question "where does the sound come from?" already has an answer, and it's on the screen. The radio should sound as if it were where you see it.

```rust
/// Where something at `place`, before the exit, is seen through the
/// entry. `None` for what is behind the exit.
fn seen(&self, place: Vector) -> Option<Vector> {
    let [right, up, out] = self.exit.seen(place);
    (out > 0.0).then(|| self.entry.at([-right, up, -out]))
}
```

Take the radio's place as seen from the exit: so far to the right, so far up, so far out in front. Then measure the same from the entry, but behind it. Right becomes left on the way, as it does when somebody walks out of a door towards you. That's the whole mapping. It works for portals that face any direction, because all the turning is in the two openings' axes.

If you can see the radio through the opening, you're done. It's heard from that point, at that distance, without any loss.

If you can't, it's more interesting. Step to the side until the radio is hidden by the portal's edge. It doesn't fall silent, any more than somebody in the next room does when you step away from the door. The sound bends around the edge of the opening. So now it comes from the *edge*, from the point of the opening closest to the straight line, and it's duller, since high notes bend less than low ones.

![A plan of two places, computed with the engine's own code for a listener in each of 12,660 spots. The music is in the room on the right, 24 m from the left one. The colour is how loud it is, and the arrows say where it seems to come from. The bright cone is where the music can be seen through the portal. The lower room can't see the portal at all, and hears the music from its own doorway.](./assets/field.jpg)

There's a second search hidden in this picture. The lower room on the left has no portal in it. The music goes through the portal, across the upper room, through a doorway, and there it's heard, from the doorway. The way from you to the portal is a way like any other, with corners in it. And the radio may not stand in front of the exit either, but around a corner in the other room. So there are two ways to find, one on each side, and then they're joined: the losses add up, the lengths add up, and the direction is that of the first.

(How we find a way around corners isn't in this post.)

## What it costs

Looking for ways is the slow part of all this. From the listener we do it many times a second, on a thread of its own, because the listener walks. We were ready to pay the same again for each portal.

We don't have to. The search on the other side starts at the *exit*, and the exit doesn't move when you do. As long as the portal stays where it is and no door over there opens or closes, one search is good for the whole game. When you walk about on this side, only the join changes.

| | time |
|---|---|
| a search from the exit, once per portal | 2 ms |
| joining both ways, per sound and update | 0.012 ms |

*4-core cloud machine, in a level of 400 rooms, on the sound thread. The game never waits for it.*

There are limits, so a hall of forty portals doesn't surprise you. Sounds come through the 6 closest ones within 64 m, and from up to 32 m behind each.

## A doorway to compare with

How do you test this? "It sounds right" is what we did later, and it was needed, but it doesn't run in CI.

There's a neat reference, though. A portal is meant to be a doorway to somewhere else. So take a real doorway. Build two rooms with a door between them, and put a listener in one and sounds in the other. Write down what's heard. Then take the second room, move it 24 m away with everything in it, fill the gap with rock, and put a portal in each room where the doorway was. If the portal is right, nobody can tell the two levels apart.

![Left, two rooms joined by a doorway. Right, the same rooms pulled apart with solid rock between them and a portal in each. The listener should hear the same](./assets/twin.svg)

The test does that for 12 listeners and 25 sounds each, 300 in all, placed at random.

| difference to the doorway | half of them within | 95% within | worst |
|---|---|---|---|
| direction | 0.02° | 0.90° | 1.95° |
| length of the way | 0.00 m | 0.09 m | 0.21 m |
| loudness, middle notes | 0.03 dB | 4.4 dB | 4.9 dB |

Direction and distance are as good as we could ask for. Nobody hears one degree.

Loudness isn't, for some of them, and the reason is worth a line. The doorway in the test is cut through a wall that's 25 cm thick. A sound that comes around its side has to bend around two edges, the front one and the back one. A portal has no thickness, so there's one edge. The portal is up to 5 dB louder than a doorway, at the side. We think the portal is right there. It *is* thinner than a door. So the test allows for it, and says why.

## Then we listened

All tests were green, so we made a recording: a walk through a level, past a portal with music behind it, and through. Then we listened to it, and couldn't tell where the portal was.

You'd expect to point at it with your eyes closed. That's the point of everything above. But the music was everywhere, as if it played in the room with us.

It did, in a way. A sound in a room is two things. One is what comes straight to you, and that's what we'd been placing so carefully. The other is the room's answer: the echo from all walls, which comes from everywhere at once. The mixer has one reverberation for the place you're in, and each sound is sent into it. That's normally right, since a radio in your room makes your room ring.

But this radio was in the other room. What makes *your* room ring is only the bit of its sound that gets in through the opening. We'd sent all of it. In a large room, some way from the portal, that echo is louder than the direct sound, and it has no direction. The one thing that told you where the portal was had been drowned by the thing that doesn't.

How much gets in? A sound goes out in all directions, over the surface of a sphere that grows. The opening is a window of a certain size in that sphere. Four metres away, an opening of 2 by 2.2 m takes in about 2% of it.

```rust
/// The part of all that a sound sends out that goes in here, `metres`
/// away before it.
fn takes(&self, metres: f64) -> f64 {
    let size = 4.0 * self.half[0] * self.half[1];
    0.5 * size / (size + std::f64::consts::TAU * metres * metres)
}
```

Far away it's the plain window in the sphere. Close by, where that formula would run off to infinity, it ends at one half, since a sound that's right in the opening sends half of itself to each side. We use it once from the sound to the exit, and once from you to the entry, for the other room's echo, which also reaches you through this window.

![The share of the echo grows slowly from 2% at 12 m to 3% at 6 m, then quickly to 41% in the opening](./assets/echo-walk.svg)

At a distance the room answers with almost nothing, and the music sits in its opening like a picture in a frame. As you walk up to it, the other room's echo opens up around you, quickly, over the last two metres. When you're through, it's all of it. Nobody designed that effect. It comes out of the size of a window.

<audio controls src="./assets/portal-demo.mp3" style="width:100%"></audio>

*The walk, one minute long, recorded after the fixes. Use headphones, or at least two speakers.*

![Two rooms that are 60 m apart, joined by a portal, in the editor. The blue room is behind the opening, and the icon in it is a sound source that stands there. (The faint squares are how the editor marks a portal. They aren't in the game.)](./assets/portal-room.jpg)

## Half a second of nothing

The recording had a second fault, and we'd have heard that one with no training at all. When you stepped through the portal, the music stopped, for about half a second.

You can guess it. You step through, and in the next tick you're 24 m from where you were. The thread that looks for ways hasn't finished a search from there. The last thing it knows was worked out for a listener on the other side of the rock. So the sounds were placed by an answer to an old question, and from there, everything was behind a wall.

The usual cure would be to wait, or to fade. But nothing has happened that anyone would hear. If you walk through a door, the radio doesn't jump. It was four metres ahead of you before, and it's four metres ahead of you now. The whole world was swapped around you except for the one thing the sound system cares about, which is where things are *relative to you*.

So we don't throw the old answer away. We carry it through:

```rust
/// What a listener heard who has now gone through it: all of it stays
/// where it was around them.
pub fn carried(&self, heard: &Heard) -> Heard {
    Heard {
        from: self.through(heard.from),
        ..*heard
    }
}
```

Every place a sound came from is put through the same mapping that you went through. That holds for the way's direction, and for the smoothing that keeps sounds from jumping, which remembers a direction as well. If the portal turned you by ninety degrees, those turn with you. The answer stays right until the search from the new place is done, and then there's nothing to notice.

That needs one more thing: to know that you *went through*, and weren't, say, sent back to a checkpoint. We don't ask the portal plugin about it. Between two ticks you were at one place and now you're at another. If the first place, put through the passage, lands closer to where you are now than half the distance you covered, you came that way. Somebody who walks past a portal, or who is moved elsewhere by the game, doesn't fit, and for them the old answer is thrown away as before.

## They hear you, too

The same ways also go to a part of the engine that has no ears.

Characters that belong to the game can listen. It used to be that a noise had a radius, and whoever stood inside it had heard it, through walls, floors and mountains. Now their noises go the same ways that your sounds do. Each corner and each wall makes a noise carry less far. (Half as loud is 10 dB, and makes it carry half as far.) A guard on the other side of a shut door may not hear you, and will if you leave it open.

And since a portal is in there: if you drop something in front of a portal, a guard on the other side hears it *from the portal*. They go and look there. Nobody wrote a line about guards and portals. The plugin for characters doesn't know that portals exist, and the plugin for portals has never heard of guards. Each of them was told about rectangles.

## What is not done

- **Two portals in a row.** Sound goes through one, and not through a second one after it. In a level where a portal looks into another, you'll see further than you hear.
- **Portals that move.** They're followed, but each move means another search from the exit, so one that glides along all the time costs 2 ms again and again.
- **An echo of its own for the other room.** We play your room's reverberation and turn it down for what comes in. A cathedral behind a portal should ring like a cathedral, quietly, from the opening. Now it rings like your cellar, quietly.
- **Loudness at the side.** We believe the 5 dB, but we've only reasoned about it. A measurement of a real thin opening would settle it.
- It's been heard by very few people so far, on headphones. If you've got a level with portals, we'd like to know what's strange in it.
