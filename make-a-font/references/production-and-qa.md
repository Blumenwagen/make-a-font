# Production and QA Reference

Use this reference while reviewing font sources, implementing layout behavior, exporting binaries, or deciding whether a font is ready.

## Separate the layers

Keep these concerns distinct during diagnosis:

1. **Characters:** Abstract Unicode text values.
2. **Glyphs:** Visual forms, including alternates and unencoded support glyphs.
3. **Mappings:** `cmap` entries that connect characters to default glyphs.
4. **Substitution:** GSUB logic that replaces glyph sequences or forms.
5. **Positioning:** GPOS logic for kerning and mark placement.
6. **Outlines:** TrueType `glyf`/`loca` or CFF/CFF2 drawing data.
7. **Metrics and metadata:** Advance widths, vertical metrics, naming, family data, and platform flags.

A visible failure may originate in a different layer than it appears. A missing accent can be a mapping, component, anchor, or shaping problem; a clipped mark can be a vertical-metrics problem rather than an outline problem.

## Inspect important OpenType data

| Data | Purpose | Check |
|---|---|---|
| `cmap` | Unicode-to-glyph mapping | Required code points map once to intended defaults |
| `head` | Global header and units-per-em | UPM, bounds, and revision are sensible |
| `hhea` / `hmtx` | Horizontal global and per-glyph metrics | Advances and sidebearings are present and plausible |
| `vhea` / `vmtx` | Optional vertical metrics | Include and test when vertical layout is supported |
| `OS/2` | Weight, width, classification, ranges, and platform metrics | Values agree with actual family behavior |
| `name` | Family, style, PostScript, and other naming | Names are unique, stable, and correctly linked |
| `GSUB` | Glyph substitutions | Features and language systems behave intentionally |
| `GPOS` | Kerning and positioning | Classes, exceptions, marks, and cursive placement work |
| `fvar` / related variation tables | Variable axes and instances | Axes, ranges, defaults, and instances match the design |
| Hinting tables or CFF zones | Small-size grid fitting | Preserve only valid hinting; test actual target renderers |

Do not treat a present table as proof that its contents are correct.

## Validate source integrity

- Keep glyph names, Unicode values, components, and anchors consistent across masters.
- Close contours and remove unintended overlaps according to the build pipeline's requirements.
- Check contour direction and extrema with the chosen editor/compiler.
- Remove stray points, tiny segments, accidental open paths, and self-intersections.
- Confirm components do not create recursive references.
- Check `.notdef`, `space`, nonbreaking space, and other required spacing glyphs.
- Ensure composites and marks have correct bounds and attachment points.
- Preserve interpolation compatibility for every variable glyph, including support glyphs.

## Validate shaping and language coverage

- Test every declared script and language with representative text.
- Confirm localized substitutions only activate for intended language systems.
- Test base-plus-mark, stacked-mark, and uppercase-mark combinations.
- Test ligatures with features on and off.
- Test kerning with engines that use OpenType layout, not only the editor preview.
- Include mixed punctuation, figures, symbols, and spaces in proofs.
- Verify right-to-left, joining, reordering, or vertical behavior whenever the charset claims it.

Do not claim support for a language solely because its base letters exist. Check required diacritics, punctuation, shaping behavior, and preferred localized forms.

## Validate family behavior

- Use consistent family and style naming across desktop and web exports.
- Verify regular/bold and roman/italic style linking where required.
- Match weight and width metadata to the visual design and instance names.
- Avoid duplicate PostScript names.
- Check that variable-font defaults correspond to the intended regular instance.
- Confirm static instances generated from a variable source match the intended locations.
- Test axis extremes and intermediate values, not only named instances.

## Proof rendering

Inspect at minimum:

- Tiny UI or caption sizes for counters, joins, hinting, and pixel behavior.
- Intended text size for rhythm, color, punctuation, and reading comfort.
- Large display size for curve quality and outline defects.
- Long paragraphs for spacing patterns and vertical rhythm.
- All-caps, mixed case, figures, dates, prices, URLs, and filenames.
- Light-on-dark and dark-on-light rendering when relevant.
- Representative browsers, operating systems, and design apps.

Compare exports rather than assuming editor previews match production renderers.

## Use validators proportionately

When available, use project build checks plus tools such as FontBakery, fontTools/TTX, a shaping engine such as HarfBuzz, and browser specimens. Record tool versions and distinguish:

- Errors that block export or corrupt text.
- Compatibility failures on a named target.
- Design warnings that require human judgment.
- Intentional exceptions with a documented reason.

Do not silence checks without understanding their impact. Rebuild from source after fixes and rerun the relevant proof.

## Completion gate

Call a font ready only when:

- The promised charset and features are present.
- Metrics, spacing, kerning, and marks have been proofed.
- Family names and metadata are stable.
- Static or variable exports build reproducibly.
- Automated checks have no unexplained blockers.
- Representative shaping and rendering targets have been tested.
- The license, copyright, version, and source ownership are documented.

For a work in progress, report exact gaps instead of using a general percentage complete.

## Source

The font structure, shaping, metrics, hinting, and variable-font concepts are adapted from Dan Hollick's [How to make a font](https://www.makingsoftware.com/chapters/how-to-make-a-font). The QA sequence is organized for repeatable agent execution.
