# Visual Style Presets Quick Reference

Pure-text visual presets distilling 3D and simplified optical schematic looks for prompt assembly and final acceptance checks without requiring external reference images. Universal physical constraints (such as color ≠ wavelength and no fabricated parameters) live in `SKILL.md`; detailed 3D geometry and rendering specifications live in [optical-geometry.md](optical-geometry.md) and [3d-style-and-rendering.md](3d-style-and-rendering.md).

## 1. Neutral Optical Table Variants

Suitable for multi-mount, pump, beamsplitter, and multi-detector setups; select a sub-style by background tone and visual priority:

| Sub-Style | Visual Characteristics | Reusable Composition & Shading Cues |
| --- | --- | --- |
| Dark-gray multi-channel table | Satin dark-gray surface, silver-black mounts, magenta/amber/cyan channels, thin white labels | Unified oblique camera linking dispersed hardware via high-contrast colored beams; contact shadows and sparse flexible cables ground the hardware |
| Light-gray transparent multi-channel | Light-gray surface, transparent glass optics, cyan/blue paths, dark serif labels | Light-background 3D variant: minimal glow, crisp glass edge highlights and contours, dark typography |
| Soft conical-beam presentation | Pale gray base, larger simplified hardware, red/gold dual beams, translucent conical envelopes | Emphasize beam-width/waist evolution with finite cones while streamlining fine mechanical textures for distance legibility |
| Perforated breadboard engineering look | Perforated optical breadboard, red/amber intersecting paths, shallower oblique angle, compact indices | Use breadboard as a unified spatial grid at low contrast; label key optics with unique short IDs |
| Black-mount compact multi-branch | Black anodized mounts, clear cubes/disks, multiple branches aligned on rails or bases | Build mounts from one consistent base family, separate branches with stable functional colors, strip unrelated cables and label clutter |
| White-base long folded zones | White base, complex folded paths, thin colored beams, sparse grouping frames/axes | Group hardware into functional zones rather than scattering evenly; preserve crisp turning points and directions across long folds |

## 2. Dark Tabletop Dual-Channel Luminous Look

- **Visual cues**: Satin dark-slate tabletop, silver-black metallic lens barrels and chamfered housings with sparse gold accent rings; two high-contrast functional beam hues (e.g., cyan-blue + amber-gold, or red + green) passing through beamsplitter cubes, waveplates, and mirrors; smoothly coiled physical optical fiber; light-colored labels placed cleanly outside components.
- **Replication cues**: Separate primary and secondary channels with two high-contrast hues; keep hardware relatively dark and legible through machined chamfer speculars, lens-rim highlights, and glass edges; limit tabletop bounce to a short soft diffuse colored band directly beneath each beam (no sharp mirror reflections). Lock topology and whitespace first, then overlay typography on the 2D vector layer.
- **Avoid**: Never add unsupported samples, detectors, or beam expanders for visual symmetry or decoration.

## 3. Dark Crossing Folds + Magnified Beam-Spot Inset

- **Visual cues**: High-contrast red and green luminous beams crossing and folding over a dark tabletop; clearly differentiated profiles for SLM, grating/DOE plate, lenses, and mirrors; white labels with thin leader lines and terminal dots pointing to component bodies; thin dashed rectangular beam-spot inset placed in corner whitespace and linked via dashed callout lines to the active point.
- **Replication cues**: Render large planar elements as "thickened bezel + active plane," enforcing the luminance hierarchy `beams brightest > optics mid-tone > tabletop darkest`; place the inset in open whitespace with connector lines avoiding primary beam paths.
- **Avoid**: Every mirror index must be unique; beam-spot profiles and scale bars must come from real measurements or actual simulations—never fabricated.

## 4. Orthogonal Light-Sheet Illumination & Detection

- **Visual cues**: Cyan-blue lateral thin sheet passing through a translucent rectangular specimen cuvette/block containing sparse high-contrast glossy red spherical particles; green detection beam rising orthogonally through a microscope objective, filter, and tube lens to a camera. Soft longitudinal highlights on silver-black barrels with expanded vertical spacing; optional conceptual corner inset defining axis directions, FOV, or axial resolution.
- **Replication cues**: Clearly distinguish sheet thickness from lateral fan width in perspective; keep the specimen translucent with a soft volumetric bright plane along the sheet; use two distinct hues for illumination vs. detection and keep vertical optics strictly coaxial.
- **Avoid**: Never draw a round cone and simply label it a light-sheet; never fabricate measured resolution or depth-of-focus numbers in conceptual insets.

## 5. Side Excitation & Vertical Layered Imaging

- **Visual cues**: L-shaped composition—left-side blue excitation beam passes through lens/filter into a 45° tilted metallic dichroic holder; the vertical main axis extends downward to a stepped tapered objective and sample stage, and upward through a dashed virtual image plane, tube lens, microlens array (repeating spherical domes), and image sensor, with thin green rays/envelopes showing detection.
- **Replication cues**: Let the vertical detection stack dominate the frame while horizontal excitation supplies the input; expand vertical inter-layer gaps for perspective readability; render virtual reference planes as thin dashed lines rather than solid glass; show ray envelopes converging, expanding, and mapping cleanly across array sub-apertures.
- **Avoid**: Verify dichroic reflection/transmission and conjugate image planes against the real design; dome counts and schematic rays do not represent numerical aperture or ray-tracing data.

## 6. Light Gray-White Studio Thin-Beam Multi-Channel

- **Rules**: See [light-tabletop-and-monochrome.md](light-tabletop-and-monochrome.md) Section A.
- **Visual cues**: Seamless near-white light-gray studio tabletop, soft even top-side lighting, low gray bases, slim metal posts, silver thin rings, transparent glass with faint blue-violet refracted edges; high-contrast saturated thin colored beam lines with restrained glow only at apertures, crystals, or sensor faces; soft AO contact shadows grounding every part; dark curved cables dedicated exclusively to electronic ports.
- **Avoid**: Never fabricate digital counter values or unverified waveplate angles.

## 7. Cool-Gray Monochrome Simplified Teaching Setup

- **Rules**: See [light-tabletop-and-monochrome.md](light-tabletop-and-monochrome.md) Section B.
- **Visual cues**: Soft cool gray-blue surface, simplified dark-gray source box and cylindrical detectors, thin square mirrors, transparent lenses and PBS cubes, uniform green thin bright core with wide soft halo; omit fine screws and complex cabling to foreground folding and branch topology.
- **Avoid**: Shared beam color never implies coherence, equal frequency, or equal power; never confuse curved rotational-adjustment arrows with propagation arrows.

## 8. Light-Base Clean Dual-Arm / Apparatus + Inset & Readout Flow

- **Rules**: See [principle-and-apparatus.md](principle-and-apparatus.md).
- **Visual cues**: Light breadboard or smooth white tabletop; separate multi-branch arms naturally with brushed-aluminum sub-plates or black anodized optical rails to enforce coaxial alignment; enclose 4-f or relay subsystems with a clear 3D acrylic box or pale 2D rounded dashed outline; illustrate microscopic sample mechanisms via a double-tangent circular magnifier inset; optionally place energy-level or readout workflow panels in open corners.

## 9. Standalone Component & Component Catalog Look

- **Rules**: See [optical-component-dictionary.md](optical-component-dictionary.md).
- **Visual cues**: Unified oblique top-down camera and soft studio lighting with consistent silver-gray metal, matte black frames, and clear glass; rounded light-gray cards or transparent standalone canvases with uniform outer margins and independent 2D typography.
