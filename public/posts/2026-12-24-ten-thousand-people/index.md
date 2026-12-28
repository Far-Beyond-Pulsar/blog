---
title: "10,000 people cost 168 milliseconds a frame just to think"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "game-ai", "navigation", "crowds", "neural-networks", "motion-matching", "performance", "pulsar"]
description: "Moving 10,000 NPCs took 168 ms a frame, and now it takes about 3.5. On the way: a goal nobody can reach that took 180 ms to give up on, a crowd whose loading time grew with the square of its size, and a neural network with 2,626 numbers that got everybody through a corridor where the usual formula got a third. With drawing, 10,000 people are at 19 frames a second on our laptop."
thumbnail: ./assets/thumb.jpg
---

We made 10,000 people, gave each of them somewhere to go, and waited for the frame to finish. It took 168 milliseconds.

That's with nothing drawn, no physics and no animation. The people were plain objects on a flat plain, walking. At 60 frames a second everything a game does has to fit into 16.7 ms, and here one frame's walking took ten of those.

We hadn't been careless. The NPC plugin was new, it was correct, and its goal had been 200 NPCs at a time. It had one loop that went through all of them, on one core, and in it each asked where all the others are.

A few versions later the same 10,000 took 3.2 to 3.5 ms. This post is how, and what we threw away, and then what happened when we tried to *look* at them.

![10,000 people in an empty test project, seen from the street. They are one model with one walk, which is the honest state of our art department.](./assets/street.jpg)

## The three questions

An NPC that walks asks three things over and over.

1. **Which way is it?** It has a goal and a map, and needs a route.
2. **Who's in front of me?** It has a route, and there are people on it.
3. **What should I be doing at all?** It saw something, or arrived, or it's time for lunch.

The first is expensive and rare. The second is cheap and never stops. The third is nearly always answered with "the same as before". They need different solutions, and if you put all three into one function that runs for every NPC in every frame, you get 168 ms.

## Who's in front of me?

This one cost the most, and it was the simplest to fix.

If everybody looks at everybody, 10,000 people do 100 million looks. The classic answer is a grid: put everyone into squares, 2 metres on a side, and only look at your own square and the ones around it. Each person looks at the eight nearest on their floor. (On their floor matters. Without it, people on the first storey dodge people in the cellar.)

The rest was less classic and more boring:

- An agent decides which way to step 20 times a second instead of every frame, and not everybody in the same frame. It still *moves* in every frame.
- A frame has three parts. Read the world, step the agents in groups of 256 on all cores, write the positions back in one batch. Only the last part changes the world, so nobody has to wait for anybody in the middle.
- What an agent keeps between frames is worked on where it lies. Before, it was copied out of the world, changed and copied in again, for each one, every frame.

| 10,000 people, all walking, 300 × 300 m | Frame |
|---|---:|
| As it was | 168 ms |
| First version of the new one | 12.7 ms |
| After more measuring | 4.0 to 4.7 ms |
| As merged | 3.2 to 3.5 ms |

(A release build on a four-core cloud machine at 2.1 GHz. Later runs were between 3.2 and 3.9.)

![Bars: 168 ms as it was, 12.7 first version, 4.4 after more measuring, 3.4 as merged](./assets/steps.svg)

We tried one more thing that sounds good. If you sort the people by where they are, neighbours end up next to each other in memory, and the processor likes that. Sorting 10,000 people every frame cost more than it won, so it's gone.

## The corridor

So everybody knows who's near. What do you do with that?

There's a well-known formula for it, [ORCA](https://gamma.cs.unc.edu/ORCA/), and most engines have it or something close to it. Each person looks at each neighbour's speed, works out which of their own speeds would lead to a collision within the next seconds, and picks the allowed one that's nearest to where they want to go. Everybody takes half of the responsibility. It's elegant, it's fast, and in the open it's very good.

Then we built a corridor. Five metres wide, 80 people coming from the left, 80 from the right.

They meet in the middle and stop. Each of them does what is right by the formula. The person in front takes up the space, there's no speed that gets you past, so the best speed is none. In a minute, 32% got through.

This is a known weakness. The formula answers "how do I avoid hitting anyone in the next few seconds". It has no idea that if we all kept right we'd be home by now.

We tuned it. We wrote another version, which tries a fan of directions and scores each one, and had a random search look for its settings. It got 34% through the corridor, and was worse than the first one at a door.

So we tried something we didn't expect much of. A very small neural network. It has 2,626 numbers, about 10 kB. It gets told where you'd like to go, where the nearest wall is, and where your eight nearest neighbours are and how they move, and it answers with a velocity.

![Two crowds in a corridor at 10, 20 and 40 seconds. With the usual formula they jam in the middle and only part of them get through in a minute. With the network they form lanes and everybody arrives](./assets/corridor.svg)

The picture isn't an illustration. We ran the prototype again for this post and drew the positions it gave. With the formula two people had arrived after 40 seconds. With the network 143 had, and all 160 after 50.

Here's the whole table, five runs each, one minute at most:

| Got there within a minute | Nothing at all | ORCA | Fan of directions | Network |
|---|---:|---:|---:|---:|
| Corridor, 5 m, 80 against 80 | 0% | 32% | 34% | 100% |
| Door, 2.4 m, 25 against 25 | 61% | 63% | 28% | 89% |
| 200 out of one door | 98% | 94% | 92% | 98% |
| 80 in a circle, all change sides | 100% | 100% | 100% | 100% |

"Nothing at all" means they walk straight at the goal and get pushed apart when they touch. It's humbling how well that does at a door. It looks terrible, of course.

### How it learned

Nobody showed it how. We had no recordings of crowds, and we didn't need any.

A simulation of a crowd is arithmetic: positions, speeds, distances. All of it can be differentiated. So you can let 24 made-up people walk for six seconds, add up what went wrong (you're late, you bumped into someone, you jerked about), and then follow the blame backwards through those six seconds to every number in the network. If this weight had been slightly smaller, that bump at second four would've been milder. Change all of them a little and go again, 1,500 times. It takes a quarter of an hour on four cores without a graphics card.

It found lanes on its own. Nothing in the training says "keep to one side". There's only "you're late", and lanes are what makes nobody late.

Before that, we'd have told you a neural network is a silly thing to put in a frame. This one is four small matrices, and it steers eight people at a time. Eight is also what a processor does in one instruction, so the arithmetic lines up.

### Where it's worse

The first plan was to use it for everyone. We measured, and it's no better in the open, and costs three times as much as the formula. In an open field with 400 people walking in all directions, the formula had nobody overlapping, and the network did a little.

So the formula does the open, and the network takes over for you when three others are within 1.3 metres, or when you've been getting nowhere for half a second. It isn't used next to somebody who doesn't give way, like a player, because it has only ever met people who do.

And it isn't trusted. Its answer is limited to a change of 8 m/s², people who touch are pushed apart as before, and the walkable map has the last word on where you can stand. If the network said something insane, you'd see an odd step and nobody would walk through a wall.

In the version that shipped, 160 people in the corridor need 1.17 times as long as they would alone, against 1.74 for the formula by itself. (That's after the formula had been improved as well. The two tables don't mix.)

The door is where you see it best. These are 50 people from the prototype, 25 from each side, at a door 2.4 metres wide:

<video controls loop muted playsinline src="./assets/door.mp4" style="width:100%;aspect-ratio:1280/620"></video>

*Half a minute, at the speed it happens. After 25 seconds, 8 people have arrived with the formula and 42 with the network.*

In the engine the same door jammed at first. After 25 seconds, one or two of the 50 had come through. There were two causes. People who touched kept the push as speed, so they bounced off each other. And everyone has a body in the physics, and in the opening those bodies stopped each other. With both fixed, 47 to 50 of the 50 are through after 25 seconds. The price is that in the door they stand about 5 cm inside each other's space, for a body 90 cm across.

## A goal nobody can reach

A route used to take 4.5 ms for 700 metres. That's a lot for one person, though you could spread it out.

Then we asked for a route to a place that can't be reached. The top of a rock, say. That took 180 ms.

It makes sense when you think about how a search works. It starts at your feet and grows outward until it touches the goal. If the goal is reachable, it stops there. If not, it has to grow until there's nothing left, and *then* it knows. So the most expensive question you can ask is the one whose answer is no. In a real game it's also a frequent one, because the player is standing on a rock, and 40 guards want to get to them.

The answer is to know it before you search. Every tile of the walkable map keeps a list of its connected parts, and which parts of the tiles next to it they touch. Join those up and you get islands: everything on one island can be reached from everywhere on it. That's kept up to date as the ground changes, which takes 0.56 ms after one tile has been dug.

When you ask for a place on another island, there's no search. You're sent to the closest point on your own. The guard walks to the foot of the rock and shakes a fist, which is what you'd want anyway.

And for the goals that can be reached we let the search be a bit lazy. A* is a search that leans towards the goal, and with the right amount of leaning it finds the shortest way. Lean 10% more and it no longer promises that, but it looks at far less ground. On our test level the routes got 0.7% longer on average and 2.5% at the worst. We don't believe anybody has ever noticed an NPC taking 0.7% too long.

| 1 km² of hills, woods and houses | Before | After |
|---|---:|---:|
| Route of 700 m | 4 ms | 0.35 ms |
| Route of 1 km | | 0.6 ms |
| A goal nobody can reach | 180 ms | about 2 ms |

We also built a second design, the one that textbooks would tell you to use for long routes: a coarse graph of the gates between tiles, search that first, then fill in the details. It took 9 ms where the plain one took 4, so it's gone too.

### A thousand people, one goal

Suppose the bell rings and 1,000 people set off for the square. Each does its own search, and nearly all of those are the same search.

Now the first looks for a way, and the way is kept for three seconds. The next one starts to search and, as soon as it meets a way that's known, joins it. Its own bit is added to what's known. For 1,000 people going a kilometre that's 42 ms in total instead of 1.6 seconds, spread over frames at 1 ms each.

![The first person searches all the way to the goal. The others search only until they meet a way that is already known](./assets/ways.svg)

### Ground you can dig

All of this needs a map of where you can walk, and in our engine somebody may be taking the ground apart with a shovel.

The usual tool for the map is [Recast](https://github.com/recastnavigation/recastnavigation), and it's excellent. You give it the triangles of a level and get back polygons to walk on. For terrain made of voxels, the triangles are a detour: we'd make a mesh out of blocks only to have it turned back into columns, which is Recast's own first step. So our terrain answers in columns directly, "here's ground at this height, and a tree trunk above it", and floors and crates from ordinary meshes are added to the same columns. In our prototype a tile of 16 × 16 metres took 0.34 ms that way, against 2.3 ms.

In a game, the tile that was dug is rebuilt first, on a thread no frame waits for, and the old one stays in use until the new one is there. An NPC that was on its way over the hole has another way 84 ms after the dig. During that, the slowest frame of navigation and movement was between 0.6 and 1.8 ms.

It was the "no frame waits for" that we got wrong. The tiles were built on the same pool of threads that a game step uses. So each step politely waited for the tiles that had got in line before it. A server with 5,000 NPCs sent 3.5 updates a second instead of 30, until its map was finished. The work has threads of its own now, at a lower priority.

:::gallery
![A guard on patrol. The yellow line is where they are going](./assets/dig-before.jpg)
![The hole is there, and the way still goes across it](./assets/dig-hole.jpg)
![The map has been rebuilt, and the way goes around](./assets/dig-around.jpg)
:::


*We stepped the game slowly for these pictures, so don't read a time from them. The 84 ms are from the measurement.*

## Loading a crowd

Then came the one we're a little embarrassed about. Loading a level with 1,000 people took 1.9 seconds. Fine. 4,000 people took 22.6.

Four times the people, twelve times the time. When something grows like that, someone in there is looking at everything once per everything. Here it was a chain of innocent things. Each person's animation is a graph in a file. When a person came to life, that file was looked up in the project's index. And the binding of new people was allowed 2 ms of a tick, so that the game doesn't freeze while they arrive.

Every one of those choices is sensible with 20 people. Without the lookup for each person, 4,000 people take 2.3 seconds.

![Bars: 1,000 people 1.9 s before. 4,000 people 22.6 s before and 2.3 s after](./assets/loading.svg)

We found two more like it. Every change to a person was being written into a history that nobody reads. And every footstep raised an event, 4,687 of them in one frame at the largest crowd, for which nobody was listening.

There's a pattern here that we keep running into. With a large enough crowd, the thinking isn't what costs. It's politeness: telling everyone about everything, in case somebody cares.

## What should I be doing?

A behaviour is a tree that's read from the top. Is there a target? Fight. Was there a noise? Go and look. Otherwise patrol. For 10,000 NPCs in which nothing happened, reading all those trees to arrive at "patrol, as before" took 14 ms a tick.

The way out is to ask a cheaper question first. Not "what should you do", but "could the answer be any different from last time?". For that, something must have happened: a task ended, a timer ran out, what they sense changed, or a script wants something. That question changes nothing, so all cores can ask it at once, and the trees are only read for those who answer yes, for at most 1.5 ms a frame. If there are more, those who have waited the longest go first.

That last part is the principle we ended up using everywhere. When there's too much to do, don't make the frame longer. Make somebody wait, and make it the one who has waited the least. In a battle of thousands your guards notice you a fraction of a second later. We think that's what battles are like.

The same goes for eyes. Each NPC looks around about seven times a second, taking turns. Who's in range comes from a grid. Side, distance and angle are checked before any ray is cast, since those are nearly free and get rid of nearly everybody.

Before this, by the way, our NPCs could see through hills. The physics only keeps the terrain around things that move, so a ray across a valley hit nothing. Now the ground answers for itself, from a small record per map tile. And because it's the same record that's rebuilt when somebody digs, a guard sees you 135 ms after you've dug through the ridge between you.

| 10,000 NPCs of two teams, everyone with enemies in sight | |
|---|---:|
| Looking and listening, a frame | 2.6 to 2.9 ms |
| Each one looks | 3 to 4 times a second |

## Why is it standing there?

If you make a game with NPCs, you don't spend your evenings on speed. You spend them asking one of these people why they're standing in a corner.

A decision is easy to explain at the moment it's made, and impossible to explain a second later. So when someone is watching, each decision is written down with its cause: this value changed, that task failed. Press F9 in the game and you see it over people's heads, with the way they mean to go, and what they see and hear. Open the behaviour in the editor and pick one of them, and the cards light up as it runs. Below them is the more useful half: why nothing that comes *earlier* in the tree is running. "Fight needs Target is set."

![Watching one guard think. The Wait card is lit, and below it says why the branches before it don't run.](./assets/watching.jpg)

With nobody watching, none of that is recorded. It costs what it costs only for the one you're looking at.

## Small steps nobody sees

One more, and it's our favourite kind, since it's about what a pixel is.

A person 200 metres away who walks at 1.4 m/s moves 2.3 cm in a frame. At that distance it's a fraction of a pixel. If you move them every fourth frame, by 9 cm, no one can tell, and three quarters of the work is gone.

So with more than 500 people about, each waits with their next step until it would be large enough to see from the nearest player: 2 mm for every metre between the two. They go the same way at the same speed in fewer, longer steps. Between them, they are one small slot in an array, pushed along with their last speed so that others still walk around them.

We had this wrong at first. Far people made jumps of up to half a metre when time was short, because the budget and the step length were the same knob. Now people wait longer between *decisions* when time is short, but their steps stay as small as they were.

The setting for all of it is one number in the project: how many milliseconds of a frame NPCs may take. With 10,000 of them on their way it can be kept to 1.8 ms, and at the tightest setting 1.3, which is as low as they go.

## 0.13 milliseconds for an hour of motion

People who walk should look like they walk. For that we use motion matching: record someone moving for an hour, and several times a second ask "which moment of that hour fits best to how this body stands and where it's going?". Then play from there.

An hour is about 100,000 poses. Ours compared the question with each one. That took 27 ms, for one character.

The better way is to never look at most of them. Poses that look alike are put in groups when the recording is prepared, and each group knows the box that its poses fit in. If the box as a whole is farther from the question than the best pose so far, no pose in it can win, and the group is skipped without looking inside.

| Recording | Poses | Before | After |
|---|---:|---:|---:|
| 10 minutes | 18,000 | 4.5 ms | 0.03 ms |
| 1 hour | about 108,000 | 26.7 ms | 0.10 ms |
| 19 hours | 2,062,854 | 808 ms | 0.76 ms |

That's the prototype, on the public [100STYLE](https://zenodo.org/records/8127870) recordings (Mason, Starke and Komura, CC BY 4.0). In the engine an hour takes about 0.13 ms. It's exact: in 2,400 random tests it gave the same answer as looking at everything. A box can only rule out what couldn't have won.

It also gets a better question now. Usually you guess where a character is going from its speed. An NPC doesn't need to guess, because it has a route with corners in it. So the animation is told the next four seconds of the real way, and begins to turn before the corner and slows down before the end.

## A server with 10,000 of them

On a server there's no screen, and there are 250 players. Each of them sees some of the crowd, so nearly everybody is close to somebody, and most of the tricks with distance don't work.

| 250 players, 10,000 NPCs, four cores shared with the players | Before | After |
|---|---:|---:|
| A tick, median | 54.5 ms | 22.8 ms |
| Slowest 1% | 72.5 ms | 32.5 ms |

A tick has to fit into 33.3. The four things that got it there are all in this post by now: decide when something happened, move when it shows, take turns looking, and don't look through your own team for enemies. That last one is almost silly. Each NPC went through everyone nearby to find the ones who are on the other side, and in a town of guards nearly everyone nearby is on yours. Each side has a grid of its own now.

A world can also be split between several servers, and then a guard has to belong to one of them. They think on the server whose ground they stand on. When their round leads over the border, they go over with everything they've been told and carry on on the other side. Our test has a guard who walks back and forth over one, and looks for a moment in which there are two of them, or none. ([That's not a silly thing to look for.](/2026-12-24-object-came-back-twice))

## And then we drew them

All of that is about a frame that nobody sees. On our Windows laptop (an ARM64 machine with an NVIDIA RTX Spark, release build, 1920×1080, ray tracing on) we put the people into a street.

| People | Frame | Game step | Drawing, CPU | GPU |
|---:|---:|---:|---:|---:|
| 0 | 6.8 ms | 0.1 ms | 4.4 ms | 6.0 ms |
| 1,000 | 23.1 ms | 7.5 ms | 14.7 ms | 10.3 ms |
| 10,000 | 90.0 ms | 48.6 ms | 34.5 ms | 11.5 ms |

Eleven frames a second. And look at the last column. From 1,000 to 10,000 people the graphics card has 1 ms more to do. It's bored. Everything is waiting for the processor to say where everyone's knees are.

3.5 ms for walking had become 48.6 for the game step, because these people have bodies. Every one had an animation to advance, even when nobody could see it. Moving 10,000 objects set off a check, once per moved part, whether something that's meant to be fixed had been moved, and that alone was 16 ms on the cloud machine.

There were two rounds of this. First, people far away came to share poses. If you're 100 metres off and walking, there are a limited number of moments in a walk, and all the people in the same moment can show one body. Of 10,000 people, about 9,750 share. Then the stepping itself: there are still 10,000 of them to advance in every frame, but each costs about a third of what it did, and the footstep that nobody hears isn't announced.

| 10,000 people on the street, one run each | Before the second round | After |
|---|---:|---:|
| Frame | 71.1 ms | 52.8 ms |
| Slowest 5% | 84.8 ms | 59.0 ms |
| Game step | 33.9 ms | 19.9 ms |
| Drawing, CPU | 30.3 ms | 28.9 ms |
| GPU | 15.3 ms | 14.8 ms |

![Bars before and after: game step 33.9 to 19.9 ms, drawing 30.3 to 28.9, GPU 15.3 to 14.8, whole frame 71.1 to 52.8](./assets/laptop.svg)

From 14 to 19 frames a second. It isn't smooth, and now it's the drawing's turn: 29 ms of processor time to tell the graphics card about people who mostly look the same. About half of it is handing over the meshes, and in that, 8 ms is for keeping up the scene that rays are traced in. Most of it runs on one thread. A later change has halved a good part of it on the cloud machine, and we haven't measured that one on the laptop.

For a while, some of them had no legs. That's [a story of its own](/2026-12-24-no-legs).

## What is not done

- 10,000 people on the screen at 60 frames a second. We're at 19, on one laptop, and we need to be at a third of the time.
- The 3.5 ms is for plain objects. Someone with a character body, who can be pushed and falls off ledges, is moved by the physics, and we haven't measured thousands of those.
- The network has only met people of about one size who all give way. Larger bodies are described to it as if they were that size, and we don't know how far that stretches.
- An NPC who was pushed aside while standing doesn't walk back to where it stood.
- A walkable map that follows the player through a world larger than its box, and one for the side of a planet.
- They are all the same person.
