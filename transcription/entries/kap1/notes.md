# Notes: kap1, Kapitel I. Die fünf Axiomgruppen

PDF pages 10-25, printed pp. [4]-19. From the chapter heading on PDF 10 to the end of
§ 8 on PDF 25, stopping before "Kapitel II." on the same page.

## What was done

- Pass 1: read every page image with the OCR (`./scan pagetext 10 25`), wrote
  `manifest.md` (divisions, axioms, Sätze, definitions, displays, figures).
- Pass 2: wrote `source/entries/kap1.ptx`. Prose from the OCR checked against the page
  images, with zooms of every paragraph that held mathematics or italics. All mathematics
  read from the images; primes, angle signs and subscripts on zooms (300 dpi, 600 dpi for
  the subscripts of axiom V).
- 13 figures cropped by hand with `./scan crop` (assets/kap1-figure-1 ... -13), each
  checked by viewing the PDF crop; the printed "Fig. N." label left out of the crop.
- Pass 3: `./scan validate`: clean, every reference has its target.

Counts: 8 sections; 18 axioms (I 1-7, II 1-5, III, IV 1-6, V); 20 Sätze; 5
definitions; 4 proofs; 13 figures; 1 footnote; 18 displays (PDF 16: 2, 18: 4, 19: 2,
20: 1, 21: 5, 22: 3, 25: 1), matching the count made on the pages.

## Structural decisions (for the reviewer)

- **Axioms** are `axiom` blocks titled with the printed label ("I 1", "II 5", "III",
  "V"), per the standing rule that a statement set like a theorem is marked up as the
  block. PreTeXt therefore prints "Axiom 1.n (I 1)" and the axioms share the chapter's
  block counter with the Sätze and definitions; so Satz 1 prints as Satz 1.8, etc. The
  printed numbers are in the `Original` comments. References to axioms are
  `xref text="custom"` with the printed label; a range ("I 1—7") links to its first axiom.
- **Sätze** are `theorem` (PreTeXt de: "Satz"). Names of Satz 10, 11, 16 are `title`s.
  Statements of Satz 1-11 and 13-14, 16-20 are upright in the original; PreTeXt sets all
  statements italic (typography).
- **"Erklärung."** paragraphs stay paragraphs, the label as `<em>Erklärung.</em>`
  (scans.md: a spaced run-in head that is not a block's name). **"Definition."** is a
  `definition` block. The definition of Streckenzug/Polygon (PDF 14) includes the
  following paragraph defining "einfach" (judgment: it continues the definition).
- **"Beweis."** is `proof`. Satz 15's proof is headed "Beweis:" with a colon (PDF 22);
  PreTeXt prints "Beweis.". Satz 8's argument ("In der That ...", PDF 16) has no head and
  stays plain paragraphs.
- **Figures** are placed after the block or paragraph they are set beside or inside
  (Fig. 4, 8, 13 interrupt a statement; Fig. 9, 12 a proof; Fig. 10, 11 sit between
  statement and proof). Captions are empty: the original prints only "Fig. N.";
  PreTeXt's "Abbildung 1.N" matches Fig. N for N = 1-13. Descriptions are in German.
- **Footnote on the § 3 title** (PDF 12): PreTeXt allows none in a title; it hangs on
  the first words of the section, "Die Axiome dieser Gruppe".
- The list of the five axiom groups (PDF 10) is a narrow `dl` with the printed labels
  "I 1—7." etc. as titles (not links).
- "Axiomgruppen I und II", "III—IV", "I—II" (PDF 24, 25) name groups, not single axioms:
  left as plain text.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 1 | Section 1.1 | kap1-sec-1 |
| § 2 | Section 1.2 | kap1-sec-2 |
| § 3 | Section 1.3 | kap1-sec-3 |
| § 4 | Section 1.4 | kap1-sec-4 |
| § 5 | Section 1.5 | kap1-sec-5 |
| § 6 | Section 1.6 | kap1-sec-6 |
| § 7 | Section 1.7 | kap1-sec-7 |
| § 8 | Section 1.8 | kap1-sec-8 |

Other entries that cite "§ n" for n = 1-8, or an axiom or Satz of this chapter, can link
to `kap1-sec-n`, `kap1-axiom-<label without space>` (kap1-axiom-IV6, kap1-axiom-III,
kap1-axiom-V), `kap1-satz-n`.

## Conventions to add

- Letterspaced (gesperrt) emphasis is marked `<em>`, like italic; this includes the
  quoted relation words („liegt auf“, „zwischen“) and the run-in "Erklärung.".
- Axiom statements: `axiom` with `title` = printed label ("IV 6"); id
  `kapN-axiom-IV6`. Sätze: `kapN-satz-<printed number>`. §§: `kapN-sec-<§ number>`.
- References to Sätze and axioms: the word outside, the printed number as the link text
  (`Satz <xref ref="kap1-satz-10" text="custom">10</xref>`,
  `des Satzes <xref ... text="custom">5</xref>`), so German inflection is kept.
- Ranges of axioms ("II 1—4") use `<mdash/>` and link to the first axiom of the range.
- Page comments for unfoliated pages use brackets: `<!-- page [4] (PDF 10) -->`.

## Scan defects read at their sensible reading (no change of meaning)

- PDF 15: in many words the scan shows e where c belongs ("einfaehe", "Eeken",
  "sämtlieh", "nieht", "Streekenzuge", "Besehaffenheit", "solehe", "Bezeiehnungen",
  "wiehtigsten", "Ausdruek", "lediglieh", "räumliehen", "vereinfaeht", "erleiehtert",
  "erhebliehem", "erhebliehe Sehwierigkeit"), confirmed at 600 dpi to be in the image,
  not only the OCR. Other c's on the page are normal; it looks like a glyph substitution
  in the scan's compression rather than the printer's. Transcribed with c; comment in
  the file. A reviewer may wish to confirm this reading.
- PDF 14, 16, 25: e printed without its bar, looking like c ("verbindct", "cinander",
  "Dic", "Strccke", "werdcn", "würdcn", "diescr", "dic", "Geometric", "cntweder",
  "Strcckencongruenz", "gleichc"): read as e; comments in the file.
- PDF 21: "Winkels" at a line end has its final s set low, like a subscript: typography.
- PDF 25: a speck between A and A₁ in the display "A A₁, A₁A₂, ...": read as AA₁.

## Kept as printed (look odd, checked on zooms)

- PDF 14: "CD, .. KL" (two dots, no comma before KL), in the Streckenzug definition.
- PDF 24: "(A, B, C ...)" without a comma after C, in Satz 18 (the other figure tuples
  have "C, ...").
- PDF 25: axiom V ends "in der Reihe der Punkte A₂, A₃, A₄, ... stets einen solchen
  Punkt Aₙ" (the series is printed beginning with A₂), checked at 600 dpi.

## Glyph readings

- α vs a: settled on zooms by the conventions' rule (fish-tail α); e.g. IV 4 "auf α'
  gegeben" (PDF 17) is α', checked at 600 dpi.
- Angle sign: `\sphericalangle` (conventions). Congruence `\equiv` throughout; equality
  `=` in I 1-I 3 (PDF 11); not-equal with vertical stroke `\neq` (PDF 11).
- The vertex O in Figs. 6, 11 and in OAB etc. (PDF 21-22) is the italic capital O.

## Other remarks

- `source/main.ptx` still says "printed pages 6-7" in the comment before this entry's
  include; the entry is pp. 4-19. I may change only the macros there, so I left it.
- No macros added.
