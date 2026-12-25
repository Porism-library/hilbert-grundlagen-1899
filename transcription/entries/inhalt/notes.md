# Notes: Inhalt (printed pp. 91-92, PDF 97-98)

## What was done
- Read both pages on the page images and on four zooms at about 286 dpi (`zoom/p97a`,
  `p97b`, `p98a`, `p98b`). The OCR of these pages is poor (dot leaders and sideways noise), so
  every word was read from the zooms, not from the text layer.
- Wrote `source/entries/inhalt.ptx`: one `preface` holding a three-column `tabular`
  (§ label | title | page). Column head "Seite"; chapter headings as centred rows spanning all
  columns. Page comments for p. 91 (PDF 97) and p. 92 (PDF 98).
- `./scan validate`: clean, and every reference has its target.

## Judgments for the reviewer
1. **Markup of the contents.** A bare `tabular` in the preface (a `tabular` takes no
   `xml:id`, so it has none). Dot leaders are not transcribed (typography). The chapter
   headings' bold sans-serif type is not reproduced. (PDF 97-98)
2. **Links.** The § label is the link to its section: an `xref` for §§ 1-8 (kap1 already has
   `kap1-sec-1` ... `kap1-sec-8`); for §§ 9-39 the printed "§ n." with
   `<!-- XREF: kapN, § n -->` between number and full stop. "Kapitel I." ... "Kapitel VII."
   link to the chapters. Einleitung and Schlusswort, and their page numbers 3 and 89, link to
   those entries. The other page numbers are plain text (the § label already links to the same
   place). (PDF 97-98)
3. **The second "Seite".** P. 92 repeats the column head "Seite" at its top right, like a
   running head. Left out and noted in a comment. (PDF 98)
4. **Hyphens at line ends joined:** "Zahlen-/system" (§ 32) as "Zahlensystem" (as in § 33);
   "Streckenüber-/tragers" (§ 36) as "Streckenübertragers" (as in § 39). (PDF 98)
5. **Spaced hyphens:** "Nicht - Archimedische" (§ 12, PDF 97) and "Nicht - Archimedischen"
   (§ 33, PDF 98) are printed with spaces round the hyphen, from the justification of the line.
   Written "Nicht-Archimedische(n)", as "Nicht-Euklidische" and "Nicht-Pascalsche" are printed.
6. **Specks** (no change of meaning, not transcribed, each noted in a comment): a small tick
   after "Congruenz" in § 6 (PDF 97), and a dot below the line between "ganzer" and
   "rationaler" in § 38 (PDF 98).
7. The title is "Inhalt", without the printed full stop (PreTeXt supplies punctuation).
   Chapter headings keep their printed final full stops, since they are cell text, not titles.

## What looks wrong in the original
Nothing. Spellings of the time ("Congruenz", "Aehnlichkeitssätze", "Hülfe", "konstruirbarer",
"Coordinaten") are kept as printed.

## Unreadable
Nothing.

## Renumbered divisions
None.

## Conventions to add
- A table of contents is transcribed as a `tabular`, with § labels linking to their sections
  (or carrying XREF comments) and dot leaders left out.
