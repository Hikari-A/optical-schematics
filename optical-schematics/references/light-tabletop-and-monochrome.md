# Light Thin-Beam & Monochrome Simplified Schematics

Self-contained style specifications for light-background multi-channel and monochrome simplified optical setups that work without external reference images; all colors, proportions, and camera angles are starting recommendations.

## A. Light Thin-Beam Multi-Channel Mode

Visual look: near-white light-gray seamless studio tabletop, soft even top-side lighting, low gray bases, slim metal posts, and silver lens bezels; components anchored firmly via soft ambient-occlusion (AO) contact shadows and subtle diffuse color bounce so nothing appears to float; transparent glass with pale blue/violet edge reflections; crisp, saturated thin colored beam lines with restrained local glow only at emission ports, crystals, or detector faces; crisp dark serif or sans-serif labels giving the feel of a clean 3D experimental schematic.

### Composition Rules

1. Place the main input chain along the upper region, ordering the source, plates/lenses, beam expander, and real optics along one readable direction. Use a unified mild-perspective oblique camera so circular-lens elliptical foreshortening and base orientations remain consistent.
2. Position the central interaction optic in the middle, fanning left and right analysis branches downward where applicable. Use near-symmetry to communicate comparable arms while faithfully preserving real asymmetries—never force genuinely asymmetric systems into artificial mirror symmetry.
3. Align optics along each branch's active optical axis, placing turns strictly on mirrors or splitters. Space neighboring optics comfortably for labels and orientation clarity without distributing whitespace mechanically by part count.
4. Place detectors near branch endpoints with readout electronics below when needed. Render electrical cables as soft dark-gray/black curves linking electronic ports, strictly distinct from straight colored optical paths between optical faces.
5. Include auxiliary branches (such as power monitors) only when present in the real setup. Component order, crystal types, angles, and wavelengths from any example are never universal templates.

### Color & Beam Proportions

- Starting palette: background `#E5E5E8`, bases `#AAA5AC`, metallic edge highlights `#D9DDE4`, body text `#17191C`; primary channels in violet `#A52DF0`, deep blue `#1645D8`, and cyan `#08D8DD`.
- Using lens clear diameter `D` as a visual unit, start main beam width around `0.02–0.04D` (verify legibility at reduced size). Keep most segments nearly uniform in width rather than turning everything into thick cones.
- Pure-white cores are not required on bright backgrounds—use a saturated colored beam body plus minimal soft glow and a small localized hotspot at apertures/interaction points, avoiding neon over-styling.
- Follow the color-encoding and false-color rules in `SKILL.md`; subtle violet, blue, or gold glass reflections may aid visual separation, but coating tint does not automatically imply specific spectral filtering.

### Labels & Readout Instruments

Keep labels upright in the 2D screen plane above or outside each branch with short leader lines. Stack component names and substantiated wavelengths/settings onto two lines; include angles only when supplied or verified.

Indicate rotational adjustment degrees of freedom with short curved arcs hugging the optic rim—never connect them to beam propagation paths. Assign unique detector IDs matching readout channels; leave display screens blank, use unambiguous placeholders, or fill only verified user data—never fabricate realistic-looking digital counter readouts.

### Minimal Pure-Text Recipe

```text
Seamless light-gray studio tabletop; unified oblique top-down camera with soft top-side lighting; slim silver rims, pale transparent glass, low gray bases with soft AO contact shadows.
Lay out the input chain and central interaction optic per the user's topology, then fan out the actual analysis and detection branches.
Beams are high-contrast, nearly uniform thin colored lines with restrained local glow only at apertures and interaction points.
Dark 2D typography for labels, with real parameters supplied separately; dark-gray curved cables connect electronic ports only.
Never invent unsupported optics, digital readouts, angles, or wavelengths.
```

## B. Monochrome Semi-Realistic Teaching Mode

Visual look: cool gray-blue tabletop, simplified dark-gray source and detector housings, thin square mirrors, pale transparent lenses/PBS cubes, and uniform green beam paths with minimal screws or cabling—emphasizing spatial routing over mechanical detail.

### Composition & Geometry

- Start around a 35°–50° oblique camera with orthographic or mild perspective, chosen so folded paths, beamsplitter cubes, and detectors stay simultaneously clear (design starting point, not a rigid parameter).
- Compose beam paths from a small number of crisp straight segments turning cleanly at optics. Arrange comparable arms so both stay easy to trace without altering real optical connections for layout convenience.
- Represent mirrors as thin square plates or slim rectangular frames, waveplates/filters as thin disks, and SLMs or planar modulators as dark narrow plates. Omitting mounts is fine as long as every real optical surface stays visible.
- Keep transparent lenses subtle with thin rim highlights, legible thickness, and slight refraction; keep PBS cube contours and internal diagonal hints clear so cubes neither vanish nor turn solid green.
- Setting components directly on the surface is a teaching simplification—never claim real lab hardware lacks mounts, shares ground-level optical axes, or follows literal mounting dimensions.

### Monochrome Glow

Starting palette: background `#95A7B8`, housings `#293840`, mirror faces `#BAC9CE`, bright core `#E5FFD5`, main green `#64F36E`. Pair a thin bright core for path continuity with a low-opacity wide green soft glow. Try visual ratios of body width `1`, bright core `0.25–0.5`, and outer halo `4–8`, then verify at final display size (never interpret these ratios as physical beam width or power distribution).

When all branches share one color, distinguish them by routing, endpoints, sparse arrows, branch labels, or line styles without implying coherence, identical frequency, or equal power. Keep neighboring beam halos separated so they never merge into an unreadable wash.

### Label Variant

Keep dark typography upright on the 2D image layer by default; mild in-plane rotation on a few component names is optional, but never heavily foreshorten text onto the tabletop plane. Clearly separate curved rotation arrows from propagation arrows.

## C. Quick Mode Selector

| User Need | Recommended Choice |
| --- | --- |
| White-paper apparatus look with complete optics and multiple analysis branches | Section A: thin colored beams + silver optics + light-gray seamless base |
| Clear path routing, dual arms, or folds with minimal mechanical clutter | Section B: monochrome thin bright core + minimal parts + cool-gray base |
| Showcase visuals with stronger glow and detailed metal/glass shading | See [3d-style-and-rendering.md](3d-style-and-rendering.md) & [optical-geometry.md](optical-geometry.md) |
| Standalone optics or unified component catalogs | See [optical-component-dictionary.md](optical-component-dictionary.md) |

During verification, mentally strip away glow and labels first—the structure must still read clearly; then strip away materials—the optical path must still be physically correct. Apply this check order across rendering, compositing, and image generation, and never treat visual appearance as physical proof when optical direction is uncertain.
