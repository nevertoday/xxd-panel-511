---
name: xxd-panel-511
description: "XXD Panel 511｜Pop Cutout Doodle: keeps the photograph and redraws its subject and objects as a pop cutout-collage doodle on a warm-white ground. Naive sketches and silhouettes cluster in bold black ink lines and solid fills over irregular polygonal flat-colour cutouts, with strokes grazing edges, colour offcuts and angled text patches showing gaps. Vivid high-key photo hues collide with deep black over dominant warm white, centred under an arched title with paired strokes, subtitle and slanted strip, balanced below by exhibit notes and bottom micro-text, with clear margins and ticket-like type in any language (simplified Chinese when used). Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-511 or asks for a pop cutout doodle or bold-ink collage from a photo."
---

# XXD Panel 511

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The transformed design keeps the photograph above without added words and rebuilds the lower half as a pop cutout-collage doodle on a warm-white ground. Subject and objects become naive simplified sketches and silhouettes in a collage cluster, drawn with bold black ink lines and solid black fills over irregular polygonal flat-colour cutouts, strokes occasionally grazing cut edges, interspersed with pure-colour offcuts and angled text-bearing patches showing ground gaps. Hues follow the photo in high-key vivid chroma, warm white dominant, limited pure colours colliding with deep black in clean strong contrast, bright, playful and upbeat. A central symmetrical axis anchors the cluster, topped by an arched title with paired angled strokes, a subtitle and a slanted colour strip, balanced below by exhibit-caption notes and bottom-edge micro-text; graphics and negative space stay roughly equal below, with clear four-side margins, nothing touching an edge, a hairline bottom margin, a notably larger top margin, and bare empty space. Text uses any language, with Chinese in simplified characters and ticket-like lettering tuned to the photo's mood: a title from an object, action or place, no sentimental musings, and occasional English subtitle or patch accents. Reject a photographic lower half, gradients or shading, lineless art without bold black ink, neat regular boxes, dark or muted palettes, an off-centre axis, missing title arch, paired strokes, slanted strip or bottom notes, edge-touching elements, equal top-and-bottom margins, empty-space ornament, sentimental musings, traditional Chinese characters, and text on the photo.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-511/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-511-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
