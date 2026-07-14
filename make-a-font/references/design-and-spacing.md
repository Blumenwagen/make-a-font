# Design and Spacing Reference

Use this reference while setting metrics, establishing a visual system, deriving glyphs, or correcting spacing.

## Coordinate system and vertical metrics

Choose a units-per-em value that matches the source format and toolchain. Keep every dimension relative to that grid.

- **Baseline:** Anchor normal letter alignment and the vertical origin.
- **Cap height:** Establish with a flat-topped capital such as `H`.
- **X-height:** Establish the apparent lowercase size. A larger x-height often improves small-size legibility but reduces room for ascender/descender distinction.
- **Ascender and descender:** Allow enough room for language coverage and marks, not only the initial Latin set.
- **Overshoot:** Extend round and pointed forms slightly beyond flat alignment zones so they appear equal in height.
- **Accent height:** Reserve vertical room for stacked or tall diacritics without clipping.

Do not confuse design alignment zones with platform line metrics. Resolve `hhea`, OS/2 typo metrics, and OS/2 Windows metrics during production QA.

## Establish visual parameters

Record a compact design model before completing the alphabet:

| Parameter | Decide |
|---|---|
| Proportion | Condensed, normal, wide; relative widths of round, square, and diagonal forms |
| Weight | Primary vertical stem and intended weight range |
| Contrast | Difference between thick and thin strokes |
| Stress | Angle or axis of contrast through curved forms |
| Curves | Roundness, squareness, tension, and transition behavior |
| Terminals | Cut angle, flare, serif, ball, taper, or other ending logic |
| Joins | Relief/notch depth and how strokes merge |
| Apertures | Openness of `c`, `e`, `s`, and related forms |
| Counters | Internal-space size and shape |

Use these values as constraints, not rigid formulas. Change a construction when optical balance requires it, but preserve the underlying family resemblance.

## Apply optical corrections

- Extend round and pointed forms past flat baselines and height lines.
- Thin horizontal strokes relative to vertical strokes when equal measurements look heavier.
- Adjust curved thick and thin zones independently from straight stems.
- Raise visual middles on forms such as `H`, `E`, `B`, and `S` when mathematical centering looks low.
- Make lower bowls or stories slightly larger when equal halves appear top-heavy.
- Open counters and apertures for small sizes, heavy weights, and low-resolution targets.
- Add relief where a bowl or shoulder joins a stem to prevent a dark clot.
- Inspect black shape and white countershape together.

Test optical corrections at intended text sizes. Zoomed-in outline beauty does not guarantee readable type.

## Start with control glyphs

### Uppercase

- Use `O` to establish curve, stress, contrast, round width, and overshoot.
- Use `H` to establish vertical stem weight, straight-side spacing, and crossbar position.
- Use `E` when terminal treatment, arm lengths, and narrower square proportions need early definition.
- Use `A` or `V` to establish diagonal weight, apex/vertex behavior, and diagonal spacing.

Derive by structure, then correct individually:

- Round: `O C G Q S`
- Square: `H E F I L T`
- Diagonal: `A V W X`
- Round plus stem: `D B P R`
- Mixed diagonal and stem: `M N K Y Z`

### Lowercase

- Use `o` to establish lowercase roundness, counter, stress, and overshoot.
- Use `n` to establish stem, shoulder, join, straight-side spacing, and lowercase rhythm.
- Use `a`, `e`, and `g` to settle apertures, double-story construction, eyes, links, and terminals.
- Use `p` or `d` to test how bowls join ascenders or descenders.

Common relationships:

- `o` informs `c e b d p q` and parts of `a g`.
- `n` informs `h m u r`.
- `i` informs `j l` while requiring distinct details.
- Diagonal or exceptional forms such as `k v w x y z s` need deliberate treatment.

Never mirror a glyph and consider it finished. Stroke modulation, joins, terminals, and optical balance often differ by direction.

## Space by edge shape

Advance width equals left sidebearing plus glyph width plus right sidebearing. Set those sidebearings before kerning.

Start with the four spacing controls:

1. Space `H` against itself until its vertical rhythm is even.
2. Space `O` beside `H` and `O` until round-to-straight and round-to-round gaps match optically.
3. Repeat with lowercase `n` and `o`.
4. Use those established edges to seed related glyphs.

Assign each side of a glyph a provisional edge category:

- Straight: `H`, left side of `B`, stems.
- Round: `O`, right side of `D`, bowls.
- Diagonal: `A V W X Y` and related lowercase forms.
- Open or exceptional: `C T F L P r f`, punctuation, and marks.

Copy logic per side rather than per whole glyph. For example, a stem-and-bowl form may use straight-side logic on one side and round-side logic on the other.

## Diagnose spacing before kerning

When a pair looks wrong, ask:

1. Does the glyph look wrong beside several neighbors? Fix its sidebearing.
2. Does an entire edge-shape class look wrong? Fix the class or source metrics.
3. Is the problem limited to one structural collision or gap? Add kerning.
4. Will an outline correction solve both shape and spacing? Fix the outline first.

Group kerning by left and right behavior. Keep classes visually coherent; similar-looking glyphs do not always space alike. Add exceptions sparingly and proof them in words, not only in pair grids.

## Source

This reference is a condensed, workflow-oriented adaptation of Dan Hollick's [How to make a font](https://www.makingsoftware.com/chapters/how-to-make-a-font), supplemented with production guardrails needed to execute the process as a Codex skill.
