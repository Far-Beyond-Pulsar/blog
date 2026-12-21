---
title: "We put neural networks in three places in a fluid solver. One beat the classical method"
date: "2026-12-21"
author: ["tristanpoland"]
tags: ["rust", "wgsl", "pulsar", "fluids", "simulation", "machine-learning", "neural-networks", "multigrid"]
description: "Three places a network can go in a real-time fluid solver, each measured against the classical method at the same cost. A pressure network lost to one multigrid V-cycle, a learned upscaler helped one family of scenes, and a 514-parameter scattering network in the renderer is on by default. The wrong turns on the way."
thumbnail: ./assets/thumb.jpg
---

At 01:29 on 21 December a training run finished on the CPU of the workstation everything in this post ran on. It had spent 830 seconds teaching a 39,613-parameter network to solve the pressure equation of a fluid simulation, in Rust, with no Python and no machine learning library anywhere in the build. On 160 held-out problems the network, followed by two cheap smoothing sweeps, left a median of 0.189 of the error it started with. Sixteen of the same sweeps without the network left 0.366. The network won on 80 percent of the cases.

About three hours later the same network ran on the GPU inside the real solver, on states the solver had produced itself, and lost to one multigrid V-cycle at every time budget we measured.

That is the short version of a night that set out to build neural fluid simulation for Pulsar, and the result is mixed. There are three places a network went. The pressure solve, where the network lost to the classical method. The upscaler, which gained about 12 percent in error pooled over our scenes, nearly all of it in one family, and is slightly worse on another. And the renderer, where a 514-parameter network predicts multiple scattering and is on by default, because there is no cheap exact method for it to lose to. The first two, which took the night to train and measure (eighteen networks, one killed halfway), are settings that are off by default. The classical solver underneath turned out to be the part worth writing about at least as much, and it is where most of our bugs were.

Everything below ran on one machine: an RTX 4090 and a Ryzen 9 9950X3D, wgpu 30 with Vulkan, WGSL compute shaders, headless. The GPU was shared with other work for most of the night, so the notes mark which timings were taken on a quiet card. Networks were trained on the CPU.

:::gallery
![Smoke rising from a floor emitter and rolling around a sphere, 96x160x96 cells](./assets/plume_sphere.gif)
![Water poured over a stack of rocks into a pool, 3.5 million particles](./assets/hero_waterfall_rocks.gif)
:::

Both of those are the solver this post is about, rendered by its own headless renderer, one simulation step per frame or a fixed number of steps per frame. No frame is touched up.

## What a network would have to beat

A fluid simulation on a grid does the same few things every step. It moves quantities along the velocity field (advection). It adds forces such as gravity. Then it makes the velocity divergence free, which means that for every cell as much flows out as flows in. That last part is the pressure projection, and it is the one everyone wants to speed up, because it is the only part that is global. Push on one side of a closed box of water and the far side has to know about it in the same step.

Our grid is the staggered one Harlow and Welch introduced in 1965 and every fluids course still starts with (Bridson's *Fluid Simulation for Computer Graphics* is where most of us learned it). Velocities live on the faces of the cells, one number per face, the flow through that face. Everything else lives at the cell centres.

![A staggered grid: blue arrows on vertical faces, green arrows on horizontal faces, amber dots at cell centres; two AIR cells top right, one SOLID cell bottom right](./assets/mac-grid.svg)

The divergence $D$ of a cell is its outflow minus its inflow, summed over its six faces. The projection finds a scalar $q$ per cell (pressure, scaled by $\Delta t/\Delta x$ so that it has units of velocity) such that correcting every face velocity by the difference of $q$ across it removes all of $D$. Per fluid cell that is one linear equation:

$$
(A q)_c = \sum_{f \in \text{faces}(c)} \beta_f \,(q_c - q_{\text{nb}(f)}) = D_c, \qquad \beta_f = \frac{\rho_{\text{ref}}}{\rho_f}
$$

$\beta$ is where the fluids differ. A face between two heavy cells has a small $\beta$: the same pressure difference moves heavy fluid less. That one coefficient is what lets the solver handle heavy gas pouring through light gas, and honey sinking through water, with no special case per fluid. Gravity acts on everything equally and the variable-density projection sorts out the rest. Cells labelled AIR hold $q = 0$, which is how a free liquid surface and an open side of the domain look to the equation. A face that touches a SOLID cell has $\beta = 0$ and keeps whatever velocity the collider gives it.

A matrix $A$ like this, for a 128³ grid, has two million unknowns and seven non-zeros per row. Nobody builds it. Every solver here applies it as a stencil.

One step, gas or liquid, looks like this:

![One simulation step: cells and faces, advect, forces, project, then a density band and the volume march; the liquid adds particle transfers around the projection. Three dashed tags mark where networks plug in.](./assets/step.svg)

The design note written at the start set the budget: a whole step in about 4 ms at 128³, at most 1 ms of it in the projection. It also set a rule that decided how the night went: every number in a document has to come from a test or a measurement, and every learned part is compared against a real classical baseline, measured the same way.

### The sign we got wrong in the contract

The design note had the velocity update as $u' = u - \beta (q_{hi} - q_{lo})$. That is the textbook form for pressure, and it is wrong for $q$ with the operator written as above. With $A q = D$ and $A$ positive, the correct update is

$$
u'_f = u_f + \beta_f\,(q_{hi} - q_{lo})
$$

and with the minus sign the divergence after the "projection" is twice what it was before. The two crates written first against that contract, the CPU trainer and the GPU solver, each found it on their own, because each had a test that asserted the divergence after the update instead of checking the formula. The trainer's test asserts both directions now: relative divergence about 1e-6 with the plus sign, and at least half the original with the minus sign. We kept $A q = D$ (it is what the network learns), fixed the update, and corrected the design note.

That kind of bug is easy to carry for weeks in a solver that "looks fine": smoke still rises when the projection is half broken, just with too much compression. A test that measures the property you want is cheaper than any amount of looking.

## Multigrid, the baseline that did not move

The simple ways to solve $A q = D$ are relaxation sweeps. Jacobi replaces every $q_c$ by the value that would satisfy its own equation if the neighbours were right. Red-black Gauss-Seidel does the same in two passes over a checkerboard colouring, so that each half uses the other half's fresh values; on a GPU that is two dispatches per sweep. Both remove error that changes from cell to cell quickly. Smooth error, the kind that spans the whole domain, they barely touch: information moves one cell per sweep, and a 128-cell-wide problem would want hundreds of sweeps.

Multigrid fixes that by noticing that smooth error on a fine grid is rough error on a coarse one. Sweep a couple of times, compute the residual $r = D - A q$ that is left, restrict it to a grid half the size, solve the same kind of problem there (recursively), interpolate the correction back up and add it, and sweep again. One trip down and up is a V-cycle.

![A V-cycle from 128 cubed down to 8 cubed and back, and a W-cycle that visits the two coarsest levels twice](./assets/vcycle.svg)

Ours coarsens 2x2x2 until every side is at most 8 cells. A coarse cell's $\beta$ is the mean of the fine faces it covers, which re-discretises the same operator at twice the spacing. Restriction is half the block sum of the fine residual and prolongation is trilinear, renormalised over the coarse cells that are not solid. The smoother is red-black Gauss-Seidel, two sweeps on the way down and two on the way up. The coarsest level runs in one workgroup, its values in shared memory, 32 to 64 sweeps in a single dispatch, and that kernel got faster on the last day by reading each thread's stencil into registers once instead of on every half-sweep.

The default is two V(2,2) cycles a step, warm-started from the previous step's $q$. In the solver's tests, after one projection on a 32³ box with density layers and a solid ball, the divergence left relative to $\max|D|$ is 1.9e-6 for the exact conjugate-gradient solver, 4.7e-3 for four V-cycles and 2.7e-3 for 200 Jacobi sweeps. The convergence factor per cycle, the fraction of the residual each cycle leaves, is 0.165 for constant density and 0.183 across a 1:100 layered interface.

It has a weak spot. A checkerboard of 8-cell blocks alternating density 1 and 100 drops the V-cycle's factor to 0.685, because a coarse cell that averages a heavy and a light block cannot represent either. A W-cycle, which visits the coarse levels twice, brings it to 0.262, and visiting the bottom two levels twice brings it to 0.150, for about 15 percent more cost. That is a setting, off by default. Our real scenes never get near that contrast.

![Residual per cycle at 64 cubed: constant and layered cases fall straight to the f32 floor, the checkerboard V-cycle stalls near 2e-2, both W-cycles keep falling](./assets/mg-convergence.svg)

One more thing from this stage that matters later. With an obstacle in the flow and open sides, a plain warm-started V-cycle per step over-corrected: the worst cell's divergence came out at 4.4 times $\max|D|$, worse than not projecting. Scaling the coarse correction by 0.9 brought it to 0.028. We never found the cause. A prolongation that knows about the solid next to it would be the proper fix, and the damping is a patch over not having one.

This is the solver the networks had to beat. Two V-cycles are the largest single stage of a 128³ step (the stage-by-stage numbers are in the Speed section), and the exact answer is a few more cycles away whenever you want it.

## Teaching a network to solve for pressure

The idea is Tompson, Schlachter, Sprechmann and Perlin's, from *Accelerating Eulerian Fluid Simulation With Convolutional Networks* (ICML 2017): replace the iterative pressure solve with a convolutional network that reads the divergence and the geometry and writes the pressure in one pass. A network costs a fixed amount, it parallelises perfectly, and if it is right enough, a few sweeps clean up the rest.

If you write graphics code and have never trained a network, the pieces are less exotic than they sound. A 3D convolution layer is a stencil, the same kind of thing as the solver's 7-point Laplacian, except that it is 3x3x3, it reads several input channels and writes several output channels, and its weights are learned instead of written down. Stack a few with a cheap non-linearity between them (we use LeakyReLU: negative values are multiplied by 0.01, positive ones pass) and you have a function that can represent a lot more than a fixed stencil can.

The problem with stacking stencils for pressure is reach. Each 3x3x3 layer sees one cell further. Pressure depends on the whole domain. A U-Net (Ronneberger, Fischer and Brox, 2015, designed for medical image segmentation) is the usual answer and it looks a lot like a V-cycle: a few layers at full resolution, halve the grid, a few layers there, halve again, and then come back up, at each level concatenating what the way down computed at that resolution (the skip connection) so that fine detail is not lost.

![The 4-level U-Net: 10 input channels, convolutions 10 to 4, 4 to 8, 8 to 16 and 16 to 24 on the way down, concatenations and convolutions back up, a 1x1 output layer, then two red-black sweeps](./assets/unet.svg)

The inputs, per cell, are ten channels: the divergence, last step's $q$ (the warm start), the six face coefficients, and two flags for AIR and FLUID. The divergence and warm start are divided by $\max|D|$ and the coefficients by their maximum, so the network sees numbers of order one whatever the scene's units; its output is scaled back. The last layer is initialised to zero, so before any training the network outputs $q = 0$ exactly, and everything it learns is a departure from that.

Its size was set by the budget. With widths 4, 8, 16 and 24 it has 39,613 parameters and does 3,480 multiply-adds per full-resolution cell, 2,380 of them at level 0. At 128³ that is about 7.3 billion multiply-adds per call. Before it existed on the GPU, the trainer's notes said in so many words that fitting that into a millisecond was unverified and probably memory bound.

### Data, loss and training, in Rust

A network learns from examples, so the first thing to write was a generator of pressure problems with known answers. It makes random cases on 32³ grids: smooth and turbulent divergence fields, random solid blocks, density blobs and layered interfaces with a density ratio drawn log-uniformly between 1 and 1000, random free surfaces, and a warm start that is zero half the time and a noisy, rescaled version of the answer otherwise. The answer comes from a conjugate-gradient solve in f64 on the CPU, preconditioned by a CPU multigrid, run to a relative residual of 1e-6; that takes 9 to 19 iterations at 32³.

The loss is what training minimises, so it is where you say what "right" means. Ours has three terms per case, each normalised so a case with large numbers does not drown the rest:

- how far the predicted $q$ is from the CG answer (supervised),
- how far $A q$ is from $D$ (the physics, the thing the solver actually cares about),
- how far $A q$ is from $D$ after the two polishing sweeps that will follow the network in use.

The third term means the training sees the whole method, network plus sweeps, so the network is free to leave exactly the kind of error that two Gauss-Seidel sweeps remove well. To train through the sweeps you need their derivative, and red-black Gauss-Seidel is linear in $q$, so its exact adjoint is another pair of sweeps run backwards. The trainer has that, and a gradient check that compares every analytic derivative with a finite difference (median relative error 4e-4 for the full loss).

Training is the usual loop. Take a batch of 16 cases, run the network forward and keep every intermediate tensor, run backward through a hand-written tape to get the derivative of the loss for each of the 39,613 weights, and move the weights a little against it. "A little" is Adam (Kingma and Ba, 2015), which keeps a running average of each weight's gradient and its square and scales the step per weight; the learning rate starts at 2e-3 after a 100-step warm-up and decays along a cosine to 2e-5, and gradients are clipped at a norm of 10 so that one bad case cannot throw the weights across the room. Each step took about 0.13 s on the CPU; the convolution kernels are plain Rust with AVX2 code paths and rayon over planes.

Every 250 steps the trainer evaluates on a held-out set: 160 cases from the same generator, never used for training.

![Median residual on 160 held-out cases over 6000 training steps: the network alone levels off near 0.40, network plus two sweeps near 0.19, below the 0.37 of 16 plain sweeps](./assets/train-proj.svg)

At the end, network alone left a median residual of 0.40. Network plus two sweeps left 0.189, and it beat 16 sweeps on 80 percent of cases. Trained at 32³, it did as well at 64³ (94 percent of cases), which is the point of a fully convolutional network: it has no idea how big the grid is. At a fixed 1000:1 density ratio it won only 63 percent of the time.

The same table had a row that should have worried us more than it did. Four iterations of multigrid-preconditioned CG from the same warm start left a median residual of 0.04, and the error in $q$ itself was 0.01. The network plus two sweeps had a residual of 0.189 and a $q$ error of 0.38. Those two numbers measure different things. The residual says how badly the velocity update would fail to be divergence free. The $q$ error says how far the pressure is from the true pressure. The network had learned to remove the rough part of the residual and leave the smooth, domain-wide part of the solution mostly alone. A four-level U-Net at 32³ has a receptive field that cannot carry the global low-frequency part of a Poisson solution, and that is exactly the part a V-cycle's coarse levels are built for.

We tried more capacity. A five-level network with 239,185 parameters and 16,286 multiply-adds per cell, 4.7 times the budget, brought the median to 0.12. A fifth level and an extra input channel on the small network moved it by about 0.01, which with a single training seed per configuration is noise.

## On the GPU, and the comparison that mattered

The GPU version of the network is generated WGSL: grid dimensions, channel counts and weight offsets are baked into the shader source when a network is installed, tensors are stored channel-last as vec4s, the weights sit in uniform arrays, and the whole network is one compute pass. The first version took 0.43 ms at 64³ and around 1.4 to 1.6 ms at 128³. Blocking outputs in registers (each thread computes 2x2x1 cells on the large levels, but only where the output channels times the block fit in eight registers; one 40-to-16 layer blocked that way spilled and took 32 ms) and splitting vec4 outputs across threads on the small levels brought it to 0.228 ms at 64³ and 0.99 ms at 128³. Timed again in the afternoon, three rounds on the final build, it was 0.231 and 1.03 ms; the network had not changed, so that difference is the run and the load beside it. The level-0 convolutions are about 70 percent of the time. Half-precision intermediates were not tried. The GPU output matches the CPU forward pass to 7.5e-6 relative on twelve cases.

So the network fits in a millisecond. Fitting was the entry condition. What we needed to know was whether a millisecond of network buys more than a millisecond of multigrid.

![How the comparison was set up: same states, same metric, same clock, same budget, held-out scenes; a sketch of a classical cost-error curve with a learned point above it at the budget line](./assets/equal-cost.svg)

To answer that fairly the solver dumped 414 real projection problems from its own runs: six gas scenes and four liquid scenes, at one or two sizes each, every one a whole domain with its real warm start and an exact answer from the GPU CG solver. Then every method ran on the same states inside a closed loop of 100 steps per scene, timed with GPU timestamps around the whole projection stage (divergence, solve, gradient), and scored by $\max|\operatorname{div} u| / \max|D|$, the worst cell's leftover divergence.

![Divergence left against GPU time at 128 cubed: multigrid V(2,2) runs from about 0.085 at 0.65 ms down to 0.001 at 2.2 ms, W(2,2) cycles sit just above it; every U-Net configuration sits between 0.14 and 1 at 1.2 ms or more; a dashed line marks the 1.28 ms of the 3,588 multiply-add correction network with two sweeps](./assets/proj-pareto.svg)

We ran this comparison twice. The first run was on the solver as it stood that night. In the afternoon, after the dispatch fusions described in the Speed section had made every multigrid cycle about a fifth cheaper, we ran it again on the same scenes: three passes over all the methods, interleaved, medians of the GPU times. The accuracy came out bit for bit the same, so only the times moved, and the numbers here are the afternoon's.

At 128³, one V(2,2) cycle reached 8.5e-2 in 0.65 ms. The night's run had 0.94 ms, and the same benchmark run just before the fusions 0.83 ms. One W(2,2) cycle reached 5.7e-2 in 0.79 ms and two V(1,1) cycles 6.9e-2 in 0.83 ms. The network costs 1.03 ms on its own and 1.20 ms inside the stage, so no neural configuration fits a 1 ms budget at all. Around 1.6 ms, three V-cycles reach 3.5e-3 in 1.59 ms; the network plus eight sweeps reached 0.50 in 1.61 ms, and the network used as the starting guess for one V-cycle reached 0.14 in 1.70 ms. At 64³, one V-cycle left 4.2e-2 in 0.19 ms and the network plus four sweeps left 0.40 in 0.29 ms. Multigrid won accuracy per millisecond on every real state we measured, by a factor of about 10 to 250. We first wrote one to three orders of magnitude, and the top end of that was too high. The fusions made the gap wider, because they sped up the cycles and the sweeps and left the network's convolutions alone.

The network does win somewhere. On synthetic cases at 1000:1 contrast, network plus one V-cycle reached a median residual of 0.19 in 0.25 ms, where two V-cycles reached 0.82 in 0.21 ms. Plain multigrid needs a third cycle to match it, and that third cycle got cheaper too: three V-cycles now reach 0.19 in 0.31 ms, where the first run had 0.42 ms, so the network's lead there shrank from 0.13 ms to 0.05 ms. It is not uniform across cases either. At the 95th percentile three V-cycles leave 3.2 and the network plus one cycle 6.1. The real scenes have a face-coefficient ratio of at most 3 for gases and 1.4 for liquids. They never get near that regime.

There was one more check, and it is a fair one to make before throwing a network out: does the picture care? At 64³, three seconds into a smoke plume, the relative L2 difference from a run with the exact solver was 0.003 for two V-cycles and 0.108 for the network plus two sweeps. By eye the better methods were indistinguishable at that resolution, the plume rose with the right shape in all of them, and the network's runs kept smoke mass within 0.2 percent of the exact run. They also showed no grid-scale noise, which plain relaxation with only eight sweeps did. So nothing about the network's projection is visibly broken. Per millisecond, it is worse than the method sitting next to it.

### Looking at stored states

The numbers above are medians over hundreds of states, so we wrote a small CPU-only tool for this post that loads one dumped state, runs the CPU reference of each network and a few classical methods from the same warm start, and slices the middle of the volume. It runs entirely from stored data and the CPU forward pass in `nf_neural`. One caveat: the CPU multigrid in the trainer crate uses piecewise-constant interpolation and is much weaker than the solver's GPU multigrid, so the last column uses two iterations of multigrid-preconditioned CG, which on this kind of state lands close to what the solver's single GPU V-cycle reaches.

We ran it on every stored state of two held-out scenes. Each frame of the two animations below is one stored state, in step order, with the colour scales fixed over the whole run. States were dumped every 10 or 11 solver steps for the gas and every 19 or 20 for the liquid, so a frame skips that many steps. The vortex ring weakens and its largest $q$ falls about fifty-fold over the run, so its $q$ row uses a log scale.

![Held-out vortex ring run at 64 cubed, one frame per stored state from step 3 to step 139: rows show q, the residual and the error in q for exact CG, the warm start, the 10-channel network plus two sweeps, the round-2 correction network with and without two sweeps, 16 sweeps and two multigrid CG iterations](./assets/proj-vortex.gif)

Read the middle row first. At step 55, the warm start, last step's $q$, already leaves only 0.14 of the residual, because the flow did not change much in one step. The 10-channel network plus two sweeps leaves 0.23. It made things worse than doing nothing on 12 of the 14 stored states; only the first two frames are exceptions. In the residual row, the warm start's error sits around the ring; after the network it is spread over the whole slice.

That network had never seen a warm start this good. In its training data the warm start was zero half the time and noisy the other half, and nothing in the generator looked like a vortex ring. On the liquid it did something stranger.

![Held-out water and honey pour at 80x56x40, one frame per stored state from step 4 to step 580: the 10-channel network puts positive pressure inside the two falling streams, where the exact solution has none](./assets/proj-honey.gif)

The exact $q$ in a pouring liquid is close to hydrostatic: zero at the surface, growing with depth in the pool. The 10-channel network painted strong positive pressure down the two falling streams, with a $q$ error of 1.1 at step 262, larger than the answer. From step 43 on, its error stays between 0.7 and 2.0 on every stored state. Nothing in the synthetic generator had thin vertical columns of fluid surrounded by air.

This is the first time distribution shift bit us, and it was not the last. A network is only tested on the kind of data it was evaluated on. Our held-out set came from the same generator as the training set, so it measured how well the network had learned the generator.

## Round 2: train on what the solver sees

So the second attempt trained on the solver's own states. Of the 17 scene-and-size combinations in the dumps, two whole scenes were held out entirely (the vortex ring gas and the water-and-honey pour liquid) and every tenth state of the rest was kept for choosing the best checkpoint. Each training sample was a real dump 70 percent of the time and a synthetic case otherwise, with the synthetic generator changed to make mostly good warm starts and low contrast.

The network changed too, in three ways that are worth knowing if you try this yourself.

It predicts a correction to the warm start instead of the whole answer: $\hat q = q_{\text{prev}} + \text{net}(\ldots)$. With the last layer starting at zero, the untrained network returns the warm start exactly, which on real states is already a decent answer. This is the residual-over-baseline idea that comes back in the upscaler: let the network spend its capacity on the difference from something cheap and good.

It gets an eleventh input, the current residual $D - A q_{\text{prev}}$, and everything is scaled by the largest residual instead of the largest divergence, so that a state that is nearly solved does not look like a state with nothing to do.

The loss uses logarithms of the relative errors. Without them, a state whose residual improves from 1e-1 to 5e-2 counts a hundred times as much as one that improves from 1e-3 to 5e-4, and the network learns to ignore the easy, well-warm-started states that make up most of a real run.

We trained three sizes on the CPU in 7 to 14 minutes each: 470 and 825 multiply-adds per cell (1x1 convolutions at full resolution and learned stride-2 convolutions in place of pooling), and 3,588 (3x3x3 everywhere, the same shape as the first network plus one input).

The cheap ones did not help. On the held-out vortex ring, the 470 network on its own left a residual of 0.15 where the warm start left 0.095. With one sweep after it, it reached what four or five plain sweeps reach. Going from 470 to 825 multiply-adds changed nothing measurable. A network without a 3x3x3 convolution at full resolution cannot see the neighbours of the cell it is correcting, and that seems to be the limit. Width was not.

The 3,588 network was the first that was useful on its own. On the held-out gas it left 2.2e-2 alone and 1.6e-2 with two sweeps. The solver's own single V(2,2) cycle reaches a median of about 1.6e-2 on the dumped gas states. So it matches one V-cycle in accuracy, and the question is what it costs, which nobody had measured. The GPU kernel takes ten inputs and has no delta output, so it cannot run this network as it is. We timed its exact layer shape instead, with the eleventh input dropped; the kernel pads the input to twelve channels either way, so every convolution does the same work. It takes 1.03 ms on its own at 128³ and 1.28 ms in the projection stage with its two sweeps, and the residual input the kernel does not compute adds about 0.05 ms more. One V-cycle takes 0.65 ms for the same stage. That is one V-cycle's accuracy at about twice its cost. We first wrote that it was a tie at a similar cost, by setting the first network's 0.99 ms beside a V-cycle time from before the fusions; the real comparison is worse for the network. On the held-out liquid it was behind: 4.4e-2 after two sweeps, where the solver's two V-cycles reach about 1.6e-2 on the dumped liquid states, and sixteen plain sweeps reach 1.5e-2 over the held-out scene.

And then there is the part a network cannot do at all. Two more V-cycles take multigrid to about 1e-3. There is no "run the network again" that converges; a network is a fixed function, and feeding it its own output does not keep halving the error. Multigrid-preconditioned CG will go to 1e-5 if you ask it to.

In the panel above, the correction network is the fourth and fifth column. Its residual on the vortex state is 6.2e-2, better than 16 sweeps (7.8e-2) and worse than two multigrid CG iterations (4.3e-2). Its $q$ error is 2.6e-2 against 6.1e-3 for multigrid. It corrects the residual well and the pressure less well, the same pattern as the first network, smaller.

So the learned projection is in the solver as `ProjectionKind::Neural`, with the 10-channel network embedded in the binary and others loadable from a file, and it is not the default. In the engine it is not built at all, because the engine leaves the CPU trainer crate out of its build. If your content has extreme density contrast, it is there to try. Ours does not.

Things we did not try, and would try next: using the network inside the V-cycle as a smoother or a coarse-grid correction, where it only has to be good at one band of frequencies; half-precision inference; more than one training seed per configuration; and training with more than 17 scene configurations. The 3,588 network was still improving slowly when training stopped at 6,000 steps.

Two wrong turns from this stage that cost time and had nothing to do with fluids. The trainer binary and the upscaler's trainer were both called `train`, and both landed as `train.exe` in the shared target directory, so `cargo run --bin train` once ran whichever had been built last. And another job writing to the same output folder name overwrote two training logs and killed one run. The reruns went into their own folder, and the binaries are now `nfn_train` and `upres_train`.

## Liquids, and the bug they found in the solver

The liquid is FLIP, on the same grid and the same projection. Particles carry the liquid; the grid is scratch space for one step. FLIP itself is old (Brackbill and Ruppel's particle-in-cell work in the 1980s), and Zhu and Bridson brought it into graphics in *Animating Sand as a Fluid* (2005), the paper most graphics FLIP solvers cite.

![A FLIP step: particles scatter their velocity to nearby faces with trilinear weights, then the grid is labelled, forced, projected and extrapolated, and particles take back the change in grid velocity](./assets/flip.svg)

Each step, every particle adds its velocity times a trilinear weight to the faces around it, and the weights themselves to a second buffer; dividing gives a face velocity. On a GPU those adds are atomics from millions of threads in no particular order, and floating-point addition is not associative, so a float atomic gives a slightly different sum every run. We add integers instead: each contribution is scaled by 2^16, rounded, and added with an integer atomic, which gives the same sum in any order. Two runs of a 150-step dam break produce bit-identical particle positions.

Cells with a particle in them are FLUID, the rest are AIR. Gravity, viscosity for thick species, then the same projection with the AIR cells as a free surface. Velocity is extrapolated three layers into the air so that particles near the surface read sensible values, and then each particle takes back the change in the grid velocity (FLIP) blended with the new grid velocity itself (PIC) at 0.97 to 0.03. Pure PIC is smooth and viscous-looking; pure FLIP keeps detail but gets noisy. A density-correction push keeps particles from clumping, with its threshold raised to 1.25 after the first value (1.0) inflated the volume by 1.5 percent and piled particles against the walls once a wave broke.

The first warm-started liquid run blew up. $q$ reached 1e33 within ten steps. Run on its own, one V(2,2) cycle on a liquid state multiplied the residual by about 10: 0.07, 0.51, 4.8, 46, 448, 4,400.

![Coarse labels: the old rule made a coarse cell FLUID when any child was FLUID, the fix makes it AIR when any child is AIR; residual per cycle grows tenfold with the old rule and falls fourfold with the new](./assets/coarse-label.svg)

The cause was one line in the coarsening kernel. A coarse cell was labelled FLUID if any of its eight children was FLUID. For a gas with open sides that is fine. With AIR cells in the middle of the domain, the free surface, it means the coarse grids do not have the surface at all: they solve a problem with no $q = 0$ boundary where the real one has it, and the correction they send back up is for the wrong problem. Making a coarse cell AIR when any child is AIR keeps the boundary on every level, and the residual then falls by about 0.25 a cycle: 1.7e-2, 2.6e-3, 5.9e-4, 1.6e-4.

None of the gas scenes have interior AIR, so none of the gas tests could have found it. The solver's notes had even listed it as untested ("the liquid crate will exercise it"). There is now a regression test with a pool, a floating blob, a solid ball and a ledge.

The liquid scenes went through their own round of looking and fixing. The first ball splash was a dimple: a 2.6 m/s ball into a deep pool, seen from the front, mostly hidden behind the tank wall. At 6.5 m/s the sheet shredded into salt-and-pepper spray, one particle 2.5 pixels across. At 4 m/s with a smaller ball into a shallower pool there is a crown and a rebound jet that rises about 25 cm. Foam first read as snow, uniformly white on every fast thin region, and now depends on speed, aeration and a low-frequency noise and is capped. A fine comb pattern on shallow films is still there and we have not found its cause.

:::gallery
![A ball dropped into a shallow pool: crown and rebound jet, 4.5 million particles](./assets/hero_ball_splash.gif)
![A dam break through a field of pillars and up a ramp, 1.5 million particles](./assets/hero_dam_pillars_ramp.gif)
![Honey, water and oil stirred by a falling ball, 4.4 million particles](./assets/hero_layers.gif)
:::

The layered one is three species with different densities and viscosities. Nothing in the code knows that honey goes under water; the splatted cell density goes into $\beta$ and the projection does the rest.

![Waterfall debug view: the lit render, particle speed, a pressure slice and the surface height seen from above, with a stats strip that carries the simulated time](./assets/hero_waterfall_rocks_debug.gif)

The liquid has its own debug view: particle speed, the pressure in a slice (derived from $q$, and clipped near the bottom of deep pools) and the surface height from above.

## What the physics tests say

A fluid solver that looks right can still be wrong, and the fastest way to find out is to give it problems with known answers. These are the solver's asserting tests, numbers as measured.

A heavy fluid at rest under a light one in a closed box should stay at rest. After 50 steps the largest speed is 6.7e-8 of $\sqrt{gH}$ with the exact projection and 2.8e-6 with two V-cycles.

Species mass in a closed box, stirred at 1.5 m/s for 100 steps, drifts by 7e-7 relative. That number has a caveat. Neither semi-Lagrangian nor MacCormack advection conserves mass: without a correction, MacCormack with a limiter gained 53 percent in that test and semi-Lagrangian lost 8.8 percent, as stirring stretched the smoke into filaments thinner than a cell. The solver rescales each species after every advection sub-step when the domain is closed. Open domains and emitters get no such fix.

Rayleigh-Taylor, a heavy fluid over a light one with a small wave on the interface, has a linear-theory growth rate of $\sqrt{A g k}$, 5.551 per second for our setup. We measured 4.461, 19.6 percent low at 32 cells per wavelength; a one-off run at 128 cells per wavelength was about 10 percent low. The test asserts 25 percent. It is not within a few percent, and the cause is the interface smearing over a couple of cells.

![Rayleigh-Taylor mixing of a heavy dark blue gas over a light orange one, 128 cubed, slow motion, orbiting camera](./assets/rayleigh_taylor.gif)

The dam break has a classical answer from Ritter (1892): on a dry bed, the front of a collapsing column runs at $2\sqrt{g h_0}$. FLIP's fitted front speed between 0.2 and 0.55 s is 0.822 of that at 2.5 cm cells and 0.829 at 1.25 cm. Halving the cell size changes almost nothing, which says the gap is not resolution. Ritter's solution is shallow-water theory with no turbulence or bed friction, and our front is still accelerating in the window we fit (its instantaneous speed at 0.5 to 0.6 s is 0.92 of Ritter's). We claim agreement to 0.82 and no better.

![Front position against time: Ritter's line runs ahead of both FLIP resolutions, which lie on top of each other](./assets/dambreak.svg)

The liquid's volume, measured from particles over 500 steps of a sloshing tank, drifts by at most 0.17 percent, and the particle count never changes. Two liquids of density 1 and 3 side by side settle into layers, the heavy one's median height at 0.123 m and the light one's at 0.382 m against an ideal 0.125 and 0.375. Honey with a kinematic viscosity of 0.25 m²/s spreads at 0.60 of water's speed. No particle ends up inside a collider.

We also looked at every scene, which found things no test would. The first plume render showed nothing at all, white smoke against a bright sky and a hazy ground, until the backdrop went dark. MacCormack advection on velocity drew vertical grid-scale stripes and a sheet of spurious smoke below the sphere, so velocity is semi-Lagrangian by default and only the species use MacCormack. The hot plume rose as a laminar needle; the showcase adds a divergence-free random forcing to break it up, which is a stylistic choice and is labelled as such in the settings, because it is not turbulence in any physical sense.

The debug view renders panels straight from the solver state, with colour bars: the lit volume, density, speed, vorticity, pressure and the divergence that is left after the projection.

![Rayleigh-Taylor debug view: lit render, mixture density, speed, vorticity, pressure and the leftover divergence on a log scale](./assets/rayleigh_taylor_debug.gif)

The divergence panel is worth a second look. It is the honest residual of two V-cycles, a faint two-cell checker of 1e-2 to 1e-1 per second. It is real, and we left it visible.

## The upscaler, round 1: a result that did not survive contact

The second network idea was the one with the most published work behind it. Simulate on a coarse grid, then reconstruct a finer density field for display. Xie, Franz, Chu and Thuerey's *tempoGAN* (SIGGRAPH 2018) does this with an adversarial network that is trained to make plausible detail and to keep it coherent over time. Ours is deliberately less ambitious: a plain regression network that adds detail to an interpolation and is not allowed to change the amount of smoke.

![The upscaler: three convolutions at coarse resolution produce eight values per coarse cell, their mean is removed and they are added to a Catmull-Rom baseline, then clamped and rescaled so each parent's children keep its value](./assets/upscaler.svg)

All the network's work happens at the coarse resolution. Three 3x3x3 convolutions read the coarse density and solid fraction (and, in round 2, the coarse velocity) and produce eight values per coarse cell, one per child in the fine grid. Moving channels into space like that is the pixel shuffle of Shi et al. (CVPR 2016), and it is why a 2x upscale costs only about 1,404 multiply-adds per fine voxel.

The eight values become a residual over a baseline. The baseline is Catmull-Rom (cubic) interpolation of the coarse field, shifted so that each coarse cell's children average to that cell's value. The network's eight values have their own mean subtracted, so they cannot change a parent's average either; they can only move density between siblings. Last, a correction clamps negative values to zero, zeroes the inside of solids and rescales each set of children so their mean is exactly the coarse value. Mass is conserved to f32 rounding regardless of what the network does, so there is nothing for it to learn about conservation and nothing for it to get wrong.

Starting from a baseline matters for training as much as for safety. With the head initialised to zero, the untrained network is exactly cubic interpolation with conservation, and every training step is spent learning what cubic gets wrong. A network that had to learn interpolation from scratch would spend its first thousand steps getting back to where cubic starts.

The data was 90 scenes from six randomised families (smoke plumes, hot plumes, vortex rings, smoke slabs blown through pillars, Rayleigh-Taylor and heavy gas pours), simulated at 128³ with the real solver, ten frames each from the later part of each run, 5.2 GB in all. Every scene whose seed ended in 4 or 9 was held out, whole. The coarse input for training was the box filter of the fine field down to 64³ or 32³. The loss was the mean absolute difference (L1) from the fine field, plus half the L1 of its finite-difference gradient so that edges count.

On held-out scenes the results looked very good. The 2x network with 16-channel hidden layers cut L1 against cubic-plus-conservation by 49 percent pooled, 15 percent excluding the pillar scenes, and about 21 percent on each of smoke, hot plumes, vortex rings and pours. In the power spectrum, the energy in the top band (wavenumbers 33 to 64, above the coarse grid's Nyquist limit of 32) went from 0.40 of the truth for cubic to 0.75 for the network, without overshooting any band by more than a few percent. The detail it added pointed the same way as the true missing detail (cosine 0.70) and removed about half of the squared detail error.

Then we did the test the notes call "the honest limit". Take a held-out smoke plume, run it on a real 64³ grid with the same emitters and the same metres, upscale that, and compare it with the 128³ run.

![The same smoke plume over its 10 stored frames, t = 1.96 s to 5.2 s, 0.36 s apart: the 128 cubed run, its box filter to 64 cubed, and a real 64 cubed run that leans differently and has different curls](./assets/shift-smoke.gif)

On the box filter of the 128³ run, the network is 19 percent better than cubic at the last frame. On the real coarse run of the same scene, it is 0.4 percent worse. Every one of the ten frames goes the same way: 19 to 26 percent better on the box filter, 0.4 to 2 percent worse on the real run. We re-ran that comparison from the stored data for this post and got the same numbers as the night's notes for this scene, to the third digit. Over five smoke and three hot-plume scenes the network was 0.5 percent worse than cubic on average at 2x, and 1 to 4 percent worse at 4x on the smoke plumes.

:::compare
![Box filter of the 128 cubed run: what round 1 trained on](./assets/shift-boxed.png)
![A real 64 cubed simulation of the same scene: what it is given in use](./assets/shift-real.png)
:::

Drag the slider across that pair. A real coarse simulation is a different flow from the box filter of a fine one. The plume leans another way, its curls are in other places, and the smoke near the emitter is distributed differently. The error between the real coarse run and the fine run is three to five times the error any interpolation of the box filter leaves. A network trained to sharpen box filters learned something true about box filters and nothing about coarse simulations, and in use it never sees a box filter.

This is distribution shift in its plainest form, and it is the same lesson as the pressure network's synthetic training set. The test set came from the same process as the training set, so it could only ever measure how well the network learned that process.

## The upscaler, round 2: train on pairs that agree

Training on (real coarse run, real fine run) pairs does not work directly either: the two runs are chaotic and drift apart, so the fine target contains curls that have nothing to do with the coarse input, and a regression network learns to blur toward their average.

Round 2 ran both simulations side by side and, after every step, relaxed the fine one toward the coarse one on the GPU: the fine density and every face velocity get half of the difference between the coarse field and the fine field's own box filter, interpolated back up. The next projection removes whatever divergence that adds. The fine run then keeps the coarse run's large-scale motion and is free to develop its own small-scale detail. This is nudging, an old idea from data assimilation in weather models, and we used one strength (0.5 per step) without a sweep. For Rayleigh-Taylor it did not hold the mixing layer together; those pairs are the least consistent.

Same network shape, now with the coarse velocity as three extra input channels, trained on real coarse frames against nudged fine frames.

![Upscaler validation loss relative to cubic over training: round 1 ends at about 0.65 of cubic on its box-filtered crops, round 2 at about 0.76 on its nudged pairs](./assets/train-upres.svg)

On held-out nudged pairs, the round-2 2x network cut L1 against cubic by 12.5 percent pooled. Almost all of that is one family.

![Per-family L1 change against cubic: round 1 on box-filtered input shows about minus 21 percent everywhere and minus 87 percent on wind pillars; round 1 on a real coarse run is slightly worse than cubic; round 2 on nudged pairs is minus 69 percent on wind pillars, between minus 15 and minus 1 percent on the others, and plus 1.9 percent on Rayleigh-Taylor](./assets/upres-families.svg)

The wind-pillar scenes have smoke released as slabs 1.5 to 4 cells thick, and the network learned that profile: a box. On those, error drops by 69 percent and the edges come out crisp. The round-1 network, which never saw velocity or a nudged frame, gets the same 69 percent, so what it learned is the shape of this one family's smoke. On smoke plumes the gain is 5.5 percent, on gas pours 14.7, on hot plumes and vortex rings 1 to 2, and on Rayleigh-Taylor the network is 1.9 percent worse than cubic.

![Wind through pillars, 2x, over the pair's 10 stored frames: the real 64 cubed run, cubic, the network and the nudged 128 cubed run, with error maps for cubic and the network](./assets/upres-wind.gif)

:::compare
![Wind pillars, cubic + conservation, last stored frame](./assets/upres-wind-cubic.png)
![Wind pillars, round-2 network, last stored frame](./assets/upres-wind-net.png)
:::

![Smoke plume, 2x, over the pair's 10 stored frames: the network sharpens the plume's edge slightly; the error maps differ mostly along the stem](./assets/upres-smoke.gif)

![Rayleigh-Taylor, 2x, over the pair's 10 stored frames: cubic and the network are nearly identical, and both miss the fine filaments of the 128 cubed run](./assets/upres-rt.gif)

These come from our CPU tool: one held-out pair per family, the slice through the middle, and all ten stored frames of the pair (0.065 s apart for Rayleigh-Taylor, 0.26 s for the wind, 0.36 s for the smoke plume). Their percentages differ from the family averages: the smoke frames are 10 to 12 percent better than cubic, the wind frames 64 to 73 percent better, and the Rayleigh-Taylor frames 1.5 to 3.4 percent worse. Look at the right-hand column of the Rayleigh-Taylor panel. The 128³ run has filaments and curls that are in neither the coarse run nor any upscale of it. No upscaler can bring back something the coarse simulation never computed.

Against an independent fine run (no nudging), the round-2 network moves the energy above the coarse Nyquist limit from 0.64 of the true amount (cubic) to 0.75, and the slope of the spectrum from -2.74 to -2.63, where the true slope is -1.90. It adds about 4 percent to the frame-to-frame change of the field, which is a small shimmer on top of the coarse motion. Nobody has judged that shimmer in a video yet.

It costs, on the GPU, 2.02 ms for 64³ to 128³ with the round-2 2x network and 0.89 ms for 32³ to 128³ with the round-2 4x network. The first draft of this post quoted the round-1 timings here (1.56 to 1.72 ms and 0.74 to 0.78 ms) and said round 2 had not been timed. It has now, in three interleaved rounds with the round-1 networks beside it, which took 1.85 and 0.91 ms in the same rounds: the three velocity channels add about 9 percent at 2x and nothing we could measure at 4x, and the afternoon's desktop load put everything a little higher than the morning's numbers. These are wall-clock times over 40 back-to-back submits. A cheaper 4x network costs 0.46 ms and is worse than cubic on vortex rings and Rayleigh-Taylor. The convolutions run at 2.4 to 3.8 TFLOP/s effective in plain WGSL, far below what the card can do, so there is room. But the shape of the answer would not change: the upscaler is a small opt-in quality bonus for some kinds of smoke, and it will not buy a higher frame rate. It is meant to plug into the solver's `ScaledFluid` wrapper through an `Upsampler` hook, whose default is trilinear, and today nothing puts a network there: no learned type implements the hook yet, and the engine builds neither. The `up2x.nfw` file beside the weights is a byte-for-byte copy of the round-1 network. The 12.5 percent above belongs to the round-2 network, `p2_h16x2_m0.nfw`; the round-1 network gets 11.4 percent on the same pairs.

## The network that stayed on

The third network was there before any of this. The plugin that the solver now feeds had landed at 00:21, at the start of the night, with a volume march whose multiple scattering comes from a 12-16-16-2 network: 514 parameters, 480 multiply-adds per evaluation.

Single scattering is cheap to march: at each step along the camera ray, take the light that reaches that point from the sun, attenuated by the density between, scatter a fraction of it toward the camera with a phase function (Henyey-Greenstein here), and attenuate the result by the density between that point and the eye. Multiple scattering, light that bounced inside the medium more than once, is what makes a cloud or thick smoke look soft and bright on the shadowed side, and computing it properly means a path tracer. Kallweit, Müller, McWilliams, Gross and Novák showed in *Deep Scattering* (SIGGRAPH Asia 2017) that a network fed a description of the density around a point can predict it well for clouds. Ours follows that line on a far smaller budget.

What it reads, per evaluation, are twelve numbers that the march computes anyway or nearly anyway: the transmittance toward the sun over four distances (0.05, 0.2, 0.8 and 2.4 of the box's largest side, read from successively coarser levels of a mip pyramid of the density), two ambient-occlusion shells around the point, the local density, the albedo's luminance, the peak extinction, the phase function's anisotropy, the cosine between the sun and the view, and the optical depth of one march step. Its two outputs are combined outside the network:

```wgsl
let w = mlp_eval(features);                       // softplus outputs, clamped to [0, 64]
let multiple = (albedo * w.x + albedo * albedo * w.y) * sun_radiance;
```

Light that bounced $n$ times scales roughly with the albedo to the $n$-th power, so the network predicts the weights of the first two terms of that series and the colour stays outside it. One network covers white smoke and dark smoke.

A network this small works here for reasons that are worth spelling out, because they are the opposite of the pressure solve. The features do most of the work: transmittance probes at four distances are a compressed description of the neighbourhood that a human chose because it is what multiple scattering depends on. The function from those twelve numbers to two weights is smooth. An error in it costs some brightness in some pixels, averages out over the steps of a ray, and breaks no constraint that the next stage depends on, where a 10 percent error in pressure leaves divergence that compresses the smoke on every later step. And there is no cheap classical method sitting next to it that does the same job better for the same cost. The usual real-time alternatives are a tuned constant or an extra light bounce, which is not the same job.

It is evaluated every second march step by default, or every fourth to save time, and reused in between. The WGSL is a verbatim copy of the plugin's shader, and a test runs 4,096 random feature vectors through both the GPU and the CPU evaluation; the largest difference is 2.1e-7. Switched off, a dense lit plume gets 390 units of light where it gets 854 with it on, and no pixel is ever darker with it on. Turning it off saves 15 to 35 percent of the volume render's time.

![Smoke plume debug view: the lit volume with the network on, and slices of density, speed, vorticity, pressure and divergence](./assets/plume_sphere_debug.gif)

What we have not done is compare it with a path tracer inside this plugin. It was trained in a separate repository of ours, and there, against a 256-path Monte Carlo reference on two volumes, the mean multiple-scattering value was 0.00182 for the network and 0.00209 for the reference, a mean relative error of 0.088. That used that repository's marcher and lighting. The network was also trained on a cube lit by one distant light, so strongly non-cubic boxes, per-cell colour and lamps are outside what it has seen, and lamps get single scattering only. It is in the same family as the small networks Müller, Rousselle, Novák and Keller run per pixel in *Real-time Neural Radiance Caching for Path Tracing* (2021): small enough to evaluate inline, applied to a quantity that is smooth in well-chosen inputs.

:::gallery
![Heavy gas pouring down a flight of steps and through pillars](./assets/gas_pour.gif)
![Wind through a grid of pillars carrying seven smoke curtains](./assets/pillar_wind.gif)
![A hot buoyant plume rolling up beside a box](./assets/hot_plume_box.gif)
![Two vortex rings colliding head on](./assets/vortex_rings.gif)
![A sphere dragged through a layer of smoke and back](./assets/sphere_wake.gif)
:::

## Speed

Everything in this section is the RTX 4090 in the machine we build on, release builds, no window and no present, so it is the engine-side cost only. Step times come from GPU timestamps and frame rates from pipelined submits. The desktop kept the GPU at 25 to 50 percent from other processes during the last run (probably an `ollama` we had forgotten about), which makes the absolute numbers a little slow above 96 cubed. Where it matters, the comparison below is an interleaved A/B of two builds under the same conditions.

The simulation step alone at 128 cubed with the default solve, two multigrid V-cycles, is 2.5 ms in the table run, 386 steps a second. The interleaved A/B put the same step at 1.91 ms on the current build. At 64 cubed it is about 0.5 ms. Of the 128 cubed step, the pressure solve is about 1 ms; velocity advection takes 0.21, species advection 0.23, vorticity confinement 0.17, rebuilding cells and faces 0.31, the gradient with the maximum-velocity reduction 0.12, and the divergence 0.03.

![Simulation step rate against grid size, one line per pressure solver](./assets/step_fps_vs_grid.png)

![Where a step's time goes at 128 cubed](./assets/stage_breakdown.png)

The number we cared about was whole frames a second, because that is what a game spends its budget in. The loop renders at 960 by 540 every frame and steps the simulation at 30, 60 or 120 Hz, blending the density between the last two states. At 128 cubed with everything physically faithful that is 326, 248 and 184 frames a second. A thousand is not there. It takes the Fastest preset and half the render resolution (1,108, 1,119 and 964), or a 64 cubed grid with the render at half resolution (1,407, 1,285 and 1,203). 64 cubed at full render resolution and faithful settings is 790, 679 and 619.

![Whole-loop frame rate at 30, 60 and 120 Hz simulation](./assets/frame_rate_model.png)

We got the reason wrong for most of a day. Adding up the GPU milliseconds of a step and a render predicts a frame rate three to ten times higher than the loop reaches, and our explanation was that a step is a hundred small dispatches and the CPU could not record, bind and submit them fast enough. It sounded right. We then counted. Recording a step costs 17 to 110 microseconds on the CPU, depending on the solver and the grid, and the solver's own share of that is 6 to 25. The expensive part is wgpu's `finish`, 0.1 to 0.6 ms. In the loop the CPU is busy 0.3 to 1.0 ms a frame and spends the rest waiting for the GPU, and the simulation alone runs within 10 to 30 percent of its GPU time.

The gap was in our benchmark. The frame model timed the render on a density field whose blend had never run, so it was marching an empty volume: 0.30 ms instead of the 1.4 to 3.6 ms the real plume costs at 128 cubed. Once the benchmark filled the field first, the prediction and the measurement came within about a factor of two, and we have not explained that last factor. At 128 cubed the loop is limited by the volume render of the simulated field, and then by the step.

![The frame loop: the CPU records a step and the render in well under a millisecond and submits; the GPU is the one running behind](./assets/dispatch.svg)

Rendering a procedural plume at 128 cubed is 0.65 ms with the network on and the dense smoke ball 1.48 ms. The simulated plume costs more, 3.2 to 3.6 ms, because the march does more work in a real plume's density. Turning the scattering network off saves 15 to 35 percent. The liquid's classic look costs 2.2 to 2.7 ms at 0.5 to 2.7 million particles. The hero look in the liquid GIFs, with the foam and the caustic approximation and 96 shadow samples, costs 19 ms at 0.46 million particles and 77 ms at 2.7 million. It is for pictures and cinematics. It is not a 60 fps budget.

![Volume render cost by volume and grid](./assets/render_cost.png)

We fused dispatches anyway, since we had already planned to. Four changes kept every result bit for bit across thirteen fingerprinted cases: the maximum-velocity reduction moved into the gradient kernel, the cell-centre velocity folded into the vorticity kernel (that deleted a 16 byte per cell buffer), one coarsening dispatch per pair of levels, and a coarse solve that reads each thread's stencil once instead of on all of its 64 half sweeps. The gas step at 128 cubed went from 2.38 to 1.91 ms and the 64 cubed one from 0.58 to 0.48. The liquid barely moved, 2.47 to 2.36 ms at 64 cubed and 14.8 to 14.4 ms at 128 cubed with 4.5 million particles, because particle-to-grid (about 4 ms at 3.8 million) and grid-to-particle (2.5) are most of its step and we could not find their bottleneck without a GPU profiler. In the whole loop the changes show up as 168 to 174 frames a second at 128 cubed. That is a few percent, and honest.

Four things we built, measured and removed because they were slower or no better. Solving the bottom two multigrid levels inside one workgroup saved twenty dispatches and cost 0.16 ms at 64 cubed, since one streaming multiprocessor doing a serial solve is latency bound. Doing a red-black sweep pair in one dispatch was 1.8 times slower at 128 cubed, because the 72 MB L2 already holds those levels and the extra synchronisation costs more than the traffic it saves. One dispatch for all three velocity components was bit-identical and made advection slower, 0.42 to 0.49 ms, in three rounds out of three. Binning particles in shared memory before the particle-to-grid, and spreading one cell's particles over several lanes, both landed within noise at 4.4 to 4.8 ms for 4.5 million particles.

The opt-in speed settings did less than their names promise on these scenes. We measured them again after the fusions (three runs of three interleaved rounds each, medians, plume at 128 cubed), and the picture held with small changes. Culling tiles the solver thinks are empty was 1.14 times slower with the defaults; we first wrote 1.09. With its speed test off and a coarser threshold it was 17 percent faster. f16 reads gave no speedup: 0 to 4 percent slower for one field, 13 percent slower for both. Lagging the projection saved about 2 percent, where we first wrote 1, and nothing at 64 cubed. The presets are not even monotone: Fast (1.56 ms) and Balanced (1.78 ms) came out cheaper than Fastest (1.87 ms). The one thing that bought speed reliably was the cycle count. One V-cycle is 0.47 ms of a 2.0 ms step at 128 cubed, about 23 percent, and it is paid for in divergence left in the field. Those settings stay in the plugin, all off by default, because a different GPU or a mostly empty box may change the answer, and we would rather the user could check than that we guessed. The 3060 we also care about has not seen any of this.

The learned upscaler's cost fits the same picture. A 2x upscale of a 64 cubed field costs 2.02 ms with the round-2 network and a 4x of a 32 cubed one 0.89 ms. Simulating at 128 cubed with the fusions costs 1.91. So the 2x upscale alone costs more than the whole fine step it would replace. The 4x one plus a 32 cubed step (about 0.5 ms in the first run's table) comes to about 1.4 ms, and helps only in the family of scenes where it helps at all.

## If you want to put a network in your own simulation

This is what we would tell ourselves at the start of the night. First, the whole night on one page:

![Five places a network can go in a fluid pipeline: replace the solver (not built), replace the projection (loses to one V-cycle), correct the projection (one V-cycle's accuracy at twice its time), upscale for display (helps one family of scenes), shade (on by default)](./assets/where-nets.svg)

Learn the parts that have no cheap exact method. Multiple scattering in a real-time march has none, so a 514-parameter network that is roughly right is a clear win over nothing. The pressure solve has multigrid, which converges to whatever accuracy you pay for and is already close to the cost of reading the grid a few times. A network replacing it has to beat a strong, well-understood algorithm at its own job, on its own hardware. Tompson et al. reported real speed-ups; their baselines and budgets are not ours, and the only way we found to know which applies to you is to measure.

Make the network learn a correction to something cheap and good. Both our better networks predict a difference: from the warm start for pressure, from cubic interpolation for the upscaler. With the last layer initialised to zero, the untrained network is exactly the baseline, and training can only improve on it as measured by the loss. It also makes the failures milder, because a network that learned nothing returns the baseline.

Keep hard constraints out of the network. The upscaler's conservation is exact because a few lines of arithmetic after the network enforce it, and the pressure network's output is masked to fluid cells and followed by sweeps that are exact in their own right. Do not ask a network to learn something you can write down.

Normalise the inputs to order one and say what the scale is. Our pressure inputs are divided by the largest divergence and the largest coefficient; round 2 divides by the largest residual instead, because a nearly solved state should not look like a large problem. The log-scaled loss is the same idea applied to the error.

Generate the training data from the thing that will produce the inputs in use. Both of our big disappointments came from the same mistake: training on data from a different process (a synthetic generator, a box filter) than the one that feeds the network in the engine (the solver's own warm-started states, a real coarse simulation). Um, Brand, Fei, Holl and Thuerey's *Solver-in-the-Loop* (NeurIPS 2020) is the careful treatment of this for learned corrections to solvers, training through the solver's own steps so the network sees its own outputs. We did the cheap version: dump real states and train on them.

Hold out whole scenes instead of random frames. Neighbouring frames of one run are nearly the same frame. If they end up on both sides of the split, the held-out score measures memory.

Compare at equal cost against the strongest classical method you have, on held-out real states, with the clock around the whole stage and not just the network. Count sweeps and you will compare a network with Gauss-Seidel and win; count milliseconds and compare with multigrid, and you will find out. Report medians and a high percentile, because means over warm-started problems are dominated by a few bad cases. And write down that one training seed per configuration means differences of a few percent between your variants are noise, because they are.

Then ship it as a setting, with the classical path as the default, and put the measured cost and error next to the switch.

## What is not done

- The learned projection inside the V-cycle (as a smoother, or a coarse-grid correction) instead of in front of it. That is where we would look for a network that helps.
- f16 inference and tensor-core convolutions, for both networks. Neither was tried.
- The learned projection in the engine build; it needs the trainer crate, which the engine leaves out.
- The scattering network against a path tracer inside this plugin.
- The upscaler's temporal shimmer judged by eye in a video; it is only measured.
- More than one training seed per configuration, and a sweep of the nudging strength.
- The cause of the over-correcting V-cycle near obstacles that damping hides, and of the comb pattern on shallow liquid films.

The solver and the night's notes are in the neural fluids plugin's `sim/` folder in Pulsar. Its README has the same verdicts at the top.
