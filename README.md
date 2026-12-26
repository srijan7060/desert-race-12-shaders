# Same Race, 12 Words Later

A real-time, self-contained **WebGL2 multi-pass SDF raymarching showcase** with zero external dependencies. Open `index.html` in any WebGL2-capable browser (online or offline) to experience the desert canyon hover-race built up across 12 rendering techniques:

1. **Procedural Noise** — wind-rippled desert sand dunes, wet shoreline, stratified mesas, drifting clouds
2. **Normal Mapping** — domain-warped sandstone fissures carved across boulders & cliff faces
3. **Roughness Map** — PBR roughness/metalness split between mirror chrome armor and oxidized rust
4. **Ambient Occlusion** — 4-tap SDF crevice occlusion darkening chassis seams & rock cavities
5. **Soft Directional Shadows** — solar penumbra shadows grounding the hovering cars
6. **Subsurface Scattering** — warm backlit crimson-amber glow through the waving race flag
7. **Planar Reflection** — secondary raymarched reflection mirroring sky, mesas, flag, both cars, and fire
8. **Water Caustics** — dual-layer Voronoi caustics rippling across sunken foreground rocks
9. **Fresnel Rim Light** — golden rim highlights tracing every metallic spike and blade edge
10. **Volumetric Fog** — height-exponential desert dust with forward Mie sun-scattering
11. **Emissive Bloom** — 4-level separable Gaussian HDR bloom igniting the plastic flame & sun
12. **ACES Filmic Tone Mapping** — Stephen Hill RRT+ODT curve balancing highlights, sky, and shadows

## Controls
- **`0–12` timeline / `←` `→` / `Space`** — step through the rendering pipeline
- **Replay 0→12 (`P`)** — auto-play the progression
- **Split (`C`)** — drag the vertical before/after divider (`0` vs active stack)
- **Passes drawer** — toggle individual shaders, render scale (`Fast` / `Auto` / `Sharp`), and camera presets (`Hero`, `Water`, `Spikes`, `Flag`, `Fire`, `High`)
- **Orbit / Zoom / `R` / `H`** — drag to orbit, scroll to zoom, reset camera, hide HUD
