# Optical Component Geometry & Asset Reconstruction Dictionary

Transferable geometric families, materials, and visual specifications for optical components without relying on cropped screenshots. This document is a **construction and styling specification** for guiding AI image generation, 3D modeling, or asset preparation—not a pre-cut 3D mesh or transparent PNG pack.

## 1. Separate Appearance from Physical Function

Never equate generic abbreviations or channel labels with fixed component shapes: for example, "Idler" is a channel name rather than a hardware class, and abbreviations like `P1/P2`, `PC`, `L/1`, or `MM1` must be resolved from the actual experimental system. Nearly identical thin disks may serve as lenses, waveplates, polarizers, filters, or mirrors—never infer physical function solely from coating tint, bezel shape, or shorthand labels.

Identify each component's real physical role in the task first, then pick the matching geometric family. Similar housings may share a base geometry while defining physical function, active face, propagation direction, ports, and labels independently.

### 4-Dimension Anti-Lookalike Rule for Enclosed Instruments (Semantic Visual Differentiation)

Scientific schematics prioritize **semantic visual differentiation** over mechanically cloning generic industrial metal boxes. Whenever a figure contains **two or more functionally distinct enclosed instruments or modules** (e.g., laser, broadband light source, spectrometer, camera, power-meter sensor), **never reuse the same enclosure template**—separate them strongly across at least **2 of the 4 dimensions** below:

1. **Light/Dark Role Coding (Highest Priority)**: Render **emitters** (lasers, broadband sources) in **light tones** (brushed silver-aluminum, cool light gray); render **receivers and analyzers** (spectrometers, CCD/CMOS cameras, photodiodes, power-meter sensors) in **dark tones** (matte charcoal, dark anodized gunmetal—using crisp chamfer rim highlights on dark tabletops); render **special cavities** (integrating spheres) as **matte white/light-silver spheres**.
2. **Housing Silhouette & Aspect Ratio**: Clearly separate elongated rectangular blocks, wide/short housings, low/wide or subtly trapezoidal spectrometer bodies, compact cubes, thin flat disks, finned thick circular/square heads, and spheres.
3. **Active Port & Visible Feature Face**: Prioritize branch placement or orientation (e.g., placing side-branch instruments on the far side of the main axis) so recognizable feature faces turn naturally toward the viewer—distinguishing a small recessed circular bore (laser), a large frosted collimating window (white light/LED), a deeply recessed dark C-mount cavity (imaging camera), a subtle viewer-facing spectral band (spectrometer), and fiber/SMA ports.
4. **Restrained Text-Free Micro-Cues**: Optionally add **one purely geometric, text-free cue** on a viewer-visible side or top face (e.g., cooling fins, a slim text-free spectrum color-band mark, or a short coaxial pigtail/connector) without violating the text-free base-render constraint.

**Explicit Prohibitions**:
- Never draw a "fully transparent cutaway housing packed with complex internal gratings and mirrors" just to identify a spectrometer (image generators easily tangle internal optics and steal visual focus from the main beam path).
- **No floating port-closeup insets**: Unless the user explicitly asks for a magnified inset, never add corner `Beam-facing view`, cutaway, or port-closeup floating boxes to compensate for a hidden slit or back-facing port.
- Never invent large external monitors, desktop PC towers, or tangled long cables unless requested in the source figure.

## 2. Reusable Geometric Families & Instrument Visual Prototypes

All proportions below are schematic visual cues, never mechanical CAD dimensions.

| Geometric Family / Instrument Type | Housing Tone, Silhouette & Materials | Key Identifying Features & Placement Notes |
| --- | --- | --- |
| Laser | Brushed light silver-aluminum, **elongated** chamfered rectangular block; optional subtle side cooling grooves | Front **small recessed circular emission bore**; optional purely geometric text-free thin color ring; define the exact emission axis and never make the entire housing glow |
| White Light / Broadband Source | Light cool gray or warm gray, **shorter and wider** housing or cylindrical lamp body | Front **large-aperture frosted/opal condensing window** + louvered cooling vents (clearly distinct from a laser's small bore) |
| Spectrometer / Spectroscope | Matte dark gray/charcoal, **wide and flat or subtly trapezoidal** body | Immediately recognized by its wide/flat silhouette + **one very restrained, text-free slim spectral color-band geometric mark on a viewer-facing side**; a narrow entrance slit is strictly an **optional secondary detail** (hinted lightly only when the beam-facing side is naturally visible—never cut into the top lid and never shown via a corner floating inset; use a fiber port when fiber-fed) |
| Imaging Camera (CCD / CMOS) | Compact matte dark-gray/charcoal **small cube noticeably smaller than the laser**, with only subtle brushing or very shallow side grooves (**no heavy full-top/full-side heatsink fins**) | Default to a lensless body whenever an imaging/focusing lens already precedes it; front moderate-diameter **deeply recessed dark threaded C-mount cavity** with the sensor sitting **deep at the cavity bottom as a modest-sized flat rectangle with subtle low-saturation dark blue-gray sheen** (realistic recessed shadow and depth); **avoid both extremes**: neither a convex coated projector/webcam lens nor an oversized flush-mounted CPU chip covered in gold pins or rainbow iridescence |
| Photodiode / APD Sensor | Slim, thin dark **small circular disk or compact flat tab** on a thin post | Noticeably smaller than lasers and cameras; centered small dark circular active area; optional very short slim coaxial pigtail underneath |
| Thermopile Power Sensor | Dark-gray/charcoal metallic **thick circular or square head** | **Distinct radial or parallel heatsink fins** + centered dark circular absorber target (immediately distinct from photodiodes and cameras) |
| Pyroelectric Energy Sensor | Thin, flat **matte circular disk/puck** mounted directly on a slim post | Large-proportion dark circular absorber coating with a slim, clean profile |
| Integrating Sphere Sensor | **Matte white / light-silver sphere** | Clean dark circular entrance port on the sphere surface with a compact side detector barrel |
| Detector / SPD (Boxed / Fiber-Coupled) | Compact dark-gray mini metal box or short cylinder | Front circular window or fiber coupler with optional rear/side cable jack; terminate light at the active face and never treat an SMA jack as optical input |
| Quadrant Photodiode (QPD) | Dark-gray square or rounded-square metal detector head | Centered circular photosensitive target divided by a fine crosshair; land the beam accurately on the quadrant target rather than drawing a generic camera lens |
| Unmounted lens | Thin transparent convex disk (biconvex/plano-convex per task); narrow edge specular, low internal contrast | Preserve front/back orientation and curvature when meaningful; never replace distinct lens types with one generic symbol |
| Generic optic disk (lens/waveplate/filter) | Thin circular disk + narrow metallic retaining ring; transparent, semi-transparent, or reflective face | Distinguish disk type and function via accurate labels and verified settings rather than arbitrary colors |
| Black circular lens mount | Thick square or rounded-square plate with central clear bore, dark retaining ring, optional pair of small mounting holes | Distinguish clear aperture from dark backing plate; route beams strictly through the clear bore |
| Metallic mirror face | Silver-gray circular disk or thin rectangle with localized specular highlight; optional slim bezel or backing mount | Align surface normal to the exact path turn; never draw concave/curved mirrors without source basis |
| Dichroic mirror / optical filter look | Neutral transparent disk + very faint cyan/violet/gold specular tint, thin metallic rim | Reflection/transmission bands come from system specs; coating tint never substitutes for spectral properties |
| PBS / beamsplitter cube | Transparent cube with crisp edge highlights, subtle dark edges, and optional internal diagonal interface | Lock optical center and active diagonal plane; branches never emerge randomly from cube corners |
| Corner-cube retroreflector | Tri-orthogonal transparent glass tetrahedron with flat triangular/circular entrance face and crisp internal edges | See [optical-geometry.md](optical-geometry.md) Section 4 for full 3D construction, non-interpenetration, and parallel-return verification |
| Crystal & crystal mount | Small transparent/translucent rectangular block seated in an open clamp or low pedestal, optional pale yellow/violet tint | Never identify BBO, PPLN, etc. by appearance alone; size, optic axis, and cut require real source basis |
| Waveplate / polarization analyzer stack | Reuse two or more distinct thin disks/retaining rings arranged coaxially in exact optical order | Preserve independent angle/label per element; never collapse a stack into an unexplained thick barrel |
| Lens tube / beam expander | Two to three coaxial cylinders with front and rear lens faces; silver-black segments, slim rings, mild axial chamfers | Never estimate inter-lens spacing or magnification visually from examples; maintain strict coaxial alignment |
| Microscope objective | Stepped tapered metallic barrel + silver-black knurled ring + thin color/gold identification band + small-aperture front lens | Orient front lens clearly toward the sample and distinguish from straight beam-expander barrels; never fabricate NA/magnification engravings |
| Iris / slit aperture | Dark thin metallic plate or ring with recognizable multi-blade circular iris or narrow rectangular slit at center | Clearly distinguish opaque baffle plate from central clear opening; beam passes strictly through the aperture, never piercing metal |
| AOM / EOM modulator module | Silver-gray rectangular housing with clear front/rear apertures; optional needed electrical ports | Housing shape alone does not prove modulation type; add diffracted branches only when physically present |
| SLM / planar processor | Thin rectangular active surface + dark bezel and finite thickness, optional very subtle pixel/trace texture | Distinguish active face from backplate; reflective vs. transmissive operation comes from the task, never guesses |
| Coincidence counter / TCSPC unit | Chamfered enclosure + front panel + multiple ports, optional display window | Overlay panel text in 2D afterward; never fabricate fake numerical counts or timing readouts without real data |
| Linear / delay translation stage | Stacked two-tier mini platform with guide rails/carriage, end micrometer screw, and sparse mounting holes | Align travel direction to the real delay axis; the stage itself is not a reflector and never invents optical path length |
| Optical fiber & connectors | Smooth continuous-curvature thin solid fiber; segmented metal cylindrical connectors with dark strain-relief boots | Define both port ends clearly with natural tangential exit/coiling and zero sharp kinks; coil loop count is visual only, never real fiber length or delay |
| Electrical cables & plugs | Thicker soft dark curves + modest metallic threaded plugs/sleeves | Separate electrical cables from optical fibers by color, thickness, and ports; never share undefined connectors |
| Mounting base / platform | Low chamfered rectangular block with sparse through-holes/counterbores in silver-gray metal | Hole layout is schematic (not a machining drawing) and shares the platform's projection |
| Fasteners & tools | Sparse socket-head cap screws, washers, and L-shaped hex keys arranged by size | Include only in standalone asset catalogs or assembly explanations—never clutter system beam diagrams |

## 3. Reconstruction Proportions & Anchors

Anchor proportions within a family to clear optic diameter `D`: start with disk thickness `0.04–0.12D`, retaining-ring outer diameter `1.15–1.35D`, and square-frame outer width `1.3–1.6D`. Real specifications or styling requests override these defaults; these values are neither standard part dimensions nor measurements from examples.

Record the following metadata for reusable assets or scene files:

```text
Name & Real Role: [Readable name; never only ambiguous shorthand]
Geometric Family: [Disk / Mount / Cube / Barrel / Box / Stage / Cable]
Active Faces & Orientation: [Entrance face, rear face, reflective plane, local normal]
Optical Anchors: [Clear-aperture center, real input/output directions]
Mechanical Anchors: [Base contact plane, post attachment point]
Electrical / Fiber Ports: [Record visible ports only when type is unconfirmed; never guess function]
Materials: [Metal / Transparent dielectric / Reflective coating / Dark polymer]
Camera & Lighting: [Shared across the entire set; never vary arbitrarily per part]
Labels & Scale: [Fill real specs only; explicitly mark schematic proportions]
```

When reusing a component inside a setup, rotate around its optical center and snap its mechanical anchor to the tabletop—never shift a pre-rendered sprite while leaving beams connected to the old coordinates. For large angle changes, re-render from the source geometry rather than stretching a 2D image to fake a new viewpoint.

## 4. Standalone Components & Component Catalogs

- **Single component**: Leave even whitespace on all four sides with no clipped edges, showing active face and thickness; omit beams, tabletops, arrows, and labels by default. Use a true alpha channel when transparent backgrounds are requested—never pass off white/gray fills as transparency.
- **Component catalog**: Lock camera azimuth/elevation, key-light direction, shadow softness, background, margins, card corner radius, and text baseline across the entire catalog. Group matching families per row, put names on an independent 2D text layer below each item, and repeat models only when genuinely distinct.
- **Scale policy**: Across dissimilar categories, size components harmoniously per card and mark "Not to scale"; when true size comparison is requested, enforce one uniform scale across the full set without enlarging small parts.
- **Grid hierarchy**: Optionally pair a main-component large-card section with a compact bottom accessory row for fasteners/cables while avoiding messy irregular grids. Prefer uniform square/rectangular canvases for standalone icons, keeping body and shadow inside canvas bounds.
- **Background adaptability**: Keep component layers separate from ground cast shadows; inspect soft glow or glass edges against both light and dark target backgrounds so old background hues never bake into semi-transparent pixels.
- **Typography**: Never bake text into base renders; typeset English abbreviations, Greek letters, waveplate notation (`λ/2`), or localized names cleanly on a post-render text layer.

## 5. Level of Detail & Export

Follow the system-level mount-density rule in `SKILL.md`. At the component level, hiding independent retaining rings, clamps, posts, or bases must preserve the optic center, active-face normal, and height above the tabletop so beams still reflect or transmit at the exact active plane; retain essential aperture edges wherever a bezel defines the clear aperture; align any drawn base to valid breadboard holes when a breadboard is used.

Export high-resolution transparent PNGs, layered vectors, or 3D scene files per task needs. A rendered PNG can be reused as a visual sprite, but is neither a rotatable 3D mesh nor fully editable at the part level. Cropped cards carrying borders and baked text from a catalog sheet are not clean standalone component assets.

Final audit: consistent camera and lighting across the set, clear apertures unobstructed, active-face orientation unmistakable, transparent edges free of background fringing, unambiguous abbreviations, and anchor points ready to align with new optical paths.
