# Simple Beam Paths & Photo-to-Schematic Conversion

State the questions the reader must be able to answer from the figure first. If the goal is simply to show where two beams combine, which sample they pass through, and which port detects them, one clean primary figure is enough. Even with many cascaded optics, keep the visual style clean whenever the connection topology is simple. All guidelines below execute directly from text.

## Default Style for Simple Beam Paths

On a light tabletop or perforated breadboard, align two rows of optics along their respective axes. Use high-contrast pairings such as cyan and soft red to distinguish arms, routing neutral-toned electrical cables from detectors to a counter. Multi-branch setups may also mount each arm on its own brushed-aluminum sub-plate or black anodized optical rail to visually group channels and reinforce coaxial straightness.

1. Trace every source all the way to its receiver, listing essential optics, splitting/combining points, and ports. Draft with thin straight lines and clean outlines first: keep single chains readable at a glance, highlight the combining point clearly for dual-beam merging, and leave unambiguous endpoints for independently detected arms.
2. Default to a white or light-gray base, mild top-down or orthographic projection, and crisp short English labels. Distinguish components with thin disks, cubes, angled mirror faces, and open-aperture detectors. Show propagation along the optical axis; add beam envelopes only when focusing, expansion, or clipping is central to the explanation. Keep beam cores crisp and halos faint enough that clear apertures stay visible.
3. Reuse one color per branch, share a single optical axis after beam combining (adding a brief English note for collinearity if needed), and distinguish optical fibers, electrical cables, and free-space beams by line style or material. Keep mounts only when height, tilt, or fixation matters—simple schematics may omit the entire breadboard. Add corner insets only when the reader needs real data comparisons or a specific microscopic mechanism.
4. Inspect at final display size and trace every source, turn, splitter/combiner, sample, and detector in order. If direction can only be guessed from glow, fix geometry and occlusion before tuning shading. For dual-wavelength sample illumination, verify both incident arms and the shared post-combining collinear segment.

## Converting Hardware Photos to Schematics

When creating a "schematic above / lab photo below" comparison or redrawing from a lab photograph, anchor first on unmistakable hardware—such as a central crystal, rotary waveplate mounts, and terminal detectors—then pair remaining segments by adjacency. Log which active face each segment leaves, which aperture it enters, and which optics it traverses. The camera viewpoint may be adjusted while preserving optical order, branch membership, and reflection geometry. Projected crossings represent optical coupling only when a real optic and mechanism exist there.

Simplify rotary mounts into clean rings showing adjustment direction, keep lens clear apertures and orientations, and retain active crystal faces. Keep one representative post/mount where needed to convey beam height or tilt, omitting spare screws, unused posts, and unrelated cables. Draw only connections substantiated by available evidence in occluded areas; verify superimposed colored lines, instrument display values, and suspicious abbreviations in photos against the actual experiment. When delivered side by side, synchronize component IDs and branch colors across both views.

## Magnified Mechanism Inset at the Sample

Keep the primary view focused on the horizontal relay path and vertical sample, illumination, and detection axes. When stronger laboratory realism is desired, pair a clean white/light-gray bench foreground with a heavily blurred shallow-depth-of-field lab background (kept strongly defocused so it never competes with foreground optics). To group a multi-optic subsystem (such as the lenses and irises of a 4-f imaging relay), wrap it either in a pale 2D rounded dashed box or, in 3D renders, a clear acrylic enclosure box with crisp edge highlights—keeping box borders clear of labels and keeping beam continuity readable.

When the key physics occurs inside the sample (e.g., optical-tweezer beam waist and bead restoring force), draw two thin tangent callout lines from the exact interaction spot to a circular magnifier inset (or thin dashed rectangular inset) placed in whitespace. Show only the waist, particle, equilibrium reference, and displacement/force vectors needed for the explanation. Mark the displacement reference clearly and verify sign/direction conventions against the current coordinate definition. Never carry over formulas, objective specs, or beam colors from unrelated examples.

## Combining Apparatus, Microscopic Mechanism & Readout Pipeline

Organize the main figure by optical channel and give the apparatus the largest visual share; use black anodized optical rails to keep dense coaxial arms aligned. Place an energy-level or interaction diagram in one corner only when signal origin needs explanation, and place a compact readout workflow (counting → correlated data → analysis) in another corner only when data processing is part of the story. Tie auxiliary panels to the main setup via matching channel names or detector IDs. Require current-task evidence for energy levels, transitions, and plots; if only workflow steps exist, use concise arrowed blocks. Without those explanatory needs, devote the entire canvas to the optical path.

## Breadboard & Beam Consistency

Breadboard hole-grid, base, and optical-rail alignment across all four scenarios above follows [optical-geometry.md](optical-geometry.md) Section 3. Keep free-space propagation strictly straight in homogeneous media, and separate beam-width evolution across lenses from the central optical axis.
