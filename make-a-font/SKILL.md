---
name: make-a-font
description: Design, build, review, and production-plan digital typefaces and font files. Use when Codex needs to turn handwriting, lettering, sketches, SVG outlines, or a visual brief into a font; define type metrics and a glyph system; draw or derive a character set; improve sidebearings, spacing, kerning, ligatures, diacritics, or OpenType behavior; plan static or variable families; audit .glyphs, .glyphspackage, .ufo, .designspace, .ttf, .otf, or .woff2 files; or prepare a font for export and cross-platform testing.
---

# Make a Font

Turn a type idea or partial alphabet into a coherent, testable font system. Treat drawing, spacing, shaping, metadata, export, and validation as one production workflow.

## Route the request

Choose the smallest path that satisfies the user:

- **Concept or plan:** Produce a type brief, control-glyph plan, metrics proposal, charset, tool choice, milestones, and QA plan.
- **Lettering or image to font:** Inspect the source, identify reusable shapes and missing decisions, normalize the artwork, then build the glyph system.
- **Existing source edit:** Preserve the source format and project conventions. Inspect masters, metrics, components, features, and exports before changing anything.
- **Compiled font audit:** Inspect naming, tables, mappings, metrics, shaping, rendering, and target-platform behavior. Report evidence before proposing fixes.
- **Spacing or kerning pass:** Fix sidebearings and rhythm first; add kerning only for pairs that remain optically wrong.
- **Variable family:** Define useful axes and masters, then enforce interpolation compatibility before creating instances.

Do not imply that a concept sketch is a production font. State whether the deliverable is a brief, drawing source, editable font source, proof, or compiled binary.

## Establish the brief

Inspect all supplied references before drawing. Determine or reasonably assume:

1. Intended use: text, display, UI, editorial, brand, code, or handwriting facsimile.
2. Required scripts, languages, symbols, figures, punctuation, and OpenType features.
3. Family scope: one static style, multiple styles, or variable axes.
4. Desired personality, references, and constraints on legibility or brand fidelity.
5. Required source and export formats, target applications, and licensing/ownership constraints.

Ask only for information that changes the work materially. If the request is exploratory, start with a basic Latin proof set and label the charset as provisional.

## Build the design system

Read [design-and-spacing.md](references/design-and-spacing.md) before designing glyphs, setting metrics, or spacing.

1. Set the units-per-em, baseline, cap height, x-height, ascender, descender, and overshoot zones.
2. Define stem weights, contrast, stress, width logic, curve character, terminals, joins, and corner behavior.
3. Draw control glyphs before completing the alphabet:
   - Uppercase: `O`, then `H` or `E`; add `A` or `V` for diagonals.
   - Lowercase: `o`, `n`, `a`, `e`, and `g`; add `p` or `d` for stem-and-bowl joins.
4. Test those glyphs at intended sizes and in words. Revise the system before propagating it.
5. Derive related glyphs by structural groups, but optically correct each result. Reuse components only when shared construction will remain intentional.
6. Add punctuation, figures, symbols, diacritics, and language coverage from an explicit charset rather than memory.

Favor optical consistency over mathematical sameness. Curves and pointed forms usually need overshoot; horizontal and curved strokes often need weight corrections; open forms often need different widths from closed forms.

## Space before kerning

Treat sidebearings as the default spacing system and kerning as the exception system.

1. Establish uppercase rhythm with `H` and `O`; establish lowercase rhythm with `n` and `o`.
2. Transfer left and right spacing logic by edge shape: straight, round, diagonal, or exceptional.
3. Proof every new glyph between known control shapes and inside words.
4. Correct systematic problems in sidebearings. Do not hide them with many pair exceptions.
5. Create side-specific kerning classes for shapes that truly behave alike.
6. Add exceptions only for pairs that still produce collisions or conspicuous gaps.
7. Reproof after every major outline or metrics change.

Use [proof-strings.md](references/proof-strings.md) for compact test material. Adapt it to the font's scripts and languages.

## Add mappings and behavior

Keep characters, glyphs, and encoded code points distinct.

- Map supported Unicode characters explicitly; include `.notdef`, spacing characters, punctuation, and required marks.
- Build accented glyphs from components and anchors when the source format supports them; inspect every composite.
- Add GSUB substitutions only for intentional behavior such as standard ligatures, localized forms, or stylistic alternates.
- Add GPOS positioning for kerning, marks, and other placement behavior.
- Test shaping as sequences and language runs, not only as isolated glyphs.
- Avoid decorative ligatures or contextual behavior that changes text unexpectedly.

## Handle families and variable fonts

Define each axis by a user need, not by the availability of interpolation.

1. Choose axis ranges and meaningful defaults.
2. Place masters where the design changes need explicit control.
3. Keep corresponding glyphs compatible in contour count, point order, contour direction, components, and anchors.
4. Check intermediate instances for collapsing counters, uneven weights, distorted curves, spacing drift, and kerning discontinuities.
5. Correct non-linear transitions with intermediate masters or source-format mechanisms rather than accepting broken interpolation.
6. Test named instances as well as arbitrary axis values.

## Produce with available tools

Use the user's existing editor or repository conventions when present. Otherwise, inspect available tools and select a font editor or build chain that can preserve editable sources and export the required formats.

- Keep source files, generated binaries, specimens, and QA reports separate.
- Preserve originals when normalizing imported SVG or raster-derived outlines.
- Prefer repeatable build commands when the project already uses them.
- Do not hand-edit compiled font binaries.
- Do not invent successful exports or validation results. If the required editor or compiler is unavailable, deliver the source-ready plan and exact remaining steps.

## Validate the result

Read [production-and-qa.md](references/production-and-qa.md) before exporting, auditing, or declaring a font complete.

Run validation in this order:

1. Source integrity and outline checks.
2. Charset, Unicode, components, anchors, and feature compilation.
3. Spacing, kerning, and shaping proofs.
4. Family naming, style linking, variable axes, and metadata.
5. Export/build checks.
6. Rendering in representative browsers, operating systems, and design applications.
7. Small-size, large-size, long-text, and edge-case proofs.

Report what was tested, with which tool and target, and what remains unverified.

## Deliver clearly

Provide the artifacts the task warrants and summarize:

- Design intent and key metrics.
- Charset and feature coverage.
- Source and export formats.
- Important spacing, kerning, and interpolation decisions.
- Validation performed and outstanding risks.
- Next highest-value glyphs or tests if the font is incomplete.

Keep critique actionable: identify the affected glyphs or pairs, explain the visible problem, name the likely system-level cause, and suggest the smallest correction.

## References

- [Design and spacing](references/design-and-spacing.md): metrics, optical corrections, control glyphs, derivation groups, and spacing logic.
- [Production and QA](references/production-and-qa.md): font tables, shaping, export, interoperability, and completion checks.
- [Proof strings](references/proof-strings.md): reusable strings for rhythm, kerning, figures, punctuation, and features.
