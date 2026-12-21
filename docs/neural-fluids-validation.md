# Validation: We tried neural networks in three places in a fluid solver

Post: `public/posts/2026-12-21-neural-fluids/index.md`, written 21 Dec. Sources read in Pulsar-Native
`plugins/vendor/neural_fluids` (working tree of 21 Dec, after `8ee3f10`; `sim/README.md` and several charts
were modified and uncommitted at the time, by the performance pass): `sim/README.md`, `sim/DESIGN.md`,
`sim/nf_neural/RESULTS.md`, `sim/nf_solver/{NOTES,NEURAL_RESULTS,SETTINGS}.md`, `sim/nf_liquid/NOTES.md`,
`sim/nf_upres/RESULTS.md`, `sim/nf_render/NOTES.md`, `sim/nf_showcase/NOTES.md`, `sim/nf_final/NOTES.md` (head),
the plugin `README.md`. Code read: `nf_neural/src/net.rs` (architecture, normalisation, features, Adam),
`nf_neural/src/eval.rs`, `nf_neural/src/operator.rs` (CPU V-cycle), `nf_upres/src/model.rs`,
`nf_solver/shaders/coarsen.wgsl` (label rule), `feature/shaders/neural_fluids_mlp.wgsl` (identical to
`sim/nf_render/shaders/mlp.wgsl`, checked with `diff`).

Nothing was run on the GPU for this post (another agent was benchmarking). Everything new was CPU only.

## Open before publishing

- **Speed section** is a placeholder (`<!-- PERF ... -->` with structure notes inside the comment). Fill it after
  the performance pass. The dispatch diagram under it has no numbers.
- **Projection timings outside the Speed section.** Resolved: re-measured, see "GPU re-measurement" at the end. The equal-time comparison (section "On the GPU, and the
  comparison that mattered") quotes projection-stage GPU times from `nf_solver/NEURAL_RESULTS.md` (MG 1xV(2,2)
  0.94 ms, 2xV(1,1) 0.91 ms, 3xV(2,2) 1.66 ms, Neural+8 1.53 ms, Neural+1xV 1.77 ms at 128³; 64³ 0.3 ms rows;
  1000:1 rows at 0.29/0.42 ms). They are part of the network-versus-multigrid comparison, so they were kept; the
  dispatch fusions of 21 Dec (coarse_solve 1.16 -> 1.09 ms at 128³) may have moved them. Re-check after the perf pass.
  The chart `proj-pareto.svg` is drawn from `out/bench_final/projection_pareto.csv` (06:14 on 21 Dec), a later run
  than NEURAL_RESULTS, so its points differ slightly from the text (e.g. MG 1xV(2,2) at about 0.83 ms on the chart,
  0.94 ms in the text). Decide which run the post quotes, or redraw after the perf pass.
- **Which upscaler is "shipped".** Resolved: none is loaded by default, see "GPU re-measurement" at the end. `weights/up2x.nfw` is byte-identical in size to the round-1 `r2_h16x2`; the sim
  README says "the shipped 2x net is about 12 percent below cubic on held-out nudged pairs", which is the round-2
  `p2_h16x2_m0` figure (-12.5 %; the round-1 net gets -11.4 % on the same pairs). The post names nets by round and
  avoids the word "shipped". Confirm which file the `Upsampler` hook loads.
- **Images with a timing printed in them**: `hero_waterfall_rocks_debug_070.png` has "sim 20.0 ms/step" in its
  stats strip; `plume_sphere_debug_0099.png` and `rayleigh_taylor_debug.gif` print step/render ms in their footer.
  These are the README's own debug stills; leave or re-render after the perf pass.
- The post says the training "night" ran 20-21 Dec with times taken from file timestamps (01:29 `run1.log`,
  04:19 `out/bench/closed_loop.csv`, plugin commit `f7a2b7f` at 00:21). "About three hours later" is 01:29 -> 04:19.

## What needs a GPU run afterwards

1. Speed section numbers (step by grid and projection, stage breakdown, whole-loop fps, presets) from the final
   benchmark after the performance pass.
2. (Done 12:15, see the end.) Equal-time projection comparison re-run (`nf_solver` examples `neural_equal_time`, or `nf_final projection_pareto`)
   if the perf pass changed multigrid kernels; then regenerate `proj-pareto.svg` (`node docs/series-assets/draw-neural-fluids.js`).
3. (Done.) GPU timing of the round-2 upscaler nets (`p2_h16x2_m0`, `p4_h16x2_m0`); the post says they were not re-timed and
   quotes round-1 timings (1.56-1.72 ms 2x, 0.74-0.78 ms 4x, 0.42-0.48 ms cheap 4x).
4. (Done, as a shape proxy.) GPU timing of the round-2 3,588-MAC correction net (never measured; the post says "the 3,480 net measured 0.99 ms").
5. Optional: a higher-resolution thumbnail. `thumb.jpg` is frame 60 of `hero_waterfall_rocks.gif` (480x270) upscaled
   to 1200x630, so it is soft.

## Images

Script: `node docs/series-assets/draw-neural-fluids.js` (docs/series-assets is gitignored, like the other draw
scripts). It draws every SVG, composes the CPU panels, copies the GIFs and stills from
`Pulsar-Native/plugins/vendor/neural_fluids/sim/docs/images/`, and writes `thumb.jpg`. `PREVIEW=<dir>` also writes
PNG previews of the SVGs; every one was opened and checked for overlaps.

### Copied from `sim/docs/images` (made by the solver's own renderer on the 4090, 21 Dec; captions from `MANIFEST.md`)

| asset | caption source |
|---|---|
| plume_sphere.gif, hero_waterfall_rocks.gif, hero_ball_splash.gif, hero_dam_pillars_ramp.gif, hero_layers.gif, rayleigh_taylor.gif, gas_pour.gif, pillar_wind.gif, hot_plume_box.gif, vortex_rings.gif, sphere_wake.gif | MANIFEST.md (grid, particle counts) |
| rayleigh_taylor_debug.gif (5.5 MB, the largest asset) | MANIFEST.md |
| plume_sphere_debug_0099.png | MANIFEST.md; looked at. Not animated: only this one still exists, and a sequence would need the GPU renderer |
| hero_waterfall_rocks_debug.gif (2.7 MB, 50 frames, 800x450; replaces the still hero_waterfall_rocks_debug_070.png) | `anim/hero_waterfall_rocks_debug.gif` (100 frames at 50 ms, 5.8 MB) re-encoded on the CPU by the script: every second frame at 100 ms, so the pace is the recording's; 256 colours, no dither; 1.6 s hold on the last frame. Frames 0, 70 decoded and looked at; the stats strip in each frame carries the sim time |
| thumb.jpg | frame 60 of hero_waterfall_rocks.gif, sharp resize; looked at |

Total assets folder: 33.1 MB (33,057,687 bytes; was 24.8 MB with the PNG stills). 19 GIFs are 32.2 MB of it; every
file in the folder is referenced by the post. The largest is still rayleigh_taylor_debug.gif (5.5 MB, copied as is).

### Drawn from measured data (CSV/log in `sim/out`, copied numbers, not re-run)

| asset | data |
|---|---|
| proj-pareto.svg | `out/bench_final/projection_pareto.csv`, rows `bench = projection_pareto_128`, `ms_median` vs `div_rel` |
| train-proj.svg | `out/run1.log`, `EVAL step N` lines (median net / net+2 / rbgs16) |
| train-upres.svg | `out/nf_upres/curve_r2_h16x2.csv`, `curve_p2_h16x2_m0.csv`, val_loss / baseline_val_loss |
| upres-families.svg | `nf_upres/RESULTS.md`: round-1 per-family table (2x), round-2 section A table (p2_h16x2_m0); round-1 on real coarse sim computed for the post from the "honest limit" table: smoke mean of 5 seeds +0.73 %, hot mean of 3 seeds +0.09 % (RESULTS states +0.5 % average over all 8) |
| mg-convergence.svg | `out/bench_final/mg_convergence.csv` (residual_rel per cycle). Note: the checkerboard V-cycle in this CSV stalls near 2e-2, while the README factor 0.685 comes from the solver tests; both shown |
| dambreak.svg | `out/bench_final/dambreak.csv` (front positions; fits 0.8222 at 2.5 cm, 0.8286 at 1.25 cm) |
| coarse-label.svg | residual sequences from `nf_liquid/NOTES.md` ("Bugs found in nf_solver") |

### Diagrams (hand-made, numbers from the docs/code)

mac-grid.svg, step.svg, vcycle.svg (factors from README/SETTINGS), unet.svg (layer list and MACs recomputed from
`net.rs` `build`: 1084+872+3472+10392+17296+5192+1300+5 = 39,613 params; 2380+756+324+20.25 = 3,480 MAC/cell),
upscaler.svg (from `model.rs` `combine`/`upscale` and `resample::conserve`; the 1D bar values are illustrative,
not data), where-nets.svg, equal-cost.svg (schematic, no data), flip.svg (from `nf_liquid/NOTES.md`), dispatch.svg
(schematic, no numbers).

### CPU panels, animated (re-run for the post, 21 Dec)

Scratch crate `D:/cargo-target/nf-blog-panels` (outside the repo; built with `CARGO_TARGET_DIR=D:/cargo-target/nf-sim`,
`-j 2`, run with `RAYON_NUM_THREADS=4`). It depends on `nf_neural` and includes `nf_upres/src/{resample,model,data}.rs`
by `#[path]`, so no wgpu is built and nothing touches the GPU. The binary was not changed for the animations: it was
run once per stored state or frame. Raw slices go to `<scratchpad>/panels/seq/<panel>/<sNNN | fN>/` (`PANELS` in the
script); the script composes one frame per folder and joins them with sharp (`join: { animated: true }`, GIF, 256
colours, no dither, `interFrameMaxError: 4`, loop forever, 1.6 s hold on the last frame). If the scratchpad is gone,
the GIFs in `assets/` are the only copies (the script then skips the panels). The old single-state PNG panels were
moved out of `assets/` to `<scratchpad>/old-stills/`.

```
B=D:/cargo-target/nf-sim/release/nf_blog_panels.exe; P=<scratchpad>/panels/seq   # from sim/
for f in out/dumps/gas_vortex_ring_64x64x64_s*.nfpc;        do $B proj $f nf_neural/weights/pressure.nfw nf_neural/weights/pressure_real_3588.nfw $P/proj_vortex/s<step, 3 digits>; done
for f in out/dumps/liq_water_honey_pour_80x56x40_s*.nfpc;   do $B proj $f (same weights) $P/proj_honey/s<step, 3 digits>; done
for sc in wind_pillars smoke_plume rayleigh_taylor gas_pour; do for i in 0..9; do $B up out/upres_pairs/${sc}_04_r2_m0.nfp nf_upres/weights/p2_h16x2_m0.nfw $i $P/up_$sc/f$i; done; done
for i in 0..9; do $B shift out/upres_data/smoke_plume_04.nfd out/upres_pairs/smoke_plume_04_r2_m0.nfp nf_upres/weights/r2_h16x2.nfw $i $P/shift/f$i; done
node docs/series-assets/draw-neural-fluids.js
```

Every frame is one stored state (or one stored frame of a pair), never interpolated, sorted by step. Each projection
state carries its own warm start (`q_prev` in the dump, the solver's previous-step q), and every method starts from it,
as in the still. Re-running s55 gave a `summary.json` identical to the old still's. Colour scales are fixed over the
whole sequence (computed over every frame first); the per-column numbers are per frame.

| asset | frames, timing | fixed scales | size |
|---|---|---|---|
| proj-vortex.gif (1612x936) | all 14 stored 64³ vortex-ring states, s3 to s139, every 10 or 11 steps; 300 ms per frame | q: signed log over 3 decades below the run's max \|q_exact\| = 0.54 (s3; s139 is 0.011, the ring decays ~50x); residual / run's max \|D\| (9.4e-2, s3) and \|q - q_exact\| / run's max \|q\|, both log over 5 decades | 2.83 MB |
| proj-honey.gif (1388x696) | all 30 stored water-and-honey states, s4 to s580, every 19 or 20 steps; 170 ms per frame | q linear, run's max \|q_exact\| = 3.0; residual / run's max \|D\| (4.7), error / 3.0, log over 4 decades | 1.24 MB |
| upres-wind.gif (1132x716) | all 10 frames of wind_pillars_04_r2_m0, t = 1.66 to 4.00 s, 0.26 s apart; 450 ms per frame | density sqrt to the largest per-frame 99.7th percentile of truth; error to the largest per-frame 99.7th percentile of \|cubic - truth\| (0.176) | 0.24 MB |
| upres-smoke.gif | smoke_plume_04, t = 1.96 to 5.20 s, 0.36 s apart | same rule | 0.77 MB |
| upres-rt.gif | rayleigh_taylor_04, t = 0.71 to 1.30 s, 0.065 s apart | same rule (error max 0.983) | 1.37 MB |
| shift-smoke.gif (860x500) | smoke_plume_04 fine run and pair, all 10 frames, t = 1.96 to 5.20 s, 0.36 s apart | density as above, over the 10 truth frames | 0.32 MB |
| upres-wind-{cubic,net}.png, shift-{boxed,real}.png | compare-slider stills, last frame (f9), each with its own scale as before; byte sizes unchanged | | |

Numbers per frame, as quoted in the post (whole-domain or whole-volume metrics):

| panel | per-frame range |
|---|---|
| proj-vortex | s55 as before: residual 1.4e-1 warm, 2.3e-1 10-ch+2, 6.2e-2 corr net, 5.8e-2 corr+2, 7.8e-2 RBGS16, 4.3e-2 MG-PCG2; q error 2.6e-2 corr net, 6.1e-3 MG-PCG2. 10-ch+2 worse than the warm start on 12 of 14 (all but s3 and s13); 10-ch+2 q error 0.22 to 0.47 |
| proj-honey | s262 as before: residual 1.3 warm, 7.5e-1 10-ch+2, 3.4e-1 corr, 4.5e-2 corr+2, 1.2e-2 RBGS16, 2.9e-2 MG-PCG2; q error 1.1 for 10-ch+2. 10-ch+2 q error 0.71 to 1.98 on every state from s43 on (28 states; 0.15 at s4, 0.55 at s23) |
| upres-wind | L1 change against cubic -64.5 % to -72.6 % (last frame -69.5 %, cubic 1.25e-2, net 3.80e-3) |
| upres-smoke | -10.4 % to -12.3 % (last -10.9 %) |
| upres-rt | +1.5 % to +3.4 % (last +1.5 %) |
| shift-smoke | boxed -19.3 % to -26.2 %, real +0.4 % to +2.0 %; last frame (t = 5.20 s) boxed cubic 2.23e-3 net 1.80e-3, real cubic 9.68e-3 net 9.72e-3, matching `nf_upres/RESULTS.md` smoke seed 4 to three digits |

Checked by decoding frames with sharp and looking at them: proj-vortex 0, 5, 9, 13; proj-honey 0, 3, 13, 29; upres-rt
0, 9; upres-wind 9; shift-smoke 2, 9; upres-smoke 0, 9. Frame counts and delays read back from the GIF metadata.

Not animated: proj-pareto, train-*, upres-families, mg-convergence, dambreak, coarse-label and the diagrams (no time
axis); plume_sphere_debug_0099.png (one still, GPU needed for more). `up_gas_pour` was run for all 10 frames
(-11.1 % at the last) but the post has no gas-pour upscaler panel, so no GIF was added for it.

Caveat stated in the post: the CPU multigrid in `nf_neural::operator` uses piecewise-constant prolongation and is
weaker than the solver's GPU multigrid; the panels use MG-PCG x2 as the stand-in. One scene per panel over its stored states, not medians.

## Numbers in the text

| claim | source | status |
|---|---|---|
| 01:29 finish, 830 s, 39,613 params, 160 held-out, net+2 0.189 vs RBGS16 0.366, 80 % wins | nf_neural/RESULTS.md; run1.log timestamp | copied |
| "about three hours later ... lost at every budget" | NEURAL_RESULTS ("on every real solver state we measured"); closed_loop.csv 04:19 | copied |
| eighteen networks, one killed | weight files: nf_neural 5 + out/nf_neural run3_killed (5-level, killed at 4750) + run4_5lvl_res; nf_upres 11 distinct (up2x/up4x are copies) | counted for the post |
| RTX 4090, 9950X3D, wgpu 30 Vulkan, shared GPU | sim/README, NOTES | copied |
| design budget 4 ms / 1 ms at 128³ | DESIGN.md (a goal) | copied |
| sign error, both crates found it, test asserts ~1e-6 and >= 0.5x | nf_neural RESULTS "Contract notes" 1, nf_solver NOTES convention 1 | copied |
| MG details (2x2x2 to <= 8, beta mean, 0.5 block sum, trilinear renormalised, RBGS 2+2, coarse_solve one workgroup 32-64 sweeps, stencil-in-registers speed-up) | nf_solver/NOTES.md | copied (speed-up ms not quoted) |
| 1.9e-6 exact, 4.7e-3 4xV, 2.7e-3 Jacobi 200 | nf_solver NOTES projection tests | copied |
| factors 0.165 / 0.183 / 0.685 / W 0.262 / W2 0.150, ~15 % cost | README table, SETTINGS.md | copied |
| undamped V over-correction 4.4 -> 0.028 with 0.9 | nf_solver NOTES robustness | copied |
| two V-cycles largest single stage at 128³ | README stage breakdown (projection 1.06 of 2.22 ms) | copied, no number in post |
| Tompson et al. ICML 2017 | known paper | citation, confident |
| U-Net widths, LeakyReLU 0.01, avg pool, nearest up, zero last layer, normalisation | net.rs | read in code |
| 3,480 MAC, 2,380 at level 0, 7.3 G at 128³ | RESULTS + recomputed | verified |
| generator: 32³, ratio log-uniform 1-1000, warm start 50 % zero; CG f64 MG-preconditioned 1e-6, 9-19 its | RESULTS, DESIGN | copied |
| loss three terms, exact adjoint, gradient check median 4e-4 | RESULTS | copied |
| batch 16, Adam, lr 2e-3 -> 2e-5 cosine, 100 warm-up, clip 10, 0.13 s/step, AVX2 + rayon | RESULTS, net.rs | copied/read |
| net alone 0.40, 64³ 94 %, 1000:1 63 % | RESULTS | copied |
| MG-PCG x4 0.04 residual / 0.01 q error; net+2 q error 0.38 | RESULTS 32³ table (median) | copied |
| large net 239,185 / 16,286 / 0.12; 5th level + residual channel ~0.01 | RESULTS | copied |
| GPU net: generated WGSL, vec4 channel-last, uniforms, one pass; 0.43 -> 0.228 ms 64³; 1.4-1.6 -> 0.99 ms 128³; 2x2x1 blocking, 32 ms spill; level-0 70 %; f16 not tried; parity 7.5e-6 on 12 cases | NEURAL_RESULTS | copied (inference cost) |
| 414 dumps, 6 gas + 4 liquid scenes, 17 scene-size combos, q_ref exact | NEURAL_RESULTS "Dumps"; MANIFEST.txt; RESULTS round 2 ("17 scenes") | copied |
| closed loop 100 steps, timestamps around the whole stage | NEURAL_RESULTS method | copied |
| 128³ and 64³ equal-time values; "one to three orders of magnitude" | NEURAL_RESULTS tables and summary | copied, see "Open" |
| 1000:1: 0.19 at 0.29 ms vs 0.82; 3xV 0.42 ms; "not uniform" | NEURAL_RESULTS "Where the net is useful". The p95 sentence there ("worse for the net: 6.1 vs 14.3") reads inconsistently, so the post only says the win is not uniform | copied, softened |
| beta ratio <= 3 gas, <= 1.4 liquid | NEURAL_RESULTS Dumps | copied |
| visual: L2 0.003 vs 0.108, mass within 0.2 %, no grid noise | NEURAL_RESULTS "Visual effect" | copied |
| round 2: held-out scenes, every 10th state validation, 70 % dumps, 11 channels, delta, residual scale, log loss, 470/825/3,588, 7-14 min | RESULTS round 2 | copied |
| 470 alone 0.15 vs warm 0.095; 825 no change | RESULTS round 2 | copied |
| 3,588: 2.2e-2 alone, 1.6e-2 +2 on gas; solver 1xV(2,2) ~1.6e-2 on dumped gas; liquid 4.4e-2 vs solver 2xV 1.6e-2 | RESULTS round 2, NEURAL_RESULTS stored cases | copied |
| two more V-cycles to ~1e-3 | RESULTS round 2 reading | copied |
| ProjectionKind::Neural embedded weights, not in engine | NEURAL_RESULTS "What was built"; plugin README Future work | copied |
| still improving at 6000 steps | RESULTS round 2 | copied |
| train.exe collision; logs overwritten, run killed | nf_neural Cargo.toml comment; RESULTS round 2 | copied |
| FLIP: Brackbill & Ruppel (1986), Zhu & Bridson 2005 | known papers | citation, confident |
| fixed point 2^16, bit-identical 150-step dam, 3 extrapolation layers, FLIP 0.97, density threshold 1.0 -> 1.25 (+1.5 % volume, wall clumping) | nf_liquid NOTES | copied |
| coarse-label bug, 1e33 in 10 steps, sequences, regression test, "liquid crate will exercise it" | nf_liquid NOTES, nf_solver NOTES "Not done", coarsen.wgsl | copied/read |
| ball splash iterations, foam as snow, comb pattern unexplained | nf_liquid NOTES hero log | copied |
| hydrostatic 6.7e-8 / 2.8e-6 | nf_solver NOTES fluid tests | copied |
| mass 7e-7; +53 % / -8.8 % without fix; closed domains only | nf_solver NOTES | copied |
| RT 5.551 vs 4.461 (-19.6 %), ~-10 % at 128 (one-off), asserted 25 % | nf_solver NOTES | copied |
| dam break 0.822 / 0.829, fit 0.2-0.55 s, instantaneous 0.92 | dambreak.csv, nf_liquid NOTES (d) | copied |
| volume 0.17 %, layers 0.123/0.382 vs 0.125/0.375, honey 0.60, no particle in collider | nf_liquid NOTES / README | copied |
| dark backdrop fix, velocity MacCormack stripes, laminar needle + forcing | nf_showcase NOTES, nf_solver NOTES, SETTINGS | copied |
| debug divergence checker 1e-2..1e-1 1/s | nf_showcase NOTES | copied |
| tempoGAN (Xie, Franz, Chu, Thuerey, SIGGRAPH 2018); pixel shuffle (Shi et al., CVPR 2016) | known papers | citation, confident |
| upscaler architecture, residual over Catmull-Rom, per-parent zero mean, conserve, 1,404 MAC/fine voxel | model.rs, RESULTS | read/copied |
| 90 scenes, 6 families, 10 frames, 5.2 GB, held out seed % 5 == 4, L1 + 0.5 grad L1 | RESULTS | copied |
| round 1: -49 % pooled, -14.8 % excl wind, ~-21 % families; top band 0.396 -> 0.753; cosine 0.70; half of squared detail error | RESULTS | copied |
| honest limit: -19 % / +0.4 % on smoke seed 4; +0.5 % average 2x; +1-4 % 4x smoke; 3-5x error | RESULTS + re-run (shift panel) | re-run matches |
| nudging alpha 0.5, RT pairs least consistent | RESULTS round 2 | copied |
| round 2: -12.5 % pooled and per family; round-1 net -68.6 % on wind | RESULTS round 2 section A | copied ("the same 69 percent") |
| independent run: 0.635 -> 0.746, slope -2.74 -> -2.63 (true -1.90), flicker 1.039 | RESULTS round 2 B, C | copied |
| cost 1.56-1.72 / 0.74-0.78 / 0.42-0.48 ms, 2.4-3.8 TFLOP/s, not re-timed for round 2 | RESULTS GPU inference + round 2 "No new GPU timing" | copied (inference cost) |
| ScaledFluid / Upsampler hook, trilinear default | SETTINGS.md, README | copied |
| MLP 12-16-16-2, 514 params, 480 MAC; plugin commit 00:21 | plugin README; recomputed (208+272+34; 192+256+32); git log | verified |
| 12 inputs, mips, albedo combination, softplus clamp [0, 64] | plugin README, nf_render NOTES, neural_fluids_mlp.wgsl | read in code. The 2-line WGSL in the post is a paraphrase of the combination, not copied from the march shader |
| every 2nd step default, 4th option | plugin README settings table | copied |
| parity 2.1e-7 over 4,096 vectors; 854 vs 390; never darker | nf_render NOTES tests | copied |
| 15-35 % of render time | README | copied (network cost) |
| 256-path MC reference: 0.00182 vs 0.00209, rel. error 0.088, other repo | plugin README | copied, NOT verified here |
| Deep Scattering (Kallweit, Müller, McWilliams, Gross, Novák, SIGGRAPH Asia 2017); Real-time Neural Radiance Caching (Müller, Rousselle, Novák, Keller, 2021); Solver-in-the-Loop (Um, Brand, Fei, Holl, Thuerey, NeurIPS 2020); U-Net (Ronneberger, Fischer, Brox 2015); Adam (Kingma, Ba 2015); Harlow & Welch 1965; Ritter 1892; Bridson's book | known works | citations, confident; check author spelling before publishing |
| "the albedo series" reading of w1/w2 | my interpretation of the combination | opinion, labelled "roughly" |
| "nudging ... data assimilation in weather models" | general knowledge | not sourced in the notes |

## Voice check (docs/voice.md)

- Title: concrete, has a number, no colon. Opening: a time and a measured number, no "this post describes".
- No bold sentences, no em dashes, no numbered sections, no tables in the post. Banned words searched: none found.
- "X, not Y" reveals: searched for ", not " / "isn't" / "not a"; rewrote the four that read as reveals. A few
  plain negations remain where they state facts ("not re-timed", "was not tried").
- Headings: 13 sections plus 3 sub-headings. Fewer would be better; the candidates to merge are "What the physics
  tests say" into the liquids section, and the two upscaler rounds into one.
- Rule of three: two triads rewritten; enumerations that are data (input channels, debug panels) kept.
- Wrong turns kept: the sign error, the train.exe collision and overwritten logs, the damped V-cycle with no known
  cause, the coarse-label bug, the splash/foam iterations, both distribution-shift failures.

## Speed section (filled 2026-12-21 after the performance pass)

All numbers copied from plugins/vendor/neural_fluids/sim/README.md ("Performance", "What a step costs the CPU, and the dispatch fusions of 2026-12-21"), nf_solver/NOTES.md and SETTINGS.md; none re-run for the post. Charts step_fps_vs_grid, stage_breakdown, frame_rate_model, render_cost copied from sim/docs/images/charts (regenerated by the pass). dispatch.svg redrawn (the first version drew the old CPU-bound explanation, which the pass disproved). Run conditions: 25-50 percent background GPU load, so absolute step times are high; the 2.38 to 1.91 ms figure is the interleaved A/B. "ollama" is the performance agent's guess ("probably"). The opt-in setting results (culling 1.09x slower, f16 no gain, lagged projection about 1 percent, presets non-monotone) come from the earlier bench_settings pass and were not re-run after the fusions.
Resolved by the GPU re-measurement below: the equal-cost timings and the chart now come from the same run.

## GPU re-measurement (2026-12-21, 11:40-12:25)

Re-run on the current build of the solver (the fused one, Pulsar-Native `plugins/vendor/neural_fluids` after `4741826`), RTX 4090,
driver 617.42, release, `CARGO_TARGET_DIR=D:/cargo-target/nf-sim`. One GPU job at a time, nothing else of ours on the GPU. No editor,
no screen capture.

GPU utilisation (nvidia-smi) before the runs: 22-45 % at idle clocks (570-810 MHz, P5, 35-45 W), from the desktop; `ollama` was
running but `ollama ps` listed no loaded model, so it was not the load (the post's Speed section guessed it was; it was not, this time).
Per job: before net timing 23-41 %; before upscaler timing 27-35 %; before the closed loop 25 % (probe in the CSV), 7 % after;
before the stored-case runs 27 %; before the settings runs 2-16 % (the desktop load dropped during the afternoon), 12-45 % between.

| what | tool | rounds | result (medians) |
|---|---|---|---|
| projection kinds, closed loop, 64³ and 128³ | `nf_final pareto` (extended: 3 interleaved passes instead of 2, W(2,2) cycles, 3,588 correction-net timing proxy) | 3 passes x 60 runs, pooled median; per-pass medians in the CSV agree within 1-3 % | 128³: MG 1xV(2,2) 0.65 ms 8.5e-2; 2xV(2,2) 1.12 ms 1.5e-2; 3xV(2,2) 1.59 ms 3.5e-3; 4xV(2,2) 2.16 ms 9.8e-4; 2xV(1,1) 0.83 ms 6.9e-2; 1xW(2,2) 0.79 ms 5.7e-2; 2xW(2,2) 1.40 ms 7.7e-3; Neural+0 1.20 ms 1.05; Neural+8 1.61 ms 0.50; Neural+1xV(2,2) 1.70 ms 0.14; exact 23.7 ms. 64³: MG 1xV(2,2) 0.19 ms 4.2e-2; 2xV(1,1) 0.27 ms 3.8e-2; 1xW(2,2) 0.29 ms 3.3e-2; Neural+4 0.29 ms 0.40; Neural+8 0.32 ms 0.22 |
| net alone | `neural_bench` (extended with the 3,588 proxy) | 3 | budget 0.231 / 1.028 ms at 64³ / 128³; 3,588 shape 0.215 / 1.026 ms |
| 3,588-MAC correction net in the stage | `nf_final pareto` proxy | 3 passes | 128³: 1.18 ms (+0 sweeps), 1.28 ms (+2); 64³: 0.26 / 0.28 ms. Residual input not in the kernel, about +0.05 ms |
| stored cases incl. 1000:1 | `neural_dumps_bench` | 3 runs, median | 1000:1: Neural+1xV(2,2) 0.252 ms 0.19 (p95 6.1); MG 2xV(2,2) 0.208 ms 0.82; MG 3xV(2,2) 0.305 ms 0.19 (p95 3.2). Gas MG 1xV 0.139 ms 1.6e-2 |
| upscaler nets | `nf_upres bench_gpu`, wall clock, 9 x 40 back-to-back submits | 3, all 7 nets once per round | round-2 2x `p2_h16x2_m0` 2.02 ms; round-2 4x `p4_h16x2_m0` 0.89 ms; round-1 2x `up2x` 1.85 ms; round-1 4x `up4x` 0.91 ms; cheap 4x 0.46 ms |
| opt-in options + presets | `nf_final presets` (`bench_settings` has the presets only) | 3 runs x 3 interleaved rounds, median of the runs | 128³ plume, change in step time: culling default +14 %, culling 1e-2 speed off -17 %, f16 velocity +4 %, species +0 %, both +13 %, lag 2 -3 %, lag 2 + 2 sweeps -2 %. Presets: Fastest 1.87, Fast 1.56, Balanced 1.78, Faithful 2.09, Max 2.99 ms |
| presets (SETTINGS.md table) | `bench_settings` | 5 alternating rounds, min | plume 1.36 / 1.42 / 1.48 / 1.79 / 2.91 ms (mins; medians 1.79 / 1.46 / 1.52 / 1.83 / 2.96) |

Accuracy came out bit for bit the same as the morning's runs (the fusions are bit-exact), so only times changed.
The correction net cannot run through `GpuNet` (10 inputs, no delta output, no residual channel); the timed proxy is its layer shape
with the 11th input's weights dropped, which does the same convolution work because the kernel pads the input to 12 channels. Its
accuracy was not run on the GPU; the post uses the CPU numbers from `nf_neural/RESULTS.md`. The 470- and 825-MAC nets (1x1 and stride-2
convolutions) cannot be timed with the kernel at all.

Which upscaler is loaded: none. `ScaledFluid::new` installs `TrilinearUpsampler`; no learned type implements `Upsampler`; the engine
builds neither `ScaledFluid` nor `nf_upres`. `up2x.nfw` / `up4x.nfw` are byte-identical to the round-1 `r2_h16x2` / `r4_h16x2` (`cmp`).
The -12.5 % pooled is `p2_h16x2_m0` (round 2); the round-1 net gets -11.4 % on the same pairs. The plugin README and sim README now say so.

Charts: `proj-pareto.svg` redrawn from the new `out/bench_final/projection_pareto.csv` (now with W(2,2) and a dashed line at the
correction net's 1.28 ms; the proxy's accuracy rows were removed from the CSV, since they mean nothing), `where-nets.svg` relabelled
(1.03 ms; correction net "one V-cycle of accuracy at 2x its time"; upscaler 2.02 ms). Both previews looked at. The sim's own
`docs/images/charts/projection_pareto*.png` and `quality_*.png` were redrawn from the same CSVs (`quality_*` from the third settings run).
The morning CSVs were copied to the session scratchpad before being overwritten.

Numbers changed in the post: 0.99 -> 1.03 ms (net at 128³, kept the 0.99 history); equal-cost paragraph rewritten (0.94 -> 0.65 ms
one V-cycle; 0.91 -> 0.83 ms 2xV(1,1); 1.0-1.2 -> 1.20 ms net in stage; 1.53 -> 1.61 ms Neural+8; 1.77 -> 1.70 ms Neural+1xV; three
V-cycles at 1.59 ms; 64³ one V-cycle 0.19 ms, net+4 0.29 ms; "one to three orders of magnitude" -> "about 10 to 250"); 1000:1 paragraph
(0.29 -> 0.25 ms, 2xV at 0.21 ms, 3xV 0.42 -> 0.31 ms, p95 3.2 vs 6.1); correction net (new: 1.28 ms with two sweeps, about 1.3 ms with
the residual input, against 0.65 ms for one V-cycle: "tie at similar cost" -> "one V-cycle's accuracy at about twice its cost");
upscaler cost (round-1 1.56-1.72 / 0.74-0.78 ms -> round-2 2.02 / 0.89 ms, round-1 re-timed 1.85 / 0.91 ms; cheap 4x 0.42-0.48 -> 0.46 ms;
the 2x upscale now costs more than the 1.91 ms fine step); hook paragraph (what is loaded); Speed settings paragraph (culling 1.09x ->
1.14x slower, lag ~1 % -> ~2 %, f16 and preset order unchanged, per cycle 22-25 % -> 0.47 ms, about 23 %).

Still open: the `1.09` culling figure the post first quoted does not appear in any CSV or note we found (the morning `quality.csv` had
+14.3 %); the Speed section's "probably an `ollama`" line was not changed and is not what we saw this afternoon.
