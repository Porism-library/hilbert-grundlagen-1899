# Notes: kap5, Kapitel V. Der Desarguessche Satz (printed pp. 49–71, PDF 55–77)

## What was done

- Pass 1: read every page image of PDF 55–77 beside the OCR (`./scan pagetext`); manifest in
  `manifest.md`. The entry starts at "Kapitel V." in the lower half of PDF 55 and ends with the
  paragraph at the top of PDF 77 ("… sowie das Parallelenaxiom erfüllt sind."), before
  "Kapitel VI.".
- Pass 2: `source/entries/kap5.ptx`. Prose from the OCR, read against the page images; every
  display and every formula-dense paragraph read on zooms (300–600 dpi). The OCR reads c as e
  throughout PDF 59 ("natürliehe", "eongruent"); all taken from the image.
- Figures: 13 crops, `assets/kap5-figure-1` … `-13` (boxes in the manifest). Not redrawn.
- Pass 3: `./scan validate` is clean; every reference has its target.

Counts in the file: 9 sections (§§ 22–30), 4 theorems (Sätze 32–35), 2 proofs, 1 definition,
67 displays (per page: 56: 2, 58: 1, 60: 2, 62: 4, 63: 3, 64: 1, 65: 4, 66: 8, 67: 5, 68: 9,
70: 1, 71: 4, 72: 7, 73: 4, 74: 5, 75: 7; pages 55, 57, 59, 61, 69, 76, 77: none),
4 numbered equation rows ((1)–(4)), 12 figures and 1 bare image, 1 footnote, 23 page comments.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 22 | Section 5.1 | kap5-sec-22 |
| § 23 | Section 5.2 | kap5-sec-23 |
| § 24 | Section 5.3 | kap5-sec-24 |
| § 25 | Section 5.4 | kap5-sec-25 |
| § 26 | Section 5.5 | kap5-sec-26 |
| § 27 | Section 5.6 | kap5-sec-27 |
| § 28 | Section 5.7 | kap5-sec-28 |
| § 29 | Section 5.8 | kap5-sec-29 |
| § 30 | Section 5.9 | kap5-sec-30 |

Every reference to them inside the entry is an `xref` with `text="custom"` and the printed
"§ n". Other entries cite them (kap6 PDF 77: "in § 23", "nach § 22"; the Inhalt) and can link
to these ids. Sätze 32–35 are `kap5-satz-32` … `kap5-satz-35` (PreTeXt numbers them 5.1–5.4);
Figs. 36–47 are `kap5-fig-36` … `kap5-fig-47`.

## References to other entries (XREF comments, for the linking script)

All point into kap3, not yet transcribed: § 15 (PDF 56, 62), § 17 (PDF 56, twice), § 13
(PDF 56, 63, 72, 73, 74, 76; with the rule numbers 1–16, 1–6, 7–11, 13–16, 1–11, 13–16),
Satz 23 (PDF 57, "dem Satze 23 in der Lehre von den Proportionen"). § 9, § 12 (kap2), Kapitel
I, II, III, IV and the axioms of kap1 are direct `xref`s. Groups of axioms ("Gruppen II—V",
"Axiome II", "I, II, III") are left as plain text, as kap2 does; "III" alone is linked to
`kap1-axiom-III`, as in kap2.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 73: "grösser als die Strecke b = OA" — OB is meant (the survey noted it too).
- PDF 65: "bc = OB' und bc = OC'" — bc twice.
- PDF 72: the second "ex + ny + nec = 0" (after "vorhin gefundene Gestalt") has x without the
  prime of the first one.
- PDF 60: "die Punkte A', B' C'" — no comma after B'.
- PDF 67: "schraffirten" and "schraffierten" on the same page; both kept.

## Faint or broken marks, read at their sensible reading (comment in the file)

- PDF 67: "cinem" (e without its bar) read "einem"; likewise "scin" read "sein" (top line).
- PDF 71: "P und I'" — a broken P' read P'.
- PDF 67, caption of Fig. 44: a stray mark between "+" and "ac", not transcribed.
- PDF 65, "(ab)c = OD'" and PDF 68, "ac = OA'": a speck under the c; ignored.
- PDF 68: the H of GH, HJ, H'J' is broken (looks like II); read H.

## Judgments for the reviewer

1. **Unnumbered figure (PDF 56).** The drawing in the middle of Satz 32's statement has no
   number and no caption. It is a bare `image` (with description) placed after the theorem,
   not a `figure`, so that it gets no number the book does not print and does not shift the
   numbering of Figs. 36–47. The job asked for a `figure` with the original's caption; if the
   book wants every drawing in a `figure`, wrap it in one with an empty caption.
2. **Formula captions.** Figs. 41–45 print a formula under the drawing, above "Fig. N.". It is
   the figure's `caption` (`<m>a+b = b+a</m>` etc.) and is not in the crop. Figs. 36–40, 46, 47
   have empty captions.
3. **Figure placement.** Figures follow the paragraph in which the original sets them (often
   mid-sentence); each has a comment giving the words it stands between. Figs. 36–38 are inside
   the proof of Satz 33, Figs. 46–47 inside the proof of Satz 34.
4. **Equation numbers.** (1)–(3) (PDF 74) and (4) (PDF 75) are the first numbered displays of the
   chapter, so they are `number="yes"` rows (PreTeXt shows (5.1)–(5.4)); the references
   "(1)", "(2)", "(3)", "(4)" are plain `xref`s. The "(i = 1, 2, 3)" lines are unnumbered rows.
5. **Definition (PDF 70).** "Definition." (letterspaced run-in) is a `definition` block. In the
   original the next sentence, "Auf Grund der neuen Streckenrechnung … zu der folgenden
   Thatsache:", runs on in the same paragraph; I set it as its own paragraph after the
   definition, since it introduces Satz 34 and is not part of the definition.
6. **End of the proof of Satz 34 (PDF 72).** The proof is taken to end with "… Gestalt
   ex + ny + nec = 0 bringen."; the remark "Es sei noch ausdrücklich bemerkt …" and "Wir werden
   in § 30 …" are paragraphs of the section after it. The page has no mark for the end.
7. **Satz 32** is upright in the original; Sätze 33–35 italic. All are plain `theorem`s (PreTeXt
   sets its own style), as in kap1. "(Desarguesscher Satz.)" is the title. Letterspaced words
   inside the italic statements ("Satz 32", "nicht", "linksseitig") are `em`.
8. **Ditto marks** in the tables of parallels (PDF 66, 68) are written `\text{”}`, as kap2 does
   for its ditto marks; the tables are aligned with `\amp`, roughly as printed.
9. **Stacked signs (PDF 75).** "x₁ ≶ x₂ ≶ x₃" (< over >, no bar) is `\lessgtr`; the following
   chains (< , two bars, >) are `\lesseqqgtr`, as the conventions say.
10. **|√(1+3b²)|, ½|√7|, 3/2 > ½|√7| (PDF 58).** The radical has its vinculum over the whole
    radicand; the vertical bars stand outside it, as printed.
11. **"Kapitel II § 9" (PDF 57)** is two `xref`s (to kap2 and to kap2-sec-9).
12. **The footnote (PDF 66)** hangs on "Figur 44" ("Figur 44¹)"); the figure numbers inside it
    are `xref`s to Figs. 44, 45, 47.

## Conventions to add

- Ditto marks in tables: `\text{”}` (already kap2's practice).
- A drawing printed with no number and no caption: a bare `image`, not a `figure` (see
  judgment 1) — for the reviewers to settle for the book (kap3 has one too, PDF 39).
- A formula printed under a drawing above "Fig. N." is the figure's caption.

## Nothing unreadable.
