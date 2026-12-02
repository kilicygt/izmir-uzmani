---
name: mg-styles-15
description: Prompt library of 15 proven motion-design styles (flat vector, line art, isometric 2.5D, 3D render look, frame-by-frame line boil, collage/cut-out, liquid, shape morph, Bauhaus, 80s synthwave/VHS, aurora glass, variety captions 9:16, sticker explainer, pixel art, cyberpunk HUD), each with signature features, key techniques and a jury rubric. Use when picking or matching a visual style for a short animated film, when the person names one of these styles, or to review a film against a style's signature.
---

# mg-styles-15

Source: github.com/Vincentwei1021/mg-styles-15 (MIT). Watch the films: https://vincentwei1021.github.io/mg-styles-15/

## What is here
- `styles-overview.md` - the 15 styles and the prompt file for each.
- `prompts/*.md` - one full production prompt per style: output spec, suggested technical route, creative seed (beats, palette, type, sound) and the **signature features + key techniques** the result is judged against.
- `template.md` - how to write a prompt for a new style (common part + four style-specific sections).
- `rubric.md` - the review rubric used to score films (use it for self-review after a render).
- `harness/render.mjs` - deterministic HTML-to-MP4 renderer: page defines `window.renderAt(t)` and `window.__ready`; headless Chrome captures each frame, ffmpeg muxes. Needs `puppeteer-core` and Chrome at `/opt/pw-browsers/chromium` (pass the executable path).

## How to use
1. Pick the style that fits the brief (read `styles-overview.md`, then the style's prompt).
2. Keep the style's **Signature features and key techniques** section as hard requirements; adapt the creative seed (copy, brand, beats, palette) to the person's subject.
3. Build with HyperFrames or Remotion (preferred in this repo) or with `harness/render.mjs`.
4. Review the render against `rubric.md` and the style's signature list; revise.
