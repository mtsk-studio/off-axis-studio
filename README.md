# Off-Axis Studio

<a href="https://github.com/mtsk-studio">
<picture>
  <source media="(max-width: 767px)" type="image/avif" srcset="https://raw.githubusercontent.com/mtsk-studio/mtsk-studio/main/assets/off-axis-studio-mobile-rounded.avif">
  <source type="image/avif" srcset="https://raw.githubusercontent.com/mtsk-studio/mtsk-studio/main/assets/off-axis-studio-standard-rounded.avif">
  <img src="https://raw.githubusercontent.com/mtsk-studio/mtsk-studio/main/assets/off-axis-studio-standard.webp" width="100%" alt="Off-Axis Studio - animated Gyro Bloom project preview">
</picture>
</a>

An open-source collection of self-contained WebGL studies that create the illusion of a window into three-dimensional space. Every scene is a standalone HTML file with its own geometry, lighting, shaders and automatic off-axis perspective motion. No webcam or external 3D engine is required.

## Want to create it yourself?

Use the [AI creation prompt](AI-PROMPT.md) and [technical techniques](TECHNIQUES.md) to build your own animated 3D scene. Copy the prompt into your preferred AI, provide the techniques and describe your idea, including the object, style, colors and animation you want. You can also attach a reference image. Ask your AI to generate the code, test it in a browser and refine the result.

> [!NOTE]
> For potentially better results, simply give your AI the links to [Off-Axis Studio](https://github.com/mtsk-studio/off-axis-studio) and [MindDock's Off-Axis Demo](https://github.com/MindDock/off-axis-demo), ask it to analyze both, and describe what you want to create.

**[View the live demo gallery](https://mtsk-studio.github.io/off-axis-studio/)** — switch between Demo 1 and Demo 2 without downloading any files.

## Demo 1 - Mechanical 3D scenes

Download any HTML file and open it in a modern WebGL-capable browser. GitHub's file viewer shows source rather than executing it. Each demo runs independently. You can use these demo assets on your own websites, customize them, or build new scenes from them under the repository license.

> [!WARNING]
> All ten demos now use visibility-aware playback and a bounded 30 FPS live rendering budget. The mechanical scenes adapt rendering resolution to sustained load; the illustrated banners retain their cached artwork. Performance still depends on the device, GPU and number of active scenes. Test before production use.

| Scene | Description |
| --- | --- |
| [Monolith Relay](demos/monolith-relay.html) | Monochrome chrome mechanism with luminous glass crystal. |
| [Gyro Bloom](demos/gyro-bloom.html) | Articulated metallic lotus, sapphire crystal and colored reflections. |
| [Astra Axis](demos/astra-axis.html) | Mechanical gyroscope, original Astra axis study. |
| [Tesseract Forge - Blue Grid](demos/tesseract-forge-blue.html) | Nested machined cube frames and a faceted core. |
| [Helix Drive](demos/helix-drive.html) | Twin helical blades inside a mechanical engine. |

## Demo 2 - Animated illustrated banners (Meridian collection)

These are fun animated retrofuturistic illustration banners with a fixed-window depth effect. Use or customize them for your website, GitHub profile or portfolio. Download and open the HTML files in a browser; for GitHub profiles, export a compatible animated image instead of embedding HTML directly.

| Banner | Description |
| --- | --- |
| [Meridian Drift](demo2/meridian-drift.html) | Original Astra airship above layered mountains. |
| [Bathyal Echo](demo2/bathyal-echo.html) | Deep-sea research submersible in a layered ocean trench. |
| [Copper Transit](demo2/copper-transit.html) | Streamlined survey locomotive crossing a canyon. |
| [Aster Archive](demo2/aster-archive.html) | Orbital observatory with a ringed planet and solar wings. |
| [Tidal Courier](demo2/tidal-courier.html) | Coastal sailing vessel with a rocky lighthouse. |

[View the comparison page source](demo2/index.html). Download the folder to preview all five together locally.

> [!NOTE]
> Give your AI a banner screenshot or one of the standalone HTML files above as a reference and ask it to create a new banner tailored to your requirements.

### Copyable prompt

```text
Study the attached banner image or HTML reference from Off-Axis Studio's
Meridian collection. Create a new standalone animated banner for my
website, GitHub profile or portfolio, based on this idea: [describe your
subject, setting, colors, title and preferred motion]. Retain the artistic
quality of the reference: refined retrofuturistic low-poly illustration,
vintage editorial typography, textured paper, detailed original models,
layered atmospheric landscapes and a convincing fixed-window 3D effect.
Create a distinct composition, not a copy or a generic flat poster.
Keep important elements clear of the text and edges throughout a seamless
loop. Use efficient procedural geometry, cached static artwork and smooth
automatic motion. Test the HTML in a browser, show actual rendered frames,
and export an optimized animated image if I intend to use it on GitHub.
```

## How it works

Demo 1 contains standalone JavaScript and GLSL 3D scenes rendered through WebGL in HTML pages. Demo 2 uses a lightweight illustrated 3D rendering approach with cached artwork and layered perspective environments. They use procedural geometry, materials, lighting and animation. The automated perspective effect is inspired by MindDock's original camera-tracking implementation, linked in the credits below. For the original real-time camera and head-tracking technique, see that project.

GitHub previews are pre-rendered animated images rather than live WebGL scenes. They use responsive AVIF sequences with a WebP fallback.

## Credits and attribution

**Full credit for the original Off-Axis Projection Demo and the inspiration behind this collection goes to [MindDock](https://github.com/MindDock).**

Original project: **[MindDock / off-axis-demo](https://github.com/MindDock/off-axis-demo)**, a real-time webcam-based head-tracking window effect built with Three.js and MediaPipe FaceMesh. Its asymmetric camera frustum, virtual chamber and depth-perception approach inspired these studies. Off-Axis Studio is an independent web implementation for automatic animation and customizable portfolio cards, not an official MindDock project, fork, or replacement for the original.

The standalone scenes were developed for MTSK Studio with OpenAI ChatGPT, including Astra through Codex CLI. Astra Axis, Meridian Drift and the initial Gyro Bloom were generated with Astra; Gyro Bloom was subsequently refined. The new procedural meshes and rendering code independently implement the underlying techniques. No upstream horse model, textures, source files or third-party assets are included.

## License

The new code in this repository is released under the [MIT License](LICENSE). This does not relicense MindDock's work or third-party assets. The upstream README describes its project as MIT, but its linked license.txt specifically documents the Bronze Horse model by Moshe Caine under CC BY 4.0. That model is not included here. Consult the upstream repository and its author before reusing upstream source or assets directly.
