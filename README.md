# Off-Axis Studio

<a href="https://github.com/mtsk-studio">
<picture>
  <source media="(max-width: 767px)" type="image/avif" srcset="https://raw.githubusercontent.com/mtsk-studio/mtsk-studio/main/assets/off-axis-studio-mobile.avif">
  <source type="image/avif" srcset="https://raw.githubusercontent.com/mtsk-studio/mtsk-studio/main/assets/off-axis-studio-standard.avif">
  <img src="https://raw.githubusercontent.com/mtsk-studio/mtsk-studio/main/assets/off-axis-studio-standard.webp" width="100%" alt="Off-Axis Studio - animated Gyro Bloom project preview">
</picture>
</a>

An open-source collection of self-contained WebGL studies that create the illusion of a window into three-dimensional space. Every scene is a standalone HTML file with its own geometry, lighting, shaders and automatic off-axis perspective motion. No webcam or external 3D engine is required.

## Demos

Download any HTML file and open it in a modern WebGL-capable browser. GitHub's file viewer shows source rather than executing it. Each demo runs independently.

| Scene | Description |
| --- | --- |
| [Monolith Relay](demos/monolith-relay.html) | Monochrome chrome mechanism with luminous glass crystal. |
| [Gyro Bloom](demos/gyro-bloom.html) | Articulated metallic lotus, sapphire crystal and colored reflections. |
| [Astra Axis](demos/astra-axis.html) | Mechanical gyroscope, original Astra axis study. |
| [Tesseract Forge - Blue Grid](demos/tesseract-forge-blue.html) | Nested machined cube frames and a faceted core. |
| [Tesseract Forge - White Grid](demos/tesseract-forge-white.html) | Same sculpture in a monochrome grid. |
| [Helix Drive](demos/helix-drive.html) | Twin helical blades inside a mechanical engine. |
| [Meridian Drift](demos/meridian-drift.html) | Earlier retrofuturist airship experiment. |
| [Gyro Bloom - Original Astra](demos/gyro-bloom-astra-original.html) | Original implementation before later material refinements. |
| [Portal Core](demos/portal-core.html) | Early mechanical gimbal study. |
| [Neon Canyon](demos/neon-canyon.html) | Early twin-rotor study. |
| [Data Cathedral](demos/data-cathedral.html) | Early geometric crystal study. |
| [Prism Vault](demos/prism-vault.html) | Early interlocked frame study. |

## How it works

A fixed screen aperture and asymmetric perspective frustum let a moving virtual eye change the view while the screen boundary stays stationary. Procedural meshes, depth testing, lighting, shadow maps, materials and distance-fading grids create the depth illusion. Advanced scenes implement reflections, glass-like refraction and glow. GitHub cards use pre-rendered animations because READMEs cannot execute WebGL. The profile and repository preview use responsive 30 FPS AVIF sequences, with WebP fallback for older browsers, to reduce transfer and decoding overhead.

Customize a demo's geometry, materials, camera path, grid or lighting to create your own card. Most advanced examples expose the window.renderAt(seconds) function for deterministic frame export. Earlier studies are retained as experiments.

## Credits and attribution

**Full credit for the original Off-Axis Projection Demo and the inspiration behind this collection goes to [MindDock](https://github.com/MindDock).**

Original project: **[MindDock / off-axis-demo](https://github.com/MindDock/off-axis-demo)**, a real-time webcam-based head-tracking window effect built with Three.js and MediaPipe FaceMesh. Its asymmetric camera frustum, virtual chamber and depth-perception approach inspired these studies. Off-Axis Studio is an independent web implementation for automatic animation and customizable portfolio cards, not an official MindDock project, fork, or replacement for the original.

The standalone scenes were developed for MTSK Studio with OpenAI ChatGPT, including Astra through Codex CLI. Astra Axis, Meridian Drift and the initial Gyro Bloom were generated with Astra; Gyro Bloom was subsequently refined. The new procedural meshes and rendering code independently implement the underlying techniques. No upstream horse model, textures, source files or third-party assets are included.

## License

The new code in this repository is released under the [MIT License](LICENSE). This does not relicense MindDock's work or third-party assets. The upstream README describes its project as MIT, but its linked license.txt specifically documents the Bronze Horse model by Moshe Caine under CC BY 4.0. That model is not included here. Consult the upstream repository and its author before reusing upstream source or assets directly.
