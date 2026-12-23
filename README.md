# optical-schematics

English | [简体中文](README.zh-CN.md)

An Agent Skill for optics and physics experimental illustrations—covering standalone scientific figures, paper and report schematics, 3D tabletop beam-path renders, and optical component asset catalogs.

This repository contains pure Markdown specification files with two 1:1 aligned editions: **English** (`optical-schematics/`) and **Simplified Chinese** (`optical-schematics-zh-CN/`).

## Showcase

**Input: 2D Schematic**

<p align="center">
  <img src="examples/schematic-2d.jpg" alt="Input 2D Schematic" width="320" />
</p>

**Outputs: 3D Renders (Side-by-Side Across Image Models)**

| `Nano Banana 3` | `ChatGPT Images 2.6` |
| :---: | :---: |
| <img src="examples/render-3d-nano-banana3.jpg" alt="Output 3D Render by Nano Banana 3" width="440" /> | <img src="examples/render-3d-chatgpt-images-2.6.jpg" alt="Output 3D Render by ChatGPT Images 2.6" width="440" /> |

*Both 3D figures above were generated from the same vertical 2D schematic using this skill with **Nano Banana 3** (left) and **ChatGPT Images 2.6** (right)—automatically laid flat onto a seamless light studio tabletop, with distinct instrument silhouettes, converging post-lens beams, and 2D vector typography.*

---

## Overview

`optical-schematics` guides an AI agent through a structured illustration workflow using pure Markdown specifications: the agent generates lightweight runtime scripts to lock 3D optical axes and geometry, renders a clean text-free 3D base image via an image generation model, and composites crisp labels and formulas uniformly on a 2D vector overlay layer. Conventional planar schematics default to a clean light gray-white seamless horizontal studio tabletop (without a perforated optical breadboard), backed by built-in optical physics checks and enclosed-instrument visual differentiation rules. The agent pauses to confirm only on critical physical or topological ambiguities, and supports multiple visual modes on demand—including dark tabletop renders, monochrome teaching setups, orthogonal light-sheet and vertical layered imaging, clean 2D state comparisons, and unified optical component catalogs.

---

## Scope & Environment

- **Designed for**: Optics and physics experimental setups, 2D-schematic-to-3D-tabletop redraws, light-sheet and layered imaging diagrams, and optical component catalogs.
- **Not designed for**: Statistical data plots, engineering CAD dimension drawings, circuit schematics, biochemical pathways, pure text flowcharts, or slide-deck creation.
- **Environment requirements**:
  - An AI agent environment supporting the standard Agent Skills format (`SKILL.md` + `references/`);
  - Recommended: both **script execution capability** (allowing the agent to generate Python / SVG scripts at runtime for structural reference drafts and 2D vector overlays) and an **image generation model**;
  - Multimodal image reading enables automatic visual inspection and localized repair loops. In chat-only environments without script execution, the pure prompt specifications still work, though geometric accuracy and typography alignment will be weaker than in the hybrid pipeline.

---

## Tested Models & Known Limitations

- **Tested image models**: **Nano Banana 3** and **ChatGPT Images 2.6**. Base image models differ noticeably in material realism, glow restraint, and edge framing; combining runtime geometric drafts with a 2D vector typography overlay significantly reduces geometric and labeling errors.
- **Known limitations**:
  - True alpha-channel transparent backgrounds depend on native support from the underlying image model or post-processing pipeline;
  - Outputs communicate experimental architecture and physical mechanisms rather than replacing numerical ray-tracing simulations or mechanical CAD drawings;
  - Complex multi-branch setups may still exhibit localized flaws after a single pass—follow the localized-repair-first rule (inpainting or editing the 2D vector layer) rather than regenerating from scratch.

---

## Repository Structure

```text
.
├── examples/
│   ├── schematic-2d.jpg                     # Example 2D schematic input
│   ├── render-3d-nano-banana3.jpg           # Example 3D render output (Nano Banana 3)
│   └── render-3d-chatgpt-images-2.6.jpg     # Example 3D render output (ChatGPT Images 2.6)
├── optical-schematics/                      # English skill (recommended default)
│   ├── SKILL.md                             # Entry routing, hybrid pipeline, red lines, physics checklist & verification
│   └── references/
│       ├── optical-geometry.md              # 3D geometry, tabletop/light-sheet/layered layout, prisms, beam shapes & occlusion checks
│       ├── 3d-style-and-rendering.md        # Materials, lighting, 3-layer glow, text-free base + 2x vector overlay & prompt fields
│       ├── style-presets.md                 # Quick reference of 9 pure-text visual style presets
│       ├── light-tabletop-and-monochrome.md # Light thin-beam multi-channel & monochrome semi-realistic teaching modes
│       ├── principle-and-apparatus.md       # Simple beam paths, photo-to-schematic conversion, sample insets & readout workflows
│       ├── components-and-layout.md         # Clean 2D component drawing, side-by-side state comparisons & layer hierarchy
│       └── optical-component-dictionary.md  # Anti-lookalike rules, 30 component/instrument visual prototypes, anchors & catalog export
└── optical-schematics-zh-CN/                # Simplified Chinese skill (1:1 aligned in structure and rules)
    ├── SKILL.md
    └── references/
```

---

## Installation & Usage

> **Note**: Both the English and Chinese editions share the skill identifier `name: optical-schematics`. **Install only one edition** in a given skills directory to avoid name collisions. If your agent tool requires the folder name to match the `name` field in frontmatter, rename `optical-schematics-zh-CN/` to `optical-schematics/` when installing the Chinese edition.

### 1. Install the Skill

Clone or download this repository, then copy either `optical-schematics/` (English) or `optical-schematics-zh-CN/` (Simplified Chinese) into your tool's skills directory:

- **Project-level examples**: `<your-project>/.agents/skills/`, `<your-project>/.claude/skills/`, or `<your-project>/.codex/skills/` (check your tool's current documentation)
- **Global examples**: Place into your agent tool's global `skills/` directory (check your tool's current documentation)

### 2. Example Prompts

Describe an optical setup in natural language or attach a 2D schematic / sketch to trigger the skill:

- **2D schematic to 3D tabletop render** (defaults to light seamless tabletop with English in-figure labels):
  > Redraw this dual-frequency heterodyne interferometer schematic as a 3D scientific figure.
- **Explicit dark studio look & perforated breadboard**:
  > Draw a 3D beam-path diagram on a satin dark tabletop with a perforated optical breadboard showing a 532 nm pump laser, dichroic mirror, BBO crystal, and dual single-photon detectors.
- **Custom label language override**:
  > Draw a 4-f spatial-filtering relay setup with a circular magnified sample inset, using Chinese labels for all components in the figure.
- **Standalone optical component catalog**:
  > Create transparent-background optical component assets under a unified oblique camera for a microscope objective, PBS cube, quadrant photodiode (QPD), and adjustable iris aperture.

---

## Default Settings & Overrides

| Setting | Default Behavior | How to Override |
| --- | --- | --- |
| Orientation & Framing | Planar schematics laid flat onto one horizontal working plane, landscape 3/4 oblique view, all benchtop hardware grounded level | Explicitly request a vertical structure, upright/inverted microscope, vertical layered view, or portrait/square framing |
| Tabletop & Visual Style | Light gray-white seamless studio tabletop without a perforated optical breadboard | Specify dark tabletop, monochrome simplified, clean 2D mode, or explicitly request a perforated breadboard / lab photo comparison |
| Labels & Conversation Language | English in-figure labels with accurate units and symbols; conversation follows the user's language | Explicitly specify Chinese or another language for in-figure labels |
| Mount Density & Camera Body | Omit redundant bases/frames in dense regions to keep beams clear; scientific cameras preceded by a lens default to a lensless recessed-cavity body | Request full mounts/posts or explicitly specify a camera with an attached lens |
| Confirmation & Repair Strategy | Proceed directly with defaults when visual preferences are omitted, pausing only on physical/topological red lines; fix minor defects locally or on the 2D vector layer | Supply explicit style constraints upfront or request a full redraw |
| Output Size & Background | Full background, raster long edge starting at 2400–3200 px | Specify journal column width / ppi dimensions, or explicitly request transparent PNG / SVG / PDF |

---

## License

Released under an open-source license; see the [LICENSE](LICENSE) file in the repository root for details.
