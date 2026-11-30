<p align="center">
<a href="README.md"><img src="docs/readme/language-en-active.svg" alt="English — current language" height="28" /></a>
<a href="README.zh-CN.md"><img src="docs/readme/language-zh.svg" alt="Read in Simplified Chinese" height="28" /></a>
</p>

<h1 align="center">AFTERHOURS</h1>

<p align="center"><strong>Ideas take shape after dark.</strong><br />A spatial portfolio and a workshop for real-time graphics.</p>

<p align="center"><a href="https://playertc5418-art.github.io/afterhours/"><strong>Enter the workshop ↗</strong></a> · <a href="docs/TECHNIQUES.md">Technique index</a> · <a href="docs/ENGINEERING.md">Engineering notes</a> · <a href="docs/CREDITS.md">Credits</a></p>

<p align="center"><a href="https://playertc5418-art.github.io/afterhours/"><img src="docs/readme/cover-v2-motion.webp" alt="Enter AFTERHOURS: a nighttime building becomes a portfolio" /></a></p>

A building is the menu. Step into a room, choose an object, and follow it into a project story. Elsewhere in the workshop, type bends under the pointer, particles change shape, and small worlds have their own weather and sound.

**[Explore the site ↗](https://playertc5418-art.github.io/afterhours/) · [Watch the cover recording](docs/readme/cover-v2.gif)**

## Inside the workshop

[![Six views from AFTERHOURS: architecture, flow fields, GPU morphing, Singularity, Gravity Off, and Xiaojian](docs/readme/overview-v4.webp)](docs/TECHNIQUES.md)

[Spatial navigation](#spatial-navigation) · [Flow fields](#fluid-typography) · [GPU morphing](#particle-morphing) · [More experiments](#experiments) · [Behind the scenes](#engineering)

## Three things to look closer at

<a id="spatial-navigation"></a>

### Rooms become navigation

[![Architecture as navigation: entering, inspecting, and returning](docs/readme/navigation-v2-preview.webp)](docs/readme/navigation-v2.gif)

Click a room to inspect it, then choose an object to open its chapter. Return to the building without losing the spatial context.

Raycast proxies keep hit regions in the scene's perspective. Separate `overview → entering → inspecting → handoff` states coordinate the camera, scroll, and DOM focus. A drag threshold distinguishes looking around from selecting; the back control and Escape provide a way out.

[▶ Watch the journey](docs/readme/navigation-v2.gif) · [Try it ↗](https://playertc5418-art.github.io/afterhours/) · [Read the implementation](docs/ENGINEERING.md#spatial-navigation)

<a id="fluid-typography"></a>

### Type you can stir

<p align="center"><a href="docs/readme/fluid-v2.gif"><img src="docs/readme/fluid-v2-motion.webp" alt="Conceptual flow field beside recorded fluid typography" /></a></p>

Move across the letters to bend the image and pull its color channels apart. Release the pointer and the disturbance settles.

Two half-float render targets alternate read and write roles. Each update advects the previous velocity field and adds a local pointer force; the display shader uses that field to displace UVs. The desktop field is `256 × 144`, separate from display resolution. This is a simplified flow field; unsupported float targets fall back to an analytical ripple.

[▶ Watch the effect](docs/readme/fluid-v2.gif) · [Try it ↗](https://playertc5418-art.github.io/afterhours/#lab) · [Read the implementation](docs/ENGINEERING.md#fluid-typography)

<a id="particle-morphing"></a>

### One point cloud, several forms

<p align="center"><a href="docs/readme/particles-v2.gif"><img src="docs/readme/particles-v2-motion.webp" alt="Recorded GPU particle morphing with target and impulse explanations" /></a></p>

Change `CODE` into `FORM`, then into a sculpture. Push the particles aside or send an impulse through the cloud.

Target positions and seeds live in buffer attributes. The vertex shader calculates staggered interpolation, pointer repulsion, and shockwaves while the CPU updates uniforms. Positions are not rebuilt and uploaded every frame. Preparation still handles sampling and buffer creation; the configured counts are `10,000` particles on desktop and `4,200` on the mobile branch.

[▶ Watch the transformation](docs/readme/particles-v2.gif) · [Try it ↗](https://playertc5418-art.github.io/afterhours/#lab) · [Read the implementation](docs/ENGINEERING.md#gpu-particle-morphing)

<a id="experiments"></a>

## More experiments, different rules

<table>
<tr>
<td width="50%" valign="top">
<a id="singularity"></a>
<a href="https://playertc5418-art.github.io/afterhours/sites/blackhole/"><img src="docs/readme/singularity-gallery-v4.webp" alt="Singularity: a glowing accretion disk" width="100%" /></a>
<h3>SINGULARITY</h3>
<p>Curved light and distance-responsive sound. Native WebGL, custom GLSL, and Web Audio; an artistic approximation of a black hole.</p>
<p><a href="docs/readme/singularity-v2.gif">▶ Animation</a> · <a href="https://playertc5418-art.github.io/afterhours/sites/blackhole/">Explore ↗</a></p>
</td>
<td width="50%" valign="top">
<a id="gravity-off"></a>
<a href="https://playertc5418-art.github.io/afterhours/sites/gravity-off/"><img src="docs/readme/gravity-gallery-v4.webp" alt="Gravity Off: letters released into a physics scene" width="100%" /></a>
<h3>GRAVITY OFF</h3>
<p>Release letters, drag them, then rebuild the layout. Three.js glyphs meet Rapier rigid bodies on a fixed physics step.</p>
<p><a href="docs/readme/gravity-v2.gif">▶ Animation</a> · <a href="https://playertc5418-art.github.io/afterhours/sites/gravity-off/">Explore ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a id="xiaojian"></a>
<a href="https://playertc5418-art.github.io/afterhours/sites/xiaojian/"><img src="docs/readme/xiaojian-gallery-v4.webp" alt="Xiaojian: a miniature spring scene" width="100%" /></a>
<h3>XIAOJIAN</h3>
<p>Small worlds of weather, light, and sound. A React shell coordinates isolated scene frames, bounded caching, pause, and disposal.</p>
<p><a href="docs/readme/xiaojian-v2.gif">▶ Animation</a> · <a href="https://playertc5418-art.github.io/afterhours/sites/xiaojian/">Explore ↗</a></p>
</td>
<td width="50%" valign="top">
<a id="image-reveal"></a>
<a href="https://playertc5418-art.github.io/afterhours/#lab"><img src="docs/readme/reveal-gallery-v4.webp" alt="Image reveal through noise and halftone" width="100%" /></a>
<h3>SIGNAL → IMAGE</h3>
<p>Noise becomes a halftone image. Luminance controls dots; a moving scan front and pointer lens reveal the source photograph.</p>
<p><a href="docs/readme/reveal-v2.gif">▶ Animation</a> · <a href="https://playertc5418-art.github.io/afterhours/#lab">Explore ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a id="material-study"></a>
<a href="https://playertc5418-art.github.io/afterhours/#lab"><img src="docs/readme/materials-gallery-v4.webp" alt="A form viewed through its material and structural layers" width="100%" /></a>
<h3>ONE FORM / FIVE STATES</h3>
<p>Solid, wire, sliced, point, and X-ray views. Derived representations follow shared deformation and clipping inputs.</p>
<p><a href="docs/readme/materials-v2.gif">▶ Animation</a> · <a href="https://playertc5418-art.github.io/afterhours/#lab">Explore ↗</a></p>
</td>
<td width="50%" valign="top">
<h3>Follow the method</h3>
<p>Each experiment has a longer explanation, a recording, and implementation boundaries.</p>
<p><a href="docs/TECHNIQUES.md">Browse all nine techniques →</a></p>
<p><a href="docs/ENGINEERING.md">Read the engineering notes →</a></p>
<p><a href="docs/CREDITS.md">Meet the upstream work →</a></p>
</td>
</tr>
</table>

<a id="engineering"></a>

## Behind the first frame

<a id="shared-renderer"></a>

### The opening and home share a renderer

<p align="center"><a href="docs/readme/handoff-v3-en.svg"><img src="docs/readme/handoff-v3-en.webp" alt="Two scenes share one renderer and canvas; a three-stage handoff" width="620" /></a></p>

`RenderHost` creates one renderer and canvas for the opening and host site. Home warm draws run before the road redraws, so the browser still presents the road. Entry moves that canvas into the home container and restores the home render profile. Standalone pieces keep their own runtimes.

Preparation also splits environment fetching and decompression into a Worker, batches shader compilation and small-viewport draw priming, and gates entry on real task progress. GPU uploads stay on the main thread; requests have cancellation and fallback paths.

[▶ Handoff animation](docs/readme/handoff-v3-en.gif) · [Static diagram](docs/readme/handoff-v3-en.svg) · [Preparation map](docs/readme/preparation-v2.svg) · [Engineering walkthroughs and reduced code](docs/ENGINEERING.md)

## Run, learn, contribute

This repository contains the **static distribution and documentation**. To serve the published site locally:

```sh
git clone https://github.com/playertc5418-art/afterhours.git
cd afterhours
python -m http.server 8000
```

Open `http://localhost:8000/` in a WebGL-capable browser; your system may use `python3` or `py`. This serves the build and does not rebuild the full TypeScript development project.

Device reports, reproducible bugs, documentation fixes, and experiment ideas are welcome. [Contribute](CONTRIBUTING.md) or [open an issue](https://github.com/playertc5418-art/afterhours/issues). Engineering notes include reduced examples and trade-offs; the technique index keeps the complete visual explanations.

## Built with, and built on

| Area | Tools |
| --- | --- |
| Page and spatial interface | React · TypeScript · Vite · Three.js · GSAP · Lenis |
| Graphics and preparation | GLSL · WebGL · Worker · transferable ArrayBuffer |
| Standalone worlds | Native WebGL in Singularity · Rapier in Gravity Off · Web Audio |

The opening road and light trails are adapted from **David Haz / React Bits [Hyperspeed](https://github.com/DavidHDev/react-bits/blob/e12c22192ac7b4b452c5e2feb9b586d74765d696/src/content/Backgrounds/Hyperspeed/Hyperspeed.jsx)**, under the pinned MIT + Commons Clause terms. Libraries, materials, fonts, and recordings have their own authors and licenses. See [Credits](docs/CREDITS.md) for sources, local changes, and notices, including Scott Buckley's *Meanwhile* and NASA/Chandra sonification.

The full development source is not included, and no single license covers the entire site. Please check the relevant terms before reuse.

<details>
<summary>Preview and compatibility notes</summary>

The cover, flow field, particles, and renderer handoff use compact animated WebP. Gallery images link to live demos and have separate GIF links. Recordings are mixed with explanatory diagrams; diagrams are schematic, and sampled animations are not frame-rate benchmarks.

Touch layouts, reduced motion, and WebGL fallbacks are implemented. Recorded checks cover Windows Chromium and mobile-size emulation, not every physical device or Safari version. Project stories such as 智盾 SOC, HEMW, and CodeEdu–Trace do not run their backends or models inside GitHub Pages.

</details>
