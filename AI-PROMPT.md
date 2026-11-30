# Create your own Off-Axis scene with AI

Copy the prompt below into your preferred coding AI. Replace the bracketed design brief with your own idea. Attach a reference image if you have one, and provide the [technical guide](TECHNIQUES.md) and any relevant demo source from this repository.

## Reusable prompt

```text
Create a self-contained, genuinely three-dimensional animated scene using
HTML, JavaScript, WebGL 2 and GLSL. My design idea is:

[Describe the object, style, materials, colors, motion, intended use and
reference image. For example: a floating mechanical flower with polished
chrome petals and a luminous glass core.]

Use Off-Axis Studio as a reference for automated perspective and procedural
geometry:
https://github.com/mtsk-studio/off-axis-studio

Study the original Off-Axis Projection Demo by MindDock to understand the
camera/frustum technique and the virtual window effect:
https://github.com/MindDock/off-axis-demo

Use original geometry and materials. Respect upstream licenses and give
clear attribution. Do not copy third-party models or textures without
permission.

Requirements:
- Build actual 3D meshes, not a flat image or a simulated 2D cutout.
- Keep the screen aperture fixed. Animate an asymmetric camera frustum
  using a smoothly moving virtual eye, without webcam or mouse input.
- Create a deep chamber with distance-fading grids and a black background,
  or adapt the chamber to my design brief.
- Use depth testing, appropriate normals, reflective materials, lighting
  and shadows. Use optional glow or glass effects only where useful.
- Keep the entire object inside the aperture during every rotation phase,
  with clearance from all walls. Verify bounds throughout the loop.
- Use a seamless, deterministic animation loop, preferably 16 seconds,
  with a renderAt(seconds) function for reproducible frames.
- Default to a 1440 x 370 composition for a wide portfolio card; adapt
  aspect ratio and resolution for my actual website layout.
- Reuse buffers, avoid expensive per-frame allocations and unnecessary
  rendering passes, and pause when the scene is hidden. Profile the
  result on desktop and mobile; prioritize stable motion and visual quality.
- Deliver working source files, test them in a real browser and provide
  actual rendered previews. Report limitations rather than claiming
  exact visual similarity without evidence.

If this is for a GitHub README, export the animation as a compatible
image sequence (animated AVIF or WebP), with a suitable fallback. Do not
expect GitHub to execute custom JavaScript or WebGL in a README.
```

## How to use it

1. Copy the prompt and describe your own scene in the design brief.
2. Give your AI this repository, the technical guide, the original MindDock repository and any visual references.
3. Ask for a working standalone prototype. Inspect real rendered frames, then iterate on the model, materials and motion.
4. Test performance and clearance before embedding it in a website. For a README, render an optimized animated image instead of embedding live WebGL.

> [!NOTE]
> You can also simply give your AI both repository links and your idea, and ask it to analyze the implementations and build a similar scene; that approach may work even better than using the prompt alone.
