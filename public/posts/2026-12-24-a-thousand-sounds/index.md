---
title: "1,000 sounds on 2.5% of one core"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "audio", "mixing", "real-time", "quasar", "performance", "tools", "pulsar"]
description: "Our old sound player could leave a looping sound silent for good if it started at the wrong moment. The new one follows up to 4,096 sounds, mixes the 256 that matter and can tell you why you don't hear the others. It takes 2.5% of one core on our PC, or 8% if every sound is played at another pitch, where the first version took 23% on a cloud machine."
thumbnail: ./assets/thumb.jpg
---

Put a waterfall in a level. Give it a looping sound, let the level begin with it, and press Play. With a bit of bad luck you'd hear nothing. You could walk up to it, stand in it, wait. It would never start.

The old sound player had 64 places. When they were full, a new sound could push out the quietest one that wasn't a loop. If only loops were playing, the new one was dropped, and nobody asked again. For a gunshot that's right, because by the time there's room, the moment is over. A waterfall has no moment.

And it didn't matter how near it was. 64 fountains at the other end of the map, all silent from where you stand, would do. A level's first tick is when everything that loops is started, so the more care you'd put into the background sounds of your level, the more of them were missing.

## What a sound is

The fix is to stop treating "playing" and "being heard" as the same thing.

In the new mixer a sound that's been started is *playing* until it ends or is stopped. It has a position in its file, and that moves on in time whether anyone hears it or not. Separately, many times a second, the mixer asks which ones are worth hearing. It takes the loudest, by volume where you stand and by a priority that the author can set. It mixes those, 256 of them unless the project says otherwise. The others only have their clocks moved on, which costs one addition.

![A long list of playing sounds is sorted by how loud each is at the listener. The loudest are mixed. The rest only have their position in the file moved on, and come back at the right place](./assets/virtual.svg)

The technique is old. Other engines call it voice virtualisation. What it gives you is that a sound can't get lost. When the crowd thins out, the waterfall is loudest again, and it comes in where it would've been by now. The test for it is 200 loops with room for only 8, and every one of them is heard in its turn.

Two alike sounds would take each other's place many times a second if the rule was only "the loudest". So a sound that's being heard keeps its place until another is a quarter louder.

## The thread that mustn't wait

Sound is unforgiving in a way that graphics isn't. If a frame is late, you get a hitch, and most people won't see one hitch. The sound card asks for the next few milliseconds of samples, and if they aren't there, there's a crack that everyone in the room hears.

So the thread that mixes mustn't ever do anything whose duration it doesn't control. It allocates no memory, since the allocator may be busy. It takes no lock, because whoever holds it may have been put to sleep. It reads no file. A test counts all of it, and fails if the mixing thread allocates or frees a single byte.

Everything slow happens elsewhere. Files of up to 10 seconds are decoded whole and kept, within a memory budget. Longer ones are decoded a second or so ahead of the ear, by a thread that does nothing else. In the old player long files were decoded whole as well, and one slow file held up the ones behind it. Settings of the mixer are built complete on the game's side and handed over in one piece, and levels and filters glide from the old to the new so that nothing clicks.

The signal processing itself is [Quasar's](/2026-08-02-quasar-spatial-audio-engine), our spatial audio engine. That's a detail with a small story attached, further down.

Here's what it sounds like. We made a street with 1,000 sounds along it, 960 of them crickets, and walked down it. This recording mixes only 64 at a time, to make it harder. When you come to a fountain, it's been running all along.

<audio controls src="./assets/walk-1000-sounds.mp3" style="width:100%"></audio>

![Top: a path seen from above with about a thousand dots around it. The 64 nearest and loudest, close around the walker, are blue. Bottom: loudness over 44 seconds, with a peak where a car passes at 14 s and silence for the pause at 28 s](./assets/walk.svg)

*44 seconds, best with headphones. The silence at 28 seconds is the pause that we get to at the end of this post: everything stops, and then goes on from the same place.*

## What the 256 share

There are a few more things in a block of sound than addition, and it's worth going through one, because it explains the numbers further down.

The mixer works in blocks of 256 samples at 48,000 a second, so one block is 5.3 milliseconds of sound. For every block it does this:

1. Take whatever the game has changed since the last one: volumes, positions, a new desk.
2. Go through all sounds that play and work out how loud each is, *here*. A fader at zero counts, and so does a bus that's muted.
3. Pick the loudest 256. That doesn't need a sorted list. Asking "which 256 are the largest" is a good deal cheaper than asking for their order.
4. Read those from their files, bend them to their pitch, and set their level in each ear. The level doesn't jump to its new value, it glides there within the block, or you'd hear a tick at every step you take.
5. Add them into their buses, the buses into each other, and the last one into a limiter, so that 256 explosions are loud and not broken.

A sound that isn't among the 256 takes part in 1 and 2 only. That's why 4,096 sounds are fine. A sound that has just lost its place is mixed once more, going down to silence, and one that has just won it comes up from silence.

Step 4 is where the time goes.

## Pitch

Now the price. In the very first measurement, 1,000 sounds with 256 being mixed took 3% of one core of a cloud machine. We were pleased, and then we changed the pitch.

A sound at its own pitch is copied: sample one, sample two, sample three. Play it 7% faster, and you need sample 1.07, 2.14, 3.21. Those don't exist. You have to work out what the wave would have been in between, from several samples around it, for each output sample and each channel.

3% became 23%.

You can shrug and say that not every sound is pitched. In a game it's nearly every sound. You vary the pitch of footsteps, shots and birds by a few percent each time, or else it's obvious that there are only four recordings. So 23% was the real number, and 3% was the brochure.

What we did isn't clever. We took the loop apart. The first version did everything for one sample and then went on to the next: where am I, fetch four neighbours, draw the curve through them. A processor can do that arithmetic on many samples at once, but not if there's a memory lookup in the middle of it.

Now there are three small loops. The first works out where each of 256 samples falls, in whole numbers, since those are faster to step through. The second fetches the neighbours. The third has nothing left but the curve, 16 samples at a time:

```rust
let one = 0.5 * (c - a);
let two = a - 2.5 * b + 2.0 * c - 0.5 * d;
let three = 0.5 * (d - a) + 1.5 * (b - c);
*out = ((three * t + two) * t + one) * t + b;
```

23% became 7.5.

| 1,000 sounds, 256 heard, share of one core | At their own pitch | All at another pitch |
|---|---:|---:|
| Cloud, first version | 3% | 23% |
| Cloud, a 2.3 GHz Xeon, now | 4.0% | 7.5% |
| Our PC | 2.5% | about 8% |
| Laptop, Windows on ARM | 1.4% | 3.7% |

![Bars: cloud 4.0% and 7.5%, PC 2.5% and 8%, ARM laptop 1.4% and 3.7%](./assets/cores.svg)

Our first numbers for the laptop were wrong: about 2%, and 4 to 6 pitched. We had a script that quiets the machine for a benchmark. When we checked it, the total load while it was "quiet" had been between 55 and 83%, because some programs hadn't been stopped. Numbers from a busy machine tend to look plausible. They were off by nearly half.

## Why don't I hear it?

This is the question every sound designer asks, all day. You've put a sound in, you press Play, silence. Is it too far away? Is the file broken? Is its volume at zero, or is a bus muted, or did somebody's pause menu leave a filter on?

Usually you find out by changing things until you hear something. But the mixer knows. It decided. So there's a list of everything that's playing, and next to each sound it says why you do or don't hear it:

![The Audio Mixer. Buses above, and below each sound that plays, with the reason when it is silent.](./assets/mixer.jpg)

Too far away. Muted. Held by a mix. Still loading. The file doesn't have that channel. Crowded out by louder ones. Since walls block sound, it also tells you how much the walls take.

We think it's the most useful thing in this post, and it was the least work, since all of the reasons were already there as branches in the code. They only had to be given names.

## A desk

The rest of the window is what you'd expect of a mixing desk. Sounds play into buses, and buses play into each other, down to one. A project starts with Music, Effects, Ambience, Voice and Interface. Each has a fader, two cuts, three bands of tone and a compressor, and whatever's left alone costs nothing.

Two things are worth a sentence.

**Speech pushes music down.** While somebody talks, the music drops by 9 dB, which is about half as loud to the ear, and comes back after. You can set it up between any two buses.

**A pause menu is a mix.** A saved mix is a set of changes that can be on: volumes, cuts, or "hold everything on this bus". So a pause menu holds the world's sounds and not its own music, and "underwater" is a mix with a deep cut. Any number can be on at once, and they add up.

Six buses with every effect on cost about 1.5% of a core more. We tried 64, and that's 17%, so don't.

There's a loudness meter for the whole game as well, by the standard that broadcasters use ([ITU-R BS.1770](https://www.itu.int/rec/R-REC-BS.1770)). The makers of consoles ask for a certain loudness on a television, about −24, and it's better to find that out now than from their testers.

## Which speaker does this channel go to?

A film or a sound installation is often mixed to more than two channels. A file with eight of them is meant for eight speakers, and in a level you'd want to put each speaker somewhere: one by the door, one behind the altar. For that, the engine needs a way to say "this channel of this file goes there".

We couldn't do it, and our first list of what we'd have to build was long. It was wrong, because we had only looked at the place in our own code where the feature would go. Quasar, the library underneath, already had a patch bay: any channel of any input to any output, tested, sitting there. The real gap was one floor up. On its way in, our engine folded an eight-channel file down to stereo, and by the time Quasar saw it there were two channels left to route.

If a feature seems to be missing, follow the data from the file to the speaker and see where it gets lost. It's often not where you'd have built the new thing.

So the fix was smaller than the list. A file is loaded once with all of its channels. A sound source picks the one it wants, or all, and the bus it plays into. Sources that start in the same tick with the same file share one reading of it, so eight speakers in a room stay together to the sample. If each of them read the file for itself, they'd drift apart by tiny amounts, and you'd hear the room go hollow.

With all 256 sounds arranged like that, eight to a file, it's about 2.5% of a core more on the cloud machine.

## Files, and one side effect

In a finished game the files aren't lying about on the disk. They're packed into one archive, compressed in blocks, and a long piece of music has to be read out of the middle of it while it plays.

Our packages could only hand out a file whole. For a jingle that doesn't matter, and for ten minutes of music it's the thing streaming is supposed to avoid. So a packed file can now be opened and read a piece at a time, and only the block that's needed is unpacked. If someone reads it from start to end, the checksum is still checked at the end.

Then it turned out who else had been waiting for that. Virtual geometry, our system for very detailed meshes, asks the same question about its files: can I read this in pieces? In a packed game the answer had always been no, so it had kept each of those files in memory, whole. We fixed the music, and big models stopped doing that. We checked that the picture is still the same. (38 of 14,600 pixels differ from the same model drawn as ordinary triangles.) We haven't measured what it does for the time.

## Headphones out, headphones in

Pull out your headphones while a game runs. The operating system now has another default device, and the old one is gone. Our old player had opened one device at the start, and that was the one it had.

Now the sounds move to the new device. If there's none, they go on in silence, clocks and all, and when one comes back you're in the right place in the song. We switched back and forth by hand and couldn't break it.

That's a check we did by ear, like the sound that we let circle our heads on headphones. Nearly everything else is tests that compare numbers, and we should be plain about what these can't do. They can tell you that a loop comes back at sample 88,200. They can't tell you that it sounds good.

## Pause

"Pause" sounds like the easy one. The game stops, so stop the sounds.

There are at least three pauses. The player opens the menu, which the game knows about, and says so. The game's window is dragged and its ticks stop for a moment, which nobody announces. And in the editor someone hits a breakpoint and goes to make coffee, with an engine roaring in the background.

For the first there's a call: when the game is paused, whatever plays outside of its ticks gets told. For the others there's a clock. If no tick has come for half a second, the sounds are held, and the next tick lets them go. We had half a mind to do only the clock, since it covers all three, but then every pause menu would have half a second of the world going on behind it.

You can see one in the picture of the Audio Mixer further up. It was taken with a pause mix on. Effects, Ambience, Voice and Interface have the word "paused" under their names, the music plays on, and every footstep in the list says which mix is holding it.

## What is not done

- Surround for the listener. Everything arrives in stereo now, with a pan and a distance. Speakers around you, and proper sound for headphones, are next.
- Sound cues: one name for four recordings, with a bit of random pitch.
- A long file that's played from two places at different times is read from the disk twice.
- The mixer window can't look into a game that has Rust code of its own, because that game carries its own copy of the audio plugin.
- Sound that comes around corners and through walls has been built since. There's a post about [music through a portal](/2026-12-24-music-through-a-portal).
