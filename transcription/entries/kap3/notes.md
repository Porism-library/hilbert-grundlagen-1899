# Notes: kap3, Kapitel III. Die Lehre von den Proportionen

PDF pages 32-45, printed pp. 26-39. From "Kapitel III." in the lower half of PDF 32 (after
the end of § 12) to the end of § 17 at the foot of PDF 45 (lower quarter blank).

## What was done

- Pass 1: read the 14 page images with the OCR (`./scan pagetext 32 45`); wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/kap3.ptx`. Prose from the OCR checked against the page
  images; all mathematics read from the images, with zooms (300 dpi; 600 dpi for the
  subscripts on PDF 42 and for "c = AB" on PDF 35) of every display block, the
  λ/μ/ν congruences, the starred congruences, the subscript lists and the fractions on
  PDF 45.
- 13 figures cropped with `./scan crop` and each crop checked by viewing it (several
  recropped to take in labels at the edges or leave out the neighbouring text line).
  "Fig. N." labels left out of the crops, as in kap1/kap2.
- Pass 3: `./scan validate`: clean, every reference has its target. (First run: one
  warning for a typed ’ in "in’s"; replaced by the keyboard apostrophe.)
- No macros added; `source/main.ptx` unchanged.

Counts: 5 sections (§§ 13-17); 3 theorems (Satz 21-23), 1 definition, 1 proof;
17 list items (properties 1-17); 12 numbered figures + 1 unnumbered image; 1 footnote;
12 hand-tagged display lines ((1)-(6), (1*)-(6*)).

Displays per page (printed / in file): PDF 32: 3/3; 33: 8/13 (the printed table of
laws 7-12 is one display, transcribed as six, one per list item); 34: 0; 35: 5/5;
36: 4/4; 37: 6/6; 38: 8/8; 39: 6/6; 40: 2/2; 41: 3/3; 42: 6/6; 43: 3/3; 44: 3/3; 45: 0
(the fractions on PDF 45 are inline in the text lines).

## Structural decisions (for the reviewer)

- **Properties 1-17 of § 13** (PDF 32-33): numbered paragraphs in three groups under
  letterspaced headings ("Sätze der Verknüpfung (1—12):", "Sätze der Anordnung
  (13—16).", "Archimedischer Satz (17)."). Transcribed as `dl width="narrow"` lists with
  titles "1." … "17." (ids `kap3-regel-1` … `-17`), the group headings as paragraphs with
  `em`, and the sentence "Wenn a, b, c beliebige Zahlen sind, …" between 6 and 7 as its
  own paragraph. A `dl` keeps the printed numbers, which a restarting `ol` cannot.
  Laws 7-12 are printed as one aligned table; each is now a display in its own item.
  References "Eigenschaften 1—17", "1—16" link to item 1; "Forderung 17" to item 17.
- **Numbered displays** (1)-(6) (PDF 36-37) and (1*)-(6*) (PDF 37-38): hand-labelled with
  `\tag{…}` in each `mrow`, since the numbering restarts within the argument (as the
  standing rule says for articles that restart). The number is printed at the left in
  the original; PreTeXt sets it at the right. References "(3)", "(1*)" etc. are `xref`
  `text="custom"`. **Render risk:** `\tag` inside `mrow`s of an unnumbered `md`; please
  check in the PDF build that LaTeX accepts it (no "Multiple \tag" error).
- **Satz 21**: title "Pascalscher Satz"; the footnote mark 1) stands after "Satz 21" in
  the heading (PDF 34); PreTeXt allows no footnote in a title, so the footnote hangs after
  the first words "Es seien" of the statement. *F. Schur* in `em`; "Math. Ann." is a
  `pubtitle`.
- **Proof of Satz 21** is not headed "Beweis" in the original: plain paragraphs after the
  theorem (from "Um den Beweis für diesen Satz zu erbringen" to "wie es der Pascalsche
  Satz verlangt" and the closing remark). Satz 22's "Beweis." is a `proof`.
- **Satz 22's statement** is printed upright, Satz 21's and Satz 23's italic; PreTeXt
  sets all statements in its own style.
- **Erklärung** (PDF 41) is a run-in `em` word in a paragraph, as in kap1; **Definition**
  (PDF 41) a `definition` block, as in kap1.
- **Two-column displays** (PDF 35 "βc ≡ AD | αc ≡ AC …", PDF 42 the four proportions):
  two `mrow`s, each "left \amp \quad\Big|\quad right", so the vertical rule lines up. In
  print both columns are left-aligned; here the left column is right-aligned (typography).
- **The list of segment pieces** a_b, … / bez. / a'_b, … (PDF 42), printed on three
  centred lines, is one display of three `mrow`s, the middle one `\text{bez.}`.
- **Figures**: empty captions where only "Fig. N." is printed. Figs. 22, 23, 24 print a
  formula under the drawing (ab = ba; a(bc) = (ab)c; a(b + c) = ab + ac): it is the
  caption, in `m`, and left out of the crop. The unnumbered drawing of c = a + b (PDF 39)
  is a bare `image` (`kap3-fig-summe`), not a `figure`, so it gets no number the original
  does not print; its formula stays inside the crop. Fig. 20 stands inside a sentence at
  the foot of PDF 37: placed after that paragraph. Figs. 25 and 26 are inside the proof
  of Satz 22, after the paragraph each stands beside. German descriptions.
  Crops `kap3-figure-K`, K in page order: 1=Fig. 16, 2=17, 3=18, 4=19, 5=20,
  6=unnumbered, 7=21, 8=22, 9=23, 10=24, 11=25, 12=26, 13=27.
- **References**: "§ 12" (PDF 34) → `kap2-sec-12`; "Kap. II § 9" (PDF 45) → `kap2` and
  `kap2-sec-9`; "Kapitel VI" → `kap6`, with "§ 32<!-- XREF: kap6, § 32 -->" and "§ 33" as
  XREF comments (kap6 not transcribed yet); "I 1—2" → `kap1-axiom-I1`, "IV 1—3" →
  `kap1-axiom-IV1` (as kap2 links ranges); "Kapitel III" (own chapter, PDF 34, 44) →
  `kap3`; "§ 13" (PDF 43) → `kap3-sec-13`; "Satz 21", "Satz(e) 22" → the theorems;
  "Figur 22/23/24" → the figures. Group names ("Axiome I—II, IV", "II—IV", "Axiome I—V")
  stay plain text, as in kap1/kap2.
- Letterspaced words as `em` (kap1's convention): "Sätze der Verknüpfung", "Addition",
  "Multiplikation", "Sätze der Anordnung", "Archimedischer Satz" (PDF 32-33); "ebenen",
  "in der Ebene und unabhängig vom Archimedischen Axiom" (italic and letterspaced,
  PDF 34); "associative", "commutative" (PDF 39, 40), "distributive" (PDF 41); "ideale",
  "irrationale", "sämtliche" (PDF 45). Italic: complexes Zahlensystem, Zahlensystem,
  Archimedisches, Nicht-Archimedisches (PDF 33-34), Summe, Produkt (39), Quotient,
  Euklids, Proportion, ähnlich (41), negative, positiven (43), Coordinaten (44).
  "Euklids" on PDF 34 is roman (zoomed), on PDF 41 italic: followed.
- Segment "1" and point/number "0", "1", "½" etc. are written in `m`, as kap2 did for
  "Strecke 1". "Strecke 01", "Strecke 0½", "Strecke 0 1/2ⁿ" (PDF 45) are written
  `01`, `0\tfrac{1}{2}`, `0\frac{1}{2^n}`.

## Judgments

- PDF 42: the subscripts in the first column of the proportions (a_b : r = a'_b : r',
  a_c : r = a'_c : r') are blurred even at 600 dpi; read b and c, as in the list a_b, a_c
  printed just above and as the argument requires. Comment in the file.
- PDF 35: "c = AB" is = (two bars, 600 dpi), not ≡, though the section still uses ≡ for
  congruence: kept as printed. Likewise "n* = AB'" (PDF 37), a naming, is =.
- PDF 36: in the list "…, BC', CA', …" a speck under the prime of BC'; read "BC',".
- PDF 38: a small dot after the full stop of (2*) "∢OD'C." is a speck; ignored (comment).
- Greek vs Latin: α in "Basiswinkel α", "a = αc", "α, β" (PDF 35) and "Ebene α" (PDF 43,
  44) has the fish tail and no stem: α; "Kathete a", "von a und c" are a. λ, μ, ν on
  PDF 36-37 are clear (ν has the Greek pointed form, distinct from italic v, which does
  not occur here).
- "in's Auge" (PDF 37): printed with an apostrophe; written with the keyboard apostrophe
  (the validator refuses U+2019).

## Looks wrong in the original (kept as printed)

- PDF 45: "dass auf irgend einer Geraden der entstehenden Geometrie jedem System von drei
  reellen Zahlen ohne Ausnahme ein Punkt zugeordnet ist": on a line one would expect "jeder
  reellen Zahl"; confirmed on a zoom, kept.
- PDF 45: "jedem beliebigem Punkte" (case ending), kept.
- PDF 39: "Fig 21." printed without the period after "Fig" (comment only; the label is not
  transcribed).

## Scan defects read at their sensible reading (no change of meaning)

- e printed without its bar (looks like c) throughout PDF 35, 39, 41, 45 ("folgendc",
  "Dreiccke", "Kathcte", "Hypotcnuse", "eingcschlossenen", "sctzen", "gegebenc",
  "dcs", "Wortcs", "bewicsenen", "Gesctzes", "Formcl", "dicser", "Strcckc", "dicscs",
  "Scite", "entstchendcn", "reellen" etc.): read as e. Not raised as questions.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 13 | Section 3.1 | kap3-sec-13 |
| § 14 | Section 3.2 | kap3-sec-14 |
| § 15 | Section 3.3 | kap3-sec-15 |
| § 16 | Section 3.4 | kap3-sec-16 |
| § 17 | Section 3.5 | kap3-sec-17 |

Blocks share one counter per chapter, so (as PreTeXt counts them) Satz 21 → 3.1, the
definition of ähnlich → 3.2, Satz 22 → 3.3, Satz 23 → 3.4 (`kap3-satz-21`,
`kap3-def-aehnlich`, `kap3-satz-22`, `kap3-satz-23`). Fig. 16-27 → Abbildung 3.1-3.12
(`kap3-fig-16` … `kap3-fig-27`). Inhalt's "§ 13" … "§ 17" XREF comments can link to the
section ids.

Targets for later chapters (kap5, kap6 cite § 13): properties "Regeln 7—11 in § 13",
"Formel 12", "Forderung 17" → `kap3-regel-7` … `kap3-regel-12`, `kap3-regel-17`;
the Pascal theorem "Satz 21" → `kap3-satz-21`.

## Conventions to add

- A numbered list of properties whose numbers are cited later (§ 13's 1-17): `dl
  width="narrow"` with the printed number ("1.") as each item's `title`, ids
  `<entry>-regel-N`.
- Numbered displays whose numbering restarts within an argument ((1)-(6), (1*)-(6*), and
  later (1)-(4) on PDF 74-75, (1)-(2) on PDF 80-81): hand-labelled with `\tag{1}`,
  `\tag{1*}` in each `mrow`, references `xref text="custom"` with the printed label.
- A display printed in two columns separated by a vertical rule: one `mrow` per line,
  "left \amp \quad\Big|\quad right".
- A formula printed under a drawing above "Fig. N." is the figure's caption, in `m`.
- A drawing printed with no "Fig." label: a bare `image` with description, not a `figure`.
