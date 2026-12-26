# Notes: kap6, Kapitel VI. Der Pascalsche Satz

PDF pages 77-83, printed pp. 71-77. From "Kapitel VI." below the end of § 30 on PDF 77 (the
first five lines of that page belong to kap5) to the end of § 35 at the foot of PDF 83.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 77 83`); wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/kap6.ptx`. Prose from the OCR checked against the page
  images; every display read on zooms (300-600 dpi, `transcription/entries/kap6/zoom/`),
  including all the primes and subscripts of the series on PDF 80-81 and the stacked signs.
- Pass 3: `./scan validate`: clean, every reference has its target.

Counts: 5 sections (§§ 31-35); 4 Sätze (36-39, `theorem`); 2 proofs (Satz 38, 39);
25 displays (PDF 78: 6, 79: 9, 80: 6, 81: 3, 83: 1), equal to the count made on the
pages; 2 of them numbered, (1) and (2). No figures, no footnotes. No macros added.

## Structural decisions (for the reviewer)

Following kap1/kap4:

- **Sätze** are `theorem`, ids `kap6-satz-N`, printed number in the `Original` comment;
  PreTeXt numbers them Theorem 6.1-6.4. References to them are `xref text="custom"` with
  the printed number. All four statements are italic in the original (with numbers and
  "(Satz 21)" upright); PreTeXt sets them italic.
- **"Beweis."** is `proof` for Satz 38 (PDF 78-79, ends "… erbracht.") and Satz 39 (PDF
  79-81, taken to end at "… vollständig erkannt." on PDF 81). The two following paragraphs
  of § 33 ("In Uebereinstimmung …", "Es werde noch hervorgehoben …") are outside the proof.
  Sätze 36 and 37 are proved in § 34 without a "Beweis" head: plain paragraphs.
- **Numbered displays** (1) `ts = -st` (PDF 80, `kap6-eq-1`) and (2) `S'S'' = S'''`
  (PDF 81, `kap6-eq-2`): `number="yes"`, so PreTeXt prints (6.1), (6.2); the references
  "Formel (1)", "Gleichung (2)" are plain `xref`s.
- **Displays separated by a word on its own line** ("bez." PDF 79, "und" PDF 80) are two
  displays with the word between them, as on the page.
- **Letterspaced** words are `em` (kap1's convention), including "nicht" inside the
  statements of Satz 37 and 39 (turned upright by PreTeXt's italic statement). Spans checked
  on zooms; PDF 77 "ob auch der Pascalsche Satz ohne Hinzuziehung der Congruenzaxiome
  bewiesen werden kann" begins at "ob".
- PDF 82: the italic „Nicht-Pascalsche“ Geometrie and „Nicht-Archimedische“ Geometrie
  are `<em><q>…</q> Geometrie</em>` (the quotes and the noun are italic on the page).
- § 34's heading is printed on two lines, the second "(Nicht-Pascalsche Geometrie.)";
  kept in one `title`, internal period kept, final period dropped.
- Page comments for pp. 72, 73, 74, 75, 76, 77 fall inside paragraphs; p. 75 inside the
  word "Po-tenzen" (PDF 80/81).

## Glyph readings

- PDF 79, 80: "ganze rationale Zahl ⋛ 0": > over two bars over < (600 dpi), written
  `\gtreqqless`. **Convention to add.**
- PDF 79: "Zahlen ≧ 0", "a ≦ (m+1)d" etc.: two bars, `\geqq`, `\leqq` (conventions).
- PDF 79, 80: r₀(≠ 0), T₀(≠ 0): = crossed by an upright stroke, `\neq` (conventions).
- PDF 79: in "ba > mnd²" the exponent is broken in the print; read as 2 (comment in file).
- PDF 79: a speck above the display "(m+n+1)d < a+b+1" and after "ist." on PDF 78; ignored.
- PDF 81: the unknown series is S'' with m'', T''₀, T''₁, T''₂ (double primes, 600 dpi),
  and the given one S''' (triple primes), as printed.
- PDF 83: the expression is italic capital A, `A(p_1, \ldots, p_r)`.

## What may look wrong in the original (kept as printed)

- PDF 79: from "ab − ba ≦ (m+n+1)d²" the text goes, via "(m+n+1)d < a+b+1", to
  "ab − ba < (a+b+1)d" with d, not d²; the page prints d (checked at 300 dpi). The step
  is sound ((m+n+1)d² < (a+b+1)d follows from (m+n+1)d < a+b+1), so not a misprint.
- No misprints found. OCR errors corrected from the image (not printer's): "86/87/88/89"
  for Sätze 36-39, "82" for 32, "$" and "8" for §, "uuch", "cine", "cr-halten",
  "Zuhlensystem", "danı", "I, I, III", "1, U, UI, a. h.", "§ 283" for "§ 28 —".

## References

- In this entry: Sätze 36-39, § 33, equations (1), (2): `xref`s.
- Whole entries: "Kapitel V" (PDF 81) → `kap5`; "Kap. III" (PDF 82) → `kap3`.
- kap1: axioms "III", "V", "I 1—2", "I 3—7" → `kap1-axiom-III`, `-V`, `-I1`, `-I3`
  (text custom), as kap2 does; groups "I, II", "II—IV", "II—V", "IV" stay text.
- kap2: "§ 9" (PDF 81, 83 twice) → `kap2-sec-9`; "§ 12" (PDF 81) → `kap2-sec-12`.
- Not yet transcribed, text with comments: kap3 § 13 (many; "Satz 17 in § 13" as
  `XREF: kap3, § 13, Satz 17`), § 14, § 15, § 17, Satz 21, Fig. 21; kap5 § 22, 23, 24, 26,
  28, 29, Satz 32, Satz 35, Fig. 40. "Formel 12", "Regeln 7—11", "Forderung 6", "Vorschrift
  12", "Gesetz (12)" are rules of § 13, left as text (the § reference carries the comment).

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 31 | Section 6.1 | kap6-sec-31 |
| § 32 | Section 6.2 | kap6-sec-32 |
| § 33 | Section 6.3 | kap6-sec-33 |
| § 34 | Section 6.4 | kap6-sec-34 |
| § 35 | Section 6.5 | kap6-sec-35 |

Other entries citing Satz 36-39 can link to `kap6-satz-N`.

## Conventions to add

- **⋛ with two bars** (> over = over <, PDF 79, 80): `\gtreqqless`.
- Ranges of rule numbers "1—11, 13—16" written with `<mdash/>` (as kap4 did for axiom ranges).
