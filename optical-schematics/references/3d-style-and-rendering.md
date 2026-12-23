# 3D Materials, Studio Lighting, Beam Glow & Compositing

Focused on 3D scientific illustration materials, studio lighting, beam glow layers, 2D vector overlay synthesis, and reusable prompt fields. For 3D geometry, breadboard alignment, prism construction, and occlusion checks, see [optical-geometry.md](optical-geometry.md); for pure-text visual style presets, see [style-presets.md](style-presets.md).

## 1. Visual Mode Summary

Core look: unified oblique/mild-perspective camera, light-neutral or dark optical surface, silver-and-black metallic optics, transparent glass with controlled edge highlights, softly glowing colored beam paths, and external labels with thin leader lines. Hardware carries realistic volume and material cues, while light paths and component relationships remain the visual hero.

| Mode | Use Case | Reference |
| --- | --- | --- |
| Neutral tabletop setup | Multi-mount, pump, beamsplitter, and multi-detector branches | [style-presets.md](style-presets.md) Section 1 |
| Dark luminous tabletop | High-contrast tracking of a main beam or multi-color branches | [style-presets.md](style-presets.md) Sections 2–3 |
| Orthogonal light-sheet / detection | Illumination sheet, specimen, and orthogonal detection axis | [style-presets.md](style-presets.md) Section 4 |
| Vertical layered imaging | Image planes, lenses, lenslet arrays, and image sensor stack | [style-presets.md](style-presets.md) Section 5 |
| Light thin-beam multi-channel | Clean pump, monitor, dual-branch analysis, and cable separation | [light-tabletop-and-monochrome.md](light-tabletop-and-monochrome.md) Section A |
| Cool-gray monochrome simplified | Minimal hardware detail emphasizing folds, branches, and roles | [light-tabletop-and-monochrome.md](light-tabletop-and-monochrome.md) Section B |
| Component asset catalog | Standalone components, transparent assets, unified part grids | [optical-component-dictionary.md](optical-component-dictionary.md) |

**Default choice**: When the user does not specify a visual style, multi-component beam-path figures default to a **light gray-white seamless studio horizontal 3D tabletop (landscape 3/4 view, benchtop hardware grounded level with no floating vertical stacking, and no perforated breadboard)** per [light-tabletop-and-monochrome.md](light-tabletop-and-monochrome.md) Section A; do not force a dark slab onto white-background papers or reports. When only a few components illustrate one mechanism, the clean structural mode is usually better.

## 2. Component Materials & Surface Shading

| Category | Reusable Construction | Detail Retention Principle |
| --- | --- | --- |
| Optical tabletop | Thick rectangular slab with small chamfer; dark slate or light neutral matte | Keep any hole grid low-contrast so it never competes with beams; omit ruler ticks/numbers without real dimensions |
| Lenses / waveplates / filters | Thin disks aligned on the optical axis; transparent faces, legible thickness, localized speculars, optional uniform metal rim | Share one perspective across all faces; reflections follow curvature, orientation, and unified lighting |
| Mirrors | Circular/rectangular reflective face + silver-black mount; normal set by reflection path | Face orientation matches incident/outgoing rays; turning points on collimated beams never float |
| PBS / beamsplitter cube | Transparent cube, restrained edge highlights, optional internal diagonal splitting plane | Diagonal plane and branches match the real model; never add unsupported extra exit beams |
| Objectives / beam expanders | Stepped coaxial cylinders, front lens element, silver-black body with subtle gold accent ring | Keep front/rear orientation clear; retain knurling/grooves only if legible at final print size |
| SLM / DOE / array plates | Framed bezel + active plane; subtle pixel hint for SLM, fine grating lines for DOE, repeating spherical microlenses for MLA | Surface textures are visual cues only—never claim real phase maps, pitch, or element counts |
| Lasers / light sources | Brushed light silver-aluminum or cool light gray; distinguish elongated laser box vs. wide frosted white-light window | Start beams at the true emission aperture; see [optical-component-dictionary.md](optical-component-dictionary.md) for multi-instrument differentiation |
| Spectrometers / cameras / detectors | Matte charcoal or dark gunmetal; distinguish narrow vertical slit, C-mount chip window, finned power head, or slim disk | Terminate beams cleanly at the receiving surface; never reuse the same silver box as a light source—see [optical-component-dictionary.md](optical-component-dictionary.md) |
| Specimen / particles | Translucent slab/cuvette + sparse high-contrast particles | Particle size, count, and distribution are schematic only—never real measured density |

- **Metals & glass**: Render metals with medium-gray base tones, broad soft specular bands, subtle dark edges, and contact shadows. Render glass as transparent volumes with clear contours and controlled cyan-blue edge tint rather than opaque blue blocks; never make every component self-luminous. If transparent optics read too faint, slightly widen tonal contrast across adjacent faces and brighten selective outer edges, keeping internal coated planes subtly tinted and dimmer than the laser beams.
- **Specular consistency**: Place glass highlights according to the scene's light position, size, and intensity. On low-light circular optics, convey curvature through soft localized reflections and transmission, showing bright speculars only where the light source reflects; verify neighboring glass, metal, and tabletop surfaces respond to the same light, and avoid an evenly bright white halo around the entire disk rim.
- **Unified framing & same-type consistency**: Apply one consistent rule for optional rims/mounts across the figure (uniformly mounted or uniformly bare per density, with matching rim thickness and material when mounted). **Same-type optical elements within the same apparatus (e.g., QWP 1 and QWP 2 in dual arms) must share consistent geometry and mount language**—avoid rendering one as a wide gantry frame and the other as a bare vertical plate. Preserve structures with explicit physical roles (detector housings, pinhole plates, sample stages).
- **Rendering methods**: Achieve the above via metalness, roughness, transmission, and ambient occlusion in 3D rendering, or via gradients, clipped transparent planes, and localized speculars in 2D compositing—check geometric consistency under both.

## 3. Beam Glow Layers & Color Starting Points

Approximate luminous beams with three layers ("narrow bright core + colored body + wide soft halo"; on dark backgrounds the core shifts slightly toward white while outer layers keep channel hue). Starting proportions for 2D compositing (not measured intensity or physical beam width):

| Layer | Relative Width | Opacity Starting Point |
| --- | --- | --- |
| Core | 0.2–0.4 × main beam width | 80%–100% |
| Colored body | 1 × main beam width | 45%–75% |
| Outer soft glow | 2–4 × main beam width, feathered edge | 8%–20% |

- Render wide conical or sheet beams primarily as translucent envelopes rather than filling the entire volume with a white core. In 3D/AI renders treat these ratios as visual targets rather than literal exposure or transmittance. Keep glow restrained enough to separate neighboring beams cleanly without neon bloom swallowing optical faces.
- **Tabletop reflection & grounding**: For dark tabletops, use a satin dark-slate surface (`satin dark slate`) that catches only a dim, soft, diffuse colored glow band 1–2× beam width directly beneath each beam—no crisp mirror reflection and never a bright duplicate "second beam." For light studio tabletops, anchor hardware primarily through soft ambient-occlusion (AO) contact shadows so components never appear to float. Light must never pass unconditionally through metal housings; occlusions and exit faces must read cleanly.
- **Color starting points**: Dark background `#081522` / `#101D2C`, silver-gray `#AEB9C4`, dark metal `#343E49`; primary channels in cyan `#18D9FF`, blue `#2386FF`, green `#48F34B`, red `#FF355A`, or amber-gold `#FFC53D` (adaptable to the task). Typically highlight 1–3 functional channels; color coding and false-color disclaimers follow the physical checklist in `SKILL.md`.

## 4. Studio Lighting, Backgrounds & 2D Vector Typography

- **Unified studio lighting**: Use one consistent key-light direction with soft ambient fill so silver bevels and lens rims read cleanly and contact shadows anchor hardware to the surface—avoid contradictory cast shadows. Dark backgrounds may use subtle center lift / edge vignette while preserving text contrast; light backgrounds reduce beam glow without altering topology.
- **Blender studio aesthetic**: Simplify mechanical geometry modestly while keeping machined chamfers, matte dark housings, and glass curvature or plate thickness. Use a large soft key light to pull metallic specular bands, supported by ambient fill, subtle rim light, and soft contact shadows; show glass thickness via transmission and edge reflections and beam paths via crisp core + envelope.
- **Light studio switch vs. lifting dark exposure**: When feedback asks to "make the whole figure brighter / less dark," switch to a bright seamless light gray-white studio tabletop (`#E8EBF0`–`#F3F5F8`) with soft natural overhead light, AO contact shadows, pale blue-violet glass edge refraction, saturated yet restrained beam glow, and dark charcoal typography (`#17191C`)—do not merely boost exposure on a dark blue-black background.
- **2D vector label layout** (default label language per `SKILL.md`): Use one uniform font family, size hierarchy, weight, and color for all component names, indices, and callouts within a figure (either sans-serif or serif consistently). Wrap long names onto two lines; use thin leader lines ending in small dots pointing to the physical component or active face rather than adjacent beam glow. Place labels and formulas (e.g., beat-frequency expressions) in outer whitespace—never overlapping optical axes, mount rims, or cube edges. Where a light-background label must sit near busy hardware or background elements, add a very subtle semi-transparent light-gray rounded pill backing to preserve readability.
- **Direction arrows & callout insets**: Place small arrows on key beam segments; never assume un-arrowed thin beams are bidirectional. Assign unique component indices and expand abbreviations at first mention in the caption/legend. Frame callout insets with thin dashed or solid borders linked to the true magnified region without covering hardware; include scale bars, resolution, or FOV values only when backed by an actual measurement or simulation.

## 5. Recommended Production Sequence, Text-Free Synthesis & Prompt Fields

### Production Order
1. Draft an unshaded structural diagram of components and paths from the user's mechanism to lock branches, crossings, directions, axes, and endpoints.
2. Confirm visual mode, orientation (default horizontal tabletop / vertical only when specified), aspect ratio (default landscape), camera angle, and shared horizontal ground plane, arranging key optics and label whitespace under one unified projection.
3. Build the tabletop and components first, then add glass, metal shading, speculars, and contact shadows.
4. Add collimated, conical, or sheet beams along the locked paths, followed by restrained glow and tabletop bounce.
5. Overlay text labels, leader lines, legends, coordinate axes, and verified insets on the 2D vector layer last.
6. Inspect at final display or print size; remove decorative clutter and redundant callouts rather than shrinking font sizes, and check canvas margins and alpha transparency for standalone images.

### Hybrid Rendering Synthesis & Localized Repair
- When generating rendered imagery, always separate the current apparatus's text-free structural reference from the visual style description, verifying every turning point segment-by-segment against the output render. For complex occlusions, inspect a same-scene temporary top-down view from the coordinate script first before picking the final delivery camera angle.
- **Text-free base render + 2× 2D vector overlay & localized repair**: Generate a completely clean base image with zero text, zero arrows, and zero dashed boxes. Zoom in to inspect and fix localized physical/visual defects via localized editing/hard mask (e.g., mirror turn overshoot, unintended beam divergence across flat mirrors, sharp fiber kinks, or local material drift—never redraw from scratch). Then composite a 2× 2D vector layer (long edge 2400–3200 px) with uniform typography, italic subscript focal labels (e.g., `f₁`/`f₂`), motion arrows parallel to projected optical axes, and pale rounded dashed grouping boxes avoiding all components and text (only measurement beams may cross box borders).
- **Minimum practical conventions for hybrid rendering**:
  - *Text-free structural reference*: Export from the 3D coordinate script on a clean solid background with axes, ticks, gridlines, and all text turned off, keeping only high-contrast optic outlines, active-face orientations, and center axes/beam envelopes (recommended long edge 1600–2048 px) so axis frames never bleed into the AI render.
  - *2× 2D vector overlay alignment*: Read the rendered base image's exact pixel width and height first, then embed the base image in SVG (or an equivalent high-resolution vector canvas) and place leader endpoints and text anchors directly in the base image's coordinate frame so leader dots land accurately on components and typography stays razor-sharp.
- State editability boundaries honestly: hybrid rendering produces a high-resolution text-free raster base plus an independent editable 2D vector annotation layer. When delivering raster-only output, state so plainly—"editable labels" does not mean "all 3D components are editable."

### Reusable Task Description Fields

```text
Mode: Neutral tabletop / Dark tabletop / Light multi-channel / Monochrome simplified / Orthogonal light-sheet / Layered imaging
Content Basis: [User setup, real components, and connections]
Camera: [Unified oblique or mild-perspective view, primary axes, foreground/background order]
Composition: [Key component positions, branch layout, and label whitespace]
Beam Paths: [Segment-by-segment start -> optic -> end, channel color, direction, collimated/conical/sheet]
Materials: [Silver-black metal, transparent glass with edge highlights, matte/satin tabletop]
Glow: [Crisp core, thin colored body, restrained halo, soft tabletop diffuse reflection]
Annotations: [Post-composited 2D names, abbreviations, leader lines; follow default or user language]
Insets: [Add magnified data box, scale bar, or axes only when backed by real source data]
Deliverable: [Final dimensions, transparency requirement, editable scope, and source files]
```

Leave empty or omit fields without real data—never auto-fill parameters. Match standalone aspect ratio (landscape, square, or portrait) to the subject. Use a long edge of 2400–3200 px as a general raster starting point, or calculate exact pixel size from journal column width and required ppi for print.

#### Mandatory Text-Free Base Constraint Snippet (Append to Image-Generation Prompts)

```text
Clean text-free base constraint: Strictly NO text, letters, numbers, component abbreviations, formulas, legends, watermarks, or simulated instrument display readouts anywhere in the image; strictly NO baked-in propagation arrows, leader lines, dashed grouping boxes, scale bars, or coordinate axes—all annotations and overlays will be added uniformly in a separate 2D vector layer.
```

## 6. Visual & Rendering Acceptance

- At final delivery size, metallic bevel highlights, transparent glass rims, and recessed laser-aperture occlusion remain clearly legible; note any key geometry that cannot be verified from the delivery camera angle.
- Beam cores, glass edges, channel hues, and labels stay crisp when scaled down; white text never sits over bright beam cores, glow never swallows component edges, circular optic speculars match unified studio lighting, and optional mounts stay consistent across the figure.
- Verify label font family and visual size on the final image; if AI generation produced uneven text sizes or glyphs, re-typeset uniformly on the 2D vector layer.
- Never inherit duplicate indices, typos, erroneous abbreviations, or unverified parameters from reference materials; treat example beam-spot or resolution insets as layout techniques only, never as simulated or measured data.
- Report image verification and editability status separately; updating rules or prompts alone does not constitute completed rendering verification.
