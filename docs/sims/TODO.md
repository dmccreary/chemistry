# MicroSim TODO

Pending "#### Diagram" specs in chapters that still require actual MicroSim builds. Always address the first item before moving down the list.

No pending MicroSim specs at this time.

## JavaScript Bugs — Blank Screenshots

The following 3 MicroSims render a blank white canvas in the browser (and in headless screenshot capture). The JavaScript has bugs that prevent p5.js from drawing. These need to be debugged and fixed before a useful screenshot can be captured.

After fixing, recapture with:

```bash
~/.local/bin/bk-capture-screenshot docs/sims/arrhenius-equation-explorer 3 622
~/.local/bin/bk-capture-screenshot docs/sims/faraday-law-calculator 3 822
~/.local/bin/bk-capture-screenshot docs/sims/vsepr-geometry-builder 3 640
```

### Arrhenius Equation Explorer (`arrhenius-equation-explorer`)

- **Status:** Blank white canvas
- **Symptom:** `arrhenius-equation-explorer.png` is 100% white pixels
- **Suspect:** `draw()` not executing or rendering to an off-screen element
- **File:** `docs/sims/arrhenius-equation-explorer/arrhenius-equation-explorer.js`

### Electrolysis Stoichiometry Calculator (`faraday-law-calculator`)

- **Status:** Blank white canvas
- **Symptom:** `faraday-law-calculator.png` is 100% white pixels
- **Suspect:** `draw()` not executing or rendering to an off-screen element
- **File:** `docs/sims/faraday-law-calculator/faraday-law-calculator.js`

### VSEPR Molecular Geometry Builder (`vsepr-geometry-builder`)

- **Status:** Nearly blank canvas (98.8% white)
- **Symptom:** `vsepr-geometry-builder.png` shows only faint grey UI chrome, no simulation content
- **Suspect:** 3D WEBGL rendering not initializing, or geometry not drawn in initial state
- **File:** `docs/sims/vsepr-geometry-builder/vsepr-geometry-builder.js`

## Missing Social-Preview Images (found during Zensical migration, 2026-12-01)

The following pages have `image:` frontmatter pointing at a PNG that does not
exist on disk. Not fabricated here — each needs a real screenshot captured
once the sim is built (or, for the MicroSims index, a real site screenshot).
`og:image`/`twitter:image` tags will render but 404 until the file is added.

- `docs/sims/index.md` -> `sims/index-screen-image.png` (site-wide MicroSims
  index screenshot, never captured)
- `docs/sims/salt-hydrolysis-flowchart/index.md` -> stub sim, `quality_score: 0`,
  no `.js`/`.png` yet
- `docs/sims/delta-g-sign-combinations/index.md` -> stub sim, `quality_score: 0`,
  no `.js`/`.png` yet
- `docs/sims/born-haber-cycle/index.md` -> stub sim, `quality_score: 0`,
  no `.js`/`.png` yet
- `docs/sims/q-vs-k-predictor/index.md` -> stub sim, `quality_score: 0`,
  no `.js`/`.png` yet
- `docs/sims/calorimeter-explorer/index.md` -> stub sim, `quality_score: 0`,
  no `.js`/`.png` yet

These 5 stub sims (plus `heterogeneous-catalysis-surface`, which does have a
real `.js`/`.png`) existed on disk but were missing from `mkdocs.yml`'s
`nav:` entirely before this migration — added to nav as part of the fix,
since the pages are real content, not placeholders.
