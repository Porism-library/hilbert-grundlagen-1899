# Manifest: kap1, Kapitel I. Die fünf Axiomgruppen

Printed pages 4-19, PDF pages 10-25. The chapter begins at the top of PDF 10 (p. 4, no
folio printed) and ends on PDF 25 (p. 19) before the heading "Kapitel II.".

## 1. Front matter

Chapter heading "Kapitel I." over the title "Die fünf Axiomgruppen." (PDF 10). No
author line, date, abstract. Root element `chapter`, `xml:id="kap1"`.

## 2. Divisions

| printed | title | PDF | id |
|---|---|---|---|
| § 1. | Die Elemente der Geometrie und die fünf Axiomgruppen | 10 | kap1-sec-1 |
| § 2. | Die Axiomgruppe I: Axiome der Verknüpfung | 11 | kap1-sec-2 |
| § 3. | Die Axiomgruppe II: Axiome der Anordnung (footnote 1 on the title) | 12 | kap1-sec-3 |
| § 4. | Folgerungen aus den Axiomen der Verknüpfung und der Anordnung | 13 | kap1-sec-4 |
| § 5. | Die Axiomgruppe III: Axiom der Parallelen (Euklidisches Axiom) | 15 | kap1-sec-5 |
| § 6. | Die Axiomgruppe IV: Axiome der Congruenz | 16 | kap1-sec-6 |
| § 7. | Folgerungen aus den Axiomen der Congruenz | 18 | kap1-sec-7 |
| § 8. | Die Axiomgruppe V: Axiom der Stetigkeit (Archimedisches Axiom) | 25 | kap1-sec-8 |

## 3. Numbered items

Axioms (class axiom, `axiom` with the printed label as `title`):

| label | PDF | id |
|---|---|---|
| I 1 - I 7 | 11 | kap1-axiom-I1 ... kap1-axiom-I7 |
| II 1 - II 4 | 12 | kap1-axiom-II1 ... kap1-axiom-II4 |
| II 5 | 13 | kap1-axiom-II5 |
| III | 16 | kap1-axiom-III |
| IV 1 | 16 | kap1-axiom-IV1 |
| IV 2, IV 3, IV 4 | 17 | kap1-axiom-IV2 ... IV4 |
| IV 5, IV 6 | 18 | kap1-axiom-IV5, IV6 |
| V | 25 | kap1-axiom-V |

Sätze (class theorem, `theorem`):

| printed | PDF | id | proof |
|---|---|---|---|
| Satz 1, 2 | 12 | kap1-satz-1, -2 | none |
| Satz 3, 4 | 13 | kap1-satz-3, -4 | none |
| Satz 5 | 13-14 | kap1-satz-5 | none |
| Satz 6, 7 | 15 | kap1-satz-6, -7 | none |
| Satz 8 | 16 | kap1-satz-8 | argument "In der That ..." as plain paragraphs (no "Beweis") |
| Satz 9 | 19 | kap1-satz-9 | none |
| Satz 10 (Erster Congruenzsatz für Dreiecke) | 19 | kap1-satz-10 | Beweis, PDF 20 |
| Satz 11 (Zweiter Congruenzsatz für Dreiecke) | 20 | kap1-satz-11 | none |
| Satz 12 | 20 | kap1-satz-12 | Beweis, PDF 20-21 |
| Satz 13 | 21 | kap1-satz-13 | Beweis, PDF 21-22 |
| Satz 14 | 22 | kap1-satz-14 | none |
| Satz 15 | 22 | kap1-satz-15 | "Beweis:", PDF 22-23 |
| Satz 16 (Dritter Congruenzsatz für Dreiecke) | 23 | kap1-satz-16 | none |
| Satz 17, 18, 19, 20 | 24 | kap1-satz-17 ... -20 | none |

Definitions (run-in "Definition."; class definition): Strecke (PDF 12-13,
kap1-def-strecke), Streckenzug/Polygon (PDF 14, kap1-def-streckenzug), Winkel (PDF 17,
kap1-def-winkel), Nebenwinkel (PDF 19, kap1-def-nebenwinkel), Kreis (PDF 24,
kap1-def-kreis).

"Erklärung." paragraphs (PDF 10, 12, 14, 15, 16, 18 (two), 19 (three), 23): kept as
words of the paragraph (scans.md: spaced run-in heads that are not a block's name).

Equations: none numbered. Displays (unnumbered `md`): PDF 16: 2; 18: 4; 19: 2 (one of
two lines); 20: 1; 21: 5; 22: 3; 25: 1. Total 18.

Figures: Fig. 1-13 (PDF 12, 12, 13, 13, 14, 14, 15, 17, 20, 20, 21, 22, 25), ids
kap1-fig-1 ... kap1-fig-13, assets kap1-figure-1 ... kap1-figure-13.

Footnotes: one (PDF 12, on the § 3 title), kap1-fn-pasch.

## 4. Numbering

The book's publication file numbers blocks by chapter (Satz 1.1 ...); axioms, Sätze and
definitions share one counter, so PreTeXt's numbers differ from "Satz 1" ... "Satz 20".
Figures are distinct and chapter-numbered: Abbildung 1.1-1.13 match Fig. 1-13.

## 5. Macros and notation

No new macros. Angle sign `\sphericalangle` (conventions), congruence `\equiv`, not-equal
`\neq`, primes `A'`, `A''`, `D'''`. Points italic capitals, lines a, b, c, planes
`\alpha, \beta, \gamma`, half-rays h, k, l.

## 6. Bibliography

None. One reference in a footnote (Pasch, Vorlesungen über neuere Geometrie, 1882).

## 7. Figures

13 line drawings, raster parts of the page scan, cropped by hand (`./scan crop`) without
the printed "Fig. N." label (which becomes the caption number).

## 8. Render risks

`\sphericalangle` (amssymb; MathJax has it).

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original

See notes.md.

## 11. Judgments

See notes.md.
