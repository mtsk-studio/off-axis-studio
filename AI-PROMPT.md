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
- Build and upload geometry once; reuse GPU buffers, textures, framebuffers
  and typed arrays. Avoid high subdivisions on tiny parts and avoid
  synchronous readback during normal playback.
- Target stable 30 FPS (33.3 ms per frame) for animated cards; use elapsed
  time for motion. Pause on hidden tabs and off-screen canvases with
  visibilitychange and IntersectionObserver; resume safely on visibility.
- Cap the live drawing buffer to the displayed size and a sensible DPR
  and pixel budget. Use sustained frame-pressure measurements and
  hysteresis to adjust internal resolution rather than resizing every
  frame. Keep a separate deterministic full-quality export path.
- Render reflections and soft bloom at appropriate lower resolutions.
  Use separable horizontal/vertical blur instead of expensive 2D kernels;
  avoid shadow passes for decorative emissive geometry that does not
  materially affect shadows. Preserve glass, lighting and model detail.
- Profile actual desktop and mobile playback, CPU/GPU frame times and
  render-target memory. Test loop boundaries, context restoration,
  visibility handling, and compare rendered frames against the reference.
  Report quality/performance trade-offs and do not promise universal FPS.
- Deliver working source files, test them in a real browser and provide
  actual rendered previews. Report limitations rather than claiming
  exact visual similarity without evidence.

If this is for a GitHub README, export the animation as a compatible
image sequence (responsive animated AVIF with WebP fallback). Preserve
transparent rounded corners in every encoded frame; verify alpha, duration
and animation in a real browser. Do not
expect GitHub to execute custom JavaScript or WebGL in a README.
```

## How to use it

1. Copy the prompt and describe your own scene in the design brief.
2. Give your AI this repository, the technical guide, the original MindDock repository and any visual references.
3. Ask for a working standalone prototype. Inspect real rendered frames, then iterate on the model, materials and motion.
4. Test performance and clearance before embedding it in a website. For a README, render an optimized animated image instead of embedding live WebGL.

> [!NOTE]
> You can also simply give your AI both repository links and your idea, and ask it to analyze the implementations and build a similar scene; that approach may work even better than using the prompt alone.
