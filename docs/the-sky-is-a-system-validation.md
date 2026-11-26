# Validation notes: The Sky Is a System

Every file below was opened with an image viewer (the Read tool) after capture. Engine frames are 2560 x 1440 PNGs from the editor's High res screenshot tool (scene time frozen), converted to JPEG q86 for the post. Build: the pre-merge editor install at D:\tb_voxel, on a private copy of the voxel reference project's Ocean.level (the sky object, its sun and moon lights and a water volume; props, spot lights and splines hidden, post exposure compensation +1, vignette and grain off).

| File | Note |
|---|---|
| hero-golden-sea.jpg | Crop (2090 x 730) of a 2560 x 1440 capture, sun pitch -14, colour 1, 0.62, 0.32. Warm cloud deck, sea carries the clouds. A faint editor grid line remains in the lower right corner; the green axis line was cropped out. |
| tod-noon.jpg | Sun pitch -65, white. Blue sky, grey-lit clouds, exposure fine, no UI, horizon just below frame. |
| tod-golden.jpg | Sun pitch -14, orange. Warm clouds, teal sky, same camera as noon. |
| tod-dusk.jpg | Sun pitch -2, intensity 1.2, deep orange. Dark violet sky, orange clouds. Same camera. |
| tod-night.jpg | Sun intensity 0, clouds OFF, galaxy+nebula panorama (intensity 10) plus stars. Same camera. Same file as night-galaxy-nebula.jpg. |
| up-noon-clouds.jpg | Looking nearly straight up at noon, clouds on, 2560 x 1440. Clean, no UI. Cloud edges soft (half-resolution march). |
| up-noon-no-clouds.jpg | Same camera and light, clouds off. Clean gradient sky. |
| night-stars-only.jpg | Panorama off, shooting stars off, 18000 procedural stars, clouds off. Stars visible, not black. |
| night-stars-meteor.jpg | Panorama off, shooting stars on at 1000 a minute, one streak visible top left. |
| night-galaxy.jpg | Galaxy layer only (deep_space_galaxy_4k.hdr), intensity 10, opacity 1. |
| night-nebula.jpg | Nebula layer only; mostly empty at this camera, a blue patch at the left edge. Opened at contact-sheet size only. |
| night-galaxy-nebula.jpg | Combined file, stars on top. |
| ui-sky-air-clouds.png | Properties panel crop (410 x 840), Atmosphere, Planet, Scattering, Clouds fields. |
| ui-sky-night-texture.png | Properties panel crop, Night Sky, Sky Texture (file deep_space_galaxy_nebula_4k.hdr), Shooting Stars. The Sky Texture toggle reads off because the water frame was taken just before. |
| diagram-luts.png | Diagram (rendered from SVG source to PNG) drawn from constants (texture sizes in clouds.rs, atmosphere.rs, helio-frame-api lighting.rs). Opened as a rasterised PNG. Labelled as a diagram. |
| diagram-perf.png | Diagram (rendered from SVG source to PNG) drawn from the round 4 numbers in .agents/GAMEPLAY.md. Opened as a rasterised PNG. Labelled as a diagram. |
| thumb.png | 1280 x 720 downscale of the golden-hour frame. |

Rejected and not used: night frames with clouds on (clouds read as black silhouettes at night, an engine issue), a night frame over water (black water, editor grid), frames from a first editor session where the editor grid covered the sea, and a frame with the panorama and 3000 meteors a minute where no meteor landed.
