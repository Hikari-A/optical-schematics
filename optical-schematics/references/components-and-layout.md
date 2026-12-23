# Component Construction & Layout (Clean Structural Mode)

## Visual Structure for Side-by-Side State Comparisons

A standard two-panel comparison uses a white canvas, a dark-blue title, and two light-blue panels. For example, comparing low-Q vs. high-Q laser cavities: the left panel uses a tilted mirror and an escaping red arrow to express weak feedback, while the right panel uses an upright mirror and opposite-direction red arrows to express round-trip amplification; both sides retain the gain medium and pump arrows. Each panel carries two short explanatory lines below the apparatus, with formulas and takeaways placed separately.

The reusable pattern is "identical structure with only the key state changed" plus the three-layer hierarchy of **components + process + explanation**. Particle dots, slightly offset beam paths, and medium volume are strictly schematic—do not read particle count, real optical path length, population-inversion ratio, or physical dimensions from them.

## Recommended Starting Values

These values are drawing starting points, not fixed pixel specs or mechanical engineering dimensions. Existing user document styling takes precedence.

| Element | Starting Value / Approach |
| --- | --- |
| Primary / body text | Deep blue `#0B5394`, near-black body `#202020` |
| Panels | Very light blue `#EAF4FB`, thin border `#D2E4EF`; borderless is also fine |
| Beam path | Red `#E32636`, 1.8–2.8 pt, uniform arrowheads |
| External excitation / pump | Blue `#1768AA`, 1.3–2.0 pt |
| Mirrors / plates | Light blue `#D9ECF7`, near-black stroke 1.0–1.4 pt |
| Gain medium | Pale pink `#F5C5CC`, slightly darker outline `#A9747D`, fill opacity starting around 60%–80% |
| Particles | Blue `#248ACA` small circles; avoid unexplained random sparkles |
| Component labels | Start around 18–22 pt for half-page figures; at most two lines (name + role) |
| State titles / captions | Titles from 22–28 pt; captions from 18–24 pt |

Check stroke weights and font sizes at final display size—never shrink text indefinitely. Fill opacity does not represent physical transmittance and does not share the statistical meaning of confidence bands.

## Basic Component Drawing

### Mirrors, Output Couplers & Thin Plates

Use a narrow rectangle for cross-sections with a subtle horizontal blue-white gradient to suggest material thickness while keeping crisp outlines. When rotating a component, rotate both the rectangle and its anchor points together—never tilt the shape while leaving arrows connected to the old position.

High-reflectivity mirrors and partially transmissive output couplers may share the same geometry and be distinguished via labels. Start output arrows at the exiting face and terminate reflected arrows on the actual reflecting face. Opacity does not automatically encode reflectivity unless documented in a legend.

### Gain Media, Transparent Cylinders & Material Blocks

Construct a horizontal cylinder from a semi-transparent body, a left-end ellipse, and a right-end arc/ellipse. Set end-cap height equal to cylinder height with width starting at 0.25–0.4× height and matching perspective on both ends. Use only a gentle gradient to suggest volume—avoid harsh speculars that obscure interior particles.

Keep particle dots inside the active medium volume. Keep equivalent particles roughly uniform in size across a few staggered rows to avoid an artificial grid without generating noisy dense scatter. Use an explicit legend to represent state changes rather than merely varying dot count randomly.

When cylindrical geometry adds no explanatory value, a simple rectangular block is sufficient; semi-transparency does not represent physical transmittance.

### Pumping, Excitation & Incidence

Draw a few evenly spaced unidirectional arrows pointing from outside into the medium, sharing a single label ("Pump" or the actual name). Roughly five top arrows is merely a schematic density example—not a fixed count, beam number, or mandatory incidence direction.

Draw end-pumping entering through the end face and side-pumping only from the side. Stay faithful to the real mechanism rather than copying an example layout.

### Round Trips, Feedback, Output & Loss

- **Single pass**: Continuous unidirectional arrow passing through the relevant optics before reaching the output.
- **Round trip**: Two slightly vertically offset opposite-direction paths (one rightward, one leftward) to prevent arrowhead collision. Multiple round trips may use sparse directional markers labeled as schematic.
- **Partial transmission**: Continue the output beam outward while keeping the reflected return path—never draw all arrows exiting while labeling the cavity "high feedback."
- **Leakage / deflection**: Branch off at the active element along a mechanism-consistent schematic direction without drawing a physically impossible reflection angle.

Uniform arrow width does not imply equal power; if stroke width or color encodes optical power, provide explicit values, a legend, or a note.

## Normalized Coordinate Guide for Side-by-Side Comparisons

Given available width `W` and height `H`, reserve 3%–5% outer margins and a 2%–3% `W` gap between two equal-width panels. Use normalized internal panel coordinates for easy reuse:

| Region | Panel Starting Coordinates |
| --- | --- |
| State title | Top ~0–12% height |
| Main apparatus | ~20%–62% height |
| Left / right boundary optics | ~15% / 82% width |
| Central medium | ~32%–70% width |
| Component labels | ~64%–75% height, close to targets |
| State caption | ~78%–96% height, generous line spacing |

Treat these as starting points rather than a rigid grid; adapt to label lengths and real component counts. Keep shared structures at identical local coordinates across panels, varying only the compared state. If crowded, trim non-essential text instead of shrinking fonts below readability.

Single-panel figures follow the same structure without comparison slots or redundant caption boxes. Omit duplicate titles, formulas, or takeaways already covered in the surrounding document.

## Objects & Layer Hierarchy

Recommended layer order: background/containers → mirrors/media → particles/states → beam paths/inputs-outputs → labels → minimal callout highlights. Adjust local z-order where needed so intersections read naturally.

Group each physical component separately so labels can move with parts while keeping text editable. Group each panel at the top level, keeping shared titles and legends independent. Reuse shapes wherever possible and keep connectors snapped to component anchors.

## Scientific Content Boundaries

The blue/red mapping is a laser-cavity example, not a universal color standard across domains. Laser cavity schematics must distinguish medium excitation energy from intracavity optical energy, pumping from stimulated emission, and high-reflectivity mirrors from partially transmissive output couplers. Verify Q-factor, lifetime, and threshold formulas against actual definitions and sources before writing them—never generalize blindly from example formulas. A tilted mirror is only one way to illustrate low feedback; when switching to an acousto-optic or electro-optic modulator, draw the actual modulator instead of assuming every low-Q state uses a tilted mirror.

When extending this layout to other physics experimental comparisons, preserve the comparison structure and visual hierarchy while substituting authentic domain components and symbols. Schematics never replace CAD dimension drawings or serve as proof of experimental results.
