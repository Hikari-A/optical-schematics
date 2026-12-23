---
name: optical-schematics
description: "Create scientific schematics, paper and report figures, 3D tabletop beam-path renders, and optical component catalogs for optics and physics experiments. Supports clean structural comparisons, light and dark 3D tabletops, monochrome beam paths, light-sheet and layered imaging modes, using a hybrid rendering pipeline (3D coordinate draft for geometry locking + text-free AI image rendering + 2D vector overlay for typography). Not for statistical plots, engineering CAD dimension drawings, circuit schematics, biochemical pathways, pure text flowcharts, or slide-deck creation."
---

# Optical & Physics Experimental Schematics

A scientific illustration skill for optics and physics experiments, covering standalone scientific figures, paper/report schematics, 3D tabletop renders, and optical component assets, focused strictly on image and vector illustration deliverables.

## Style Selection & Reference Loading

Activate automatically whenever the task matches, without requiring the user to invoke the skill by name. Select the visual mode based on explanatory goal, source-figure style, and editability requirements. **When the user does not specify a visual style, follow these default rules directly without prompting:**
- **Default 3D mode (horizontal tabletop as the sole default)**: For multi-component experimental setups, beam-path redraws, or unspecified optical setups, **default directly to a light gray-white seamless studio horizontal 3D tabletop (landscape 3/4 oblique view, without a perforated optical breadboard)**. Strictly separate "2D page layout orientation" from "3D gravity direction"—whether a conventional planar schematic is drawn horizontally or vertically on the page, rotate the entire setup flat onto one shared horizontal working plane by default (coplanar optical axes, strictly without adding or removing any source optical components to flatten it). Switch only when the user explicitly requests a dark presentation look, a perforated breadboard, or a vertical optical structure / upright or inverted microscope / vertical layered imaging (vertical supports and geometry follow the user's explicit specifications).
- **Default 2D mode**: For minimal conceptual diagrams, low/high state comparisons, or explicit vector-editable schematic requests, go straight to the clean structural mode.

| Need | Mode & Required Reference |
| --- | --- |
| Classroom explanation, low/high state comparison, vector-editable structure | Clean structural mode: [components-and-layout.md](references/components-and-layout.md) |
| Simple single-chain, dual-arm, or two-beam combining schematics, photo-to-schematic conversion, or apparatus + mechanism inset | [Simple Beam Paths & Photo Conversion](references/principle-and-apparatus.md). Clarify paths, active optical faces, and ports first, then add volume only as needed |
| Multi-component experimental setup, tabletop beam paths, glass/metal with glowing beams, or Blender-style studio look | 3D tabletop mode: geometry & occlusion checks in [optical-geometry.md](references/optical-geometry.md); materials, lighting, glow & compositing in [3d-style-and-rendering.md](references/3d-style-and-rendering.md) |
| User explicitly requests light-sheet illumination, orthogonal detection, or vertical layered imaging | 3D imaging mode: light-sheet/layered geometry in [optical-geometry.md](references/optical-geometry.md) and glow compositing in [3d-style-and-rendering.md](references/3d-style-and-rendering.md) (never trigger vertical stacking merely because an objective or `Sample` appears in a vertically drawn 2D diagram) |
| Light background, thin beams, multi-branch analysis, or monochrome simplified beam paths | Light multi-channel or monochrome teaching mode in [light-tabletop-and-monochrome.md](references/light-tabletop-and-monochrome.md) |
| Standalone optical components, transparent-background component assets, component catalogs, or reusable parts | [optical-component-dictionary.md](references/optical-component-dictionary.md), reconstructed by geometric family under a unified camera angle |
| Quick selection of a specific visual look (light/dark tabletop, light-sheet, layered, dual-arm, etc.) | Consult [style-presets.md](references/style-presets.md) to configure composition, materials, and beams from pure-text presets |

This skill provides visual and geometric specifications using currently available tools, without requiring new dependencies. The 3D guidelines include reusable modeling/compositing sequences and prompt fields; do not state speculative rendering software or parameters as known facts.

This skill is self-contained with pure-text style recipes and a component construction dictionary, requiring no external reference images to run. User-provided source or reference images are used to extract real topology or calibrate visual appearance. If any text reference file itself is missing, state the exact missing file rather than pretending to recover all details from the entry summary.

## Core Execution Pipeline (Hybrid Rendering)

This skill is built around a three-stage hybrid rendering workflow (**script-locked geometry + AI base rendering + 2D vector overlay**):

1. **Lock structure via 3D coordinate script**: Use a lightweight script (Python/SVG) in a unified 3D coordinate system to lock co-height optical axes, reflection normals (`k_out = k_in - 2(k_in · n)n`), beam waists, and zero-occlusion opaque mirror visibility (`dot(to_cam, n) > 0`), exporting a text-free, axis-free structural reference image (export a same-scene top-down view first to verify complex occlusions when needed).
2. **Render text-free base via AI image generation**: Feed the verified structural reference image together with the visual style specification into an image generation model to render a clean base image with zero text, zero arrows, and zero dashed boxes.
3. **2× 2D vector overlay & localized repair**: Read the actual pixel dimensions of the rendered base image, then overlay English (or user-specified) labels, formulas, leader lines, direction arrows, and grouping boxes uniformly on a 2D vector layer. Fix minor flaws via localized editing (inpainting/hard mask) or by updating the 2D vector layer rather than redrawing from scratch.

*Environment note: This skill relies on script execution (for the structural reference draft and 2D vector overlay) working together with an image generation model. If the current environment cannot run scripts, inform the user upfront that geometric precision and label typography will degrade substantially; this skill does not guarantee stability for scriptless pure text-to-image generation or pure Blender/Three.js code output.*

## Turning Physics into Graphics

### Separate Optical Topology from 3D Geometry

Use input schematics primarily to extract component functions, sequence, branches, propagation directions, and explicit parameters. A 3D redraw may rearrange camera angle, positions, spacing, component housings, and label placement. For multi-branch or complex setups, actively restructure the overall beam routing and tabletop layout for spatial readability and visual balance (e.g., opening crowded branches, adjusting folding directions and aspect ratios) instead of staying trapped in the 2D schematic's planar arrangement—while strictly preserving the original optical topology and physical mechanism. Unless the user explicitly asks to preserve the original 2D layout, do not treat screen up/down/left/right, polyline bends, or thick colored blocks as literal 3D coordinates or beam envelopes.

First determine orientation (default laid flat horizontally; vertical only when explicitly specified), aspect ratio (default landscape), active optical surfaces, optical axes, and reflection/transmission relations in a single unified scene coordinate system, then project through one shared camera. Standard benchtop instruments—lasers, spectrometers, light sources, cameras—must rest level on one shared horizontal support plane (sharing an implicit level ground plane with contact shadows even in mount-free studio style); never stack them floating unsupported vertically in mid-air. All layout adjustments must obey objective physical and geometric laws as a hard floor—including the law of reflection, beam-profile/waist evolution before and after lenses, beam-diameter continuity through flat optics, true occlusion, and unified perspective. Never introduce physically or geometrically invalid bends, fake focal points, or mesh interpenetration for aesthetics. Preserving the principle means preserving connections and functions, not tracing the source drawing's 2D geometry. Merely adding glow to thick 2D polylines or putting pedestals under flat shapes does not constitute a physically valid 3D optical layout.

### Mandatory Stop-and-Ask Red-Line Checklist

Whenever any of the following occurs, **pause and ask the user briefly—never guess or fabricate**:
1. **Ambiguous key beam-splitting/combining optic** (standard BS vs. polarizing beam splitter PBS vs. dichroic mirror DM).
2. **Unclear single-pass transmission vs. retro-reflected double-pass path** (directly affects waveplate pass count and output port).
3. **Unlabeled boxes, black dots, or ambiguous arrows in the source figure** that affect the core mechanism.
4. **Cropped/missing critical components at the source-image border, or an obvious physical contradiction in the source figure** (such as a PBS paired with a double-pass $\lambda/4$ waveplate drawn exiting back toward the original input port)—point it out first and ask whether to faithfully reconstruct/redraw the source figure or correct it according to physics, explicitly stating in the options which specific components or ports the physical correction will add, remove, or reroute so the user is never surprised by structural changes.

*(Note: Never prompt the user with multiple-choice questions about non-red-line visual preferences such as visual style, light/dark background, color palette, camera angle, or aspect ratio—follow the defaults above directly when unspecified. Even when a red-line confirmation is triggered, **ask only about the red-line issue itself and never piggyback visual style choices onto it**.)*

Default language rule (overridable): All in-figure component names, parameter annotations, legends, and callouts default to English with accurate units and symbols, regardless of whether the source figure or conversation is in another language. Follow the user's explicit language request whenever specified for the current task. Conversational explanations follow the user's language.

1. Extract components, spatial relations, propagation directions, state changes, and one takeaway statement from user text or reliable sources. Lock the physical relationships the viewer must understand before choosing shapes; confirm any red-line ambiguity before drawing. Whenever the figure includes **two or more functionally distinct light sources, analyzers, or detectors** (e.g., laser, white light, spectrometer, camera, power-meter sensor), define each instrument's light/dark role tone, silhouette proportions, and port geometry upfront per the 4-dimension anti-lookalike rule in [optical-component-dictionary.md](references/optical-component-dictionary.md)—never clone the same enclosure box.
2. Use a horizontal or vertical layout for a single setup; use isomorphic side-by-side panels when comparing two states. Keep identical component positions, sizes, and label ordering across both panels, changing mainly the angle, path, state, or emphasis that actually differs.
3. In clean structural mode, build the apparatus from rectangles, ellipses, cylinders, thin lines, and directional arrows, using only subtle gradients for volume. In 3D mode, construct components, materials, and beams per the corresponding 3D style guides while keeping component relationships primary over decorative rendering.
4. Layer order: background → components → process arrows → labels, formulas, and takeaways. Get structure and direction right before adding subtle texture or visual polish.

Decide how much external mechanical support to draw based on the final display size. When optics are densely packed, neighboring bases collide, or mounts occlude beams, omit outer lens rings, crystal holders, posts, and bases as needed while preserving the active optical surface, clear aperture, orientation, and design optical-axis height. When a mount is needed to explain tilt, translation, or fixation, draw only the parts necessary to communicate that motion. When components are sparse with generous whitespace, draw realistic mounts, short posts, and bases to show volume and tabletop grounding. Base the trade-off on visual density and explanatory intent.

## Visual Language

- **Structure**: Thin rectangles for mirrors/plates/baffles; cylinders or blocks for media; sparse, evenly distributed dots for particles; group components separately. If dot count or color represents a real physical state, state it explicitly.
- **Process**: For example, laser schematics often use red for laser propagation and blue for pumping. Define color meanings first for any new domain, and reinforce them with labels or line styles rather than relying on color alone.
- **Direction**: Single-headed arrows for one-way propagation; two spaced opposite-direction paths for round trips; explicit branches for leakage or loss. Do not use a bidirectional arrow (which denotes a relationship) to represent light or particles traveling both ways along one path.
- **Labels**: Place component names near the optic, with function in parentheses on a second line; place process names beside arrows. Keep labels outside the beam path where possible and avoid long text crossing the apparatus.
- **Hierarchy**: Keep the apparatus as the visual centerpiece, use state titles for navigation, and place one to two explanatory sentences at the panel bottom. Place formulas and overarching relations separately only when needed; never force full-page boilerplate onto every schematic.

## Deliverables & Editability

Determine output format and aspect ratio from the user's intended use:

| Use Case | Output Choice |
| --- | --- |
| Standalone image, web, or document figure | Choose landscape, portrait, or square composition to fit the subject; provide requested PNG, SVG, PDF, or other specified format (do not lock to 16:9) |
| Paper / report figure | Match actual column width, typography, resolution, and format requirements; provide vector or high-resolution raster plus source files as requested |
| Full object or data editability | Use vector (SVG/PDF) or 3D scene source files; state clearly which objects are editable and never equate a raster image with an editable source file |

Choose a complete background or transparent background based on composition. When transparency is explicitly requested, preserve a true alpha channel and never pre-bake a dark background into semi-transparent regions. When using dark-background glow, account for the target background and supply a background-compatible version if needed, without attaching multiple unrequested variants by default.

When vector-editable delivery is requested, keep mirrors, media, particles, each beam path, and text labels separate and logically grouped—never rasterize the whole figure and claim it is editable. In 3D rendering mode, use a high-resolution text-free base render plus an independent editable 2D vector annotation layer; if the user simultaneously requests 3D shading and full native vector editability for every component, use a simplified vector structure that satisfies editability and explain the visual trade-off instead of silently flattening to a raster image.

Check PNG sharpness at final display size; check SVG/PDF text, endpoints, and clipping. Match an existing document's typography, primary color, and layout when applicable; compose standalone figures freely around the subject. Dark-blue header + light-blue panel is only an optional style—do not add fixed navigation bars, page numbers, reference footers, or large takeaway boxes unless the task actually includes that information.

HTML may serve as an intermediate preview artifact, while strictly preserving the user's requested final delivery format.

## Accuracy & Verification

### Visual Inspection Fallback & Localized Repair

- **Visual inspection fallback**:
  - Whenever the current environment can read/view generated images, open and inspect the **actual delivered image** after every generation or localized edit to verify topology, component count, physical semantics, and spelling. Prompts, coordinate drafts, or previous-version checks serve only as cross-references.
  - In pure CLI or non-multimodal environments where generated images cannot be viewed, **never claim the final image was visually verified**. Explicitly inform the user that the current environment cannot view images, and output a targeted 3–5 item **manual inspection checklist** highlighting the highest-risk components, ports, polarization/beam profiles, and formulas.
- **Localized repair first (never redraw from scratch for minor defects)**:
  - **Localized defects**: Single label typo or subscript/superscript error, local beam color drift or unintended divergence, sharp kink in an optical fiber, material drift or omission of a single small optic—fix via localized editing/hard mask or direct edits to the 2D vector layer, then re-check adjacent connections. Do not regenerate the entire image.
  - **Global defects**: Broken overall optical topology, severe occlusion of critical components from the main camera angle (or side-branch instruments turned backward showing only an anonymous box back), or globally distorted beamsplitter perspective that localized repair cannot salvage—adjust the structural reference/branch placement and re-render.

### Core Optical Physics Checklist

1. **Polarizing Beam Splitter (PBS) & waveplates**: Verify p-polarization transmission and s-polarization reflection are self-consistent. Enforce the **double-pass $\lambda/4$ waveplate rule**: a beam exiting a PBS → passing through a $\lambda/4$ plate → reflecting off a mirror/retroreflector → passing through the $\lambda/4$ plate a second time rotates its linear polarization by 90°, so upon returning to the PBS **previously transmitted light reflects and previously reflected light transmits** (exiting or recombining via the fourth port; never draw it returning straight into the input laser port unless confirmed per the red-line rule).
2. **Beam Splitter (BS) & Dichroic Mirror (DM)**: A standard BS must clearly show both transmitted and reflected branches—never drop one branch or draw single-way pass-through. For multi-wavelength combining/splitting on a DM, verify long-pass/short-pass behavior matches the labeled wavelengths.
3. **Unidirectional optics (optical isolator / Faraday rotator)**: Check arrow and housing direction to confirm no backward-propagating beam violates unidirectional isolation.
4. **Lenses & beam expanders**: A Keplerian beam expander must show a **real internal focal point (beam waist crossing)** between the two lenses; a Galilean expander has no real internal focus while beam diameter still evolves continuously, and the collimated diameter ratio before/after expansion must be visually logical. Focusing lenses must place their focus at the pinhole, sample surface, or detector plane; beam diameter must remain continuous across flat mirrors and thin parallel plates.
5. **Non-physical colors & legend consistency**: In 3D renders, never depict visible or near-infrared laser beams by default as black or dark-gray solid rods (except in 2D vector diagrams explicitly requesting black lines). Multi-color beam diagrams must document the color-encoding rule in a corner legend or caption (wavelength, frequency components $f_1/f_2$, polarization state, or functional branch).

### 3D Optical-Path Delivery Checklist

Read the reference guide for the chosen mode before drawing, and apply the user's specified style and constraints to the current setup.

1. Trace every beam path from source to receiver. Verify emission begins at the active aperture on the housing face and passes through the right mirror faces, waveplates, lenses, pinholes, and sample illumination face. Ports and active faces along the same horizontal path must share the same height; out-of-plane propagation must originate from an explicit optical redirection. Verify incident direction, surface normal, and outgoing direction at every turn.
2. Check divergence, collimation, expansion, and focusing against each component's physical function. Keep beam cores centered on their straight optical axes, keep beam diameter continuous across mirror reflections, and place known beam waists at their true positions; **between an imaging/focusing lens and a sensor chip or spectrometer slit, verify the beam tapers smoothly toward convergence rather than staying a constant-width parallel line**. Branches that only indicate routing may use uniform thin width.
3. From the actual delivery camera view, verify the figure did not mechanically stand a vertical 2D page layout up into a floating vertical tower (confirm lasers, spectrometers, light sources, and cameras rest level with zero unsupported levitation), and inspect mount density trade-offs, geometric consistency across same-type components, and label language (default English, or user-specified language). If a breadboard is included, verify threaded hole-grid alignment. For Blender-style renders, confirm glass thickness, metallic bevel highlights, and unified studio lighting remain legible at final delivery size.
4. **Semantic instrument distinguishability & orientation audit**: With text labels hidden, can light sources, spectrometers, cameras, and power/photodiode sensors be told apart at a glance by silhouette, role tone, or viewer-facing cues? Specifically verify: (a) branch placement/orientation lets distinguishing faces turn naturally toward the viewer with **no unrequested port-closeup floating insets**; (b) `CCD` ports show realistic recessed dark-cavity depth (neither a convex projector lens nor a flush oversized gold-pin CPU chip). Fix single lookalike or distorted enclosures via localized editing; if an instrument's back blocks its features, relocate the branch and re-render.

Fix any defect using the localized-repair-first rule, then re-verify that branch and its neighboring connections. When a critical intersection is occluded, verify it using the same-scene 3D coordinates or a top-down auxiliary view, and check whether the delivery camera view communicates the relationship clearly. If any critical detail remains unverified, deliver as pending confirmation and name the exact location.

### General Checklist

- If a breadboard is drawn, follow the breadboard hole-grid and optical-rail alignment specification in [optical-geometry.md](references/optical-geometry.md).
- Verify component ordering, inputs/outputs, arrow start/end points, and paths match the real mechanism. Small visual offsets for clarity are allowed, but must never imply nonexistent parallel cavities, extra channels, or reversed directions.
- Ensure 3D reflections, beam profiles across lenses, and shared optical axes follow unified geometry—never substitute visual polish or 2D schematic shortcuts for geometric checks. Verify label language, spelling, and parameter attribution; visual inspection is not equivalent to numerical ray tracing.
- Where dots, lines, transparency, or lengths are schematic only, do not let viewers read them as literal particle counts, powers, durations, or dimensions. Add "Schematic, not to scale" when needed. Never fabricate unsourced measurements, simulations, or experimental results.
- For Q-switched laser cavity state comparisons, check Q-factor, lifetime, threshold, and tilted-mirror boundaries in [components-and-layout.md](references/components-and-layout.md).
- Watermarks and citations in example or reference materials are never citation sources for a new figure; cite only materials actually read that support the current mechanism.
- Inspect labels, side-by-side consistency, arrow occlusion, formula subscripts/superscripts, and component margins at final output size. Verify vector or scene object hierarchy whenever editability is requested.
- Report format, editability, and verification scope concisely—file existence, object editability, and visually verified rendering are distinct claims.
