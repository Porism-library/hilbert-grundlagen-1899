# Notes: kap2, Kapitel II. Die Widerspruchslosigkeit und gegenseitige Unabhängigkeit der Axiome

PDF pages 25-32, printed pp. 19-26. From "Kapitel II." in the lower half of PDF 25 (after
the end of § 8) to the end of § 12 on PDF 32, stopping before "Kapitel III.".

## What was done

- Pass 1: read the eight page images with the OCR (`./scan pagetext 25 32`); wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/kap2.ptx`. Prose from the OCR checked against the page
  images; all mathematics read from the images, with zooms (300 dpi; 600 dpi for the α on
  PDF 28) of every display, the length formulas, the coordinate table, Fig. 15's text
  and the inequality signs on PDF 31.
- Figures cropped with `./scan crop` (assets/kap2-figure-1 = Fig. 14, PDF 27;
  kap2-figure-2 = Fig. 15, PDF 30), checked by viewing the crops; the "Fig. N." label is
  left out, as in kap1.
- Pass 3: `./scan validate`: clean, every reference has its target. (A first run gave
  two PreTeXt ADVICE messages about shortdescriptions over 125 characters; shortened.)

Counts: 4 sections (§§ 9-12); 2 figures; 2 footnotes; 11 displays (PDF 26: 2, 27: 2,
28: 2, 29: 3, 30: 1, 31: 1), matching the count on the pages. No Sätze, axioms or
numbered displays in this chapter.

## Structural decisions (for the reviewer)

- Follows kap1's conventions: `<em>` for letterspaced words ("aller" PDF 27, "erstere"
  and "zweite" PDF 28); references to axioms and Sätze of Kapitel I are `xref`
  `text="custom"` to `kap1-axiom-*` / `kap1-satz-*`; a range links to its first axiom
  ("I 1—2" → I1, "IV 1—5" → IV1, "IV 1—2, 4—5" → IV1 and IV4). Group names ("Axiome II
  der Anordnung", "Congruenzaxiome IV", "Gruppen I, II und IV", "Axiome I—V", the "I, II"
  in "Axiomen I, II, III, IV 1—5, V") are plain text, as in kap1.
- "in Kapitel I" (PDF 25) is an `xref` to `kap1`. "§ 9" (PDF 28, 29, 31, 32) is an `xref`
  to `kap2-sec-9` with the printed text.
- Figures: empty captions (the original prints only "Fig. 14.", "Fig. 15."); PreTeXt
  numbers them Abbildung 2.1, 2.2. Each figure is placed after the paragraph it stands
  beside. German shortdescription and description.
- Footnotes: Dr. *von Schaper* and *G. Veronese* in `em` (italic in print);
  "Grundzüge der Geometrie" is a `pubtitle` (upright in print; standing rule). "Vorlesung
  über Euklidische Geometrie" is a lecture course, left as plain text.
- „Nicht-Euklidischen“ Geometrie (PDF 28) and „Nicht-Archimedische“ Geometrie (PDF 32):
  `<q><em>…</em></q> <em>Geometrie</em>`, as printed (quoted word and the following word
  italic). The line-end hyphen in "Nicht-" is kept: the entry prints "Nicht-Euklidischen"
  and "Nicht-Archimedische" with the hyphen mid-line and in the headings.

## Judgments

- PDF 29: the three radicals √(λ+μ)²+μ²+ν² inside |…| are printed without an overline.
  Read as covering (λ+μ)²+μ²+ν² up to the closing bar (a single-symbol reading gives no
  length). Comment in the file.
- PDF 30: the coordinate table is one display of four rows; the ditto marks („ "  ")
  repeating "mit den Coordinaten" are written as `\text{”}`, spaced roughly as printed.
- PDF 27: the display √(a²+b²) = a√(1+(b/a)²) is set in the narrowed column beside
  Fig. 14; transcribed as an ordinary display.

## Looks wrong in the original (kept as printed)

- PDF 28: "zwischen D uud D'" — a turned n, confirmed on a zoom. Kept "uud".
- PDF 29: the length √((x₁−x₂+y₁−y₂)² + (y₁−y₂)² + (z₁−z₂)²) is Hilbert's deliberate
  metric (survey says so too), not a misprint.

## Scan defects read at their sensible reading (no change of meaning)

- e printed without its bar, looking like c: PDF 27 "dic Zahl", "Bcreiche",
  "Betrachtungswcise", "cine", "dcr"; PDF 30 "Strccke", "diescr", "crfüllt", "dic",
  "Strccken", "bcsitzen", "Ausnahmc", "cine", "vorgchen", "bedcuten", "Operationcn",
  "ebcnso"; PDF 31 "dic", "cine", "Bcreich" etc.: read as e.
- PDF 26: a small speck above "Gerade" in "als eine Gerade;": ignored.

## Glyph readings

- α vs a: PDF 28 "in der nämlichen Ebene α" is α (fish tail, 600 dpi); "Geraden a",
  "schnitte sie a", "auf a" are a. PDF 29 "Gerade a" is a.
- Congruence ≡ (three bars) in both displays of PDF 28.
- PDF 31: ">" and "<" without bars in "a > b oder a < b", "Zahl > 0", "n < t", "beide > 0".
- PDF 29: λ, μ, ν (Greek); "t₂ (< t₁), t₃ (< t₂)" plain <.
- Ω (`\Omega`) and ω (`\omega`) per the conventions; √(1+ω²) has a vinculum.
- "(0, 0) mit O": the point is the italic capital O; the "0" in "grösser als 0" is a digit.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 9 | Section 2.1 | kap2-sec-9 |
| § 10 | Section 2.2 | kap2-sec-10 |
| § 11 | Section 2.3 | kap2-sec-11 |
| § 12 | Section 2.4 | kap2-sec-12 |

Fig. 14 → Abbildung 2.1 (`kap2-fig-14`), Fig. 15 → Abbildung 2.2 (`kap2-fig-15`).
Inhalt's "§ 9" … "§ 12" XREF comments can link to these ids.

## Conventions to add

- Ditto marks in a display (a table of rows repeating words): `\text{”}`.
- References to a whole chapter in prose ("in Kapitel I"): `xref` to the chapter id with
  `text="custom"` and the printed words.

## Other remarks

- No macros added; `source/main.ptx` unchanged.
