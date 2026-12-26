# Notes: kap4, Kapitel IV. Die Lehre von den Flächeninhalten in der Ebene

PDF pages 46-55, printed pp. 40-49. From the chapter heading at the top of PDF 46 to the
end of § 21 ("… Flächeninhalten begründet.") at the top of PDF 55, stopping before
"Kapitel V." on the same page.

## What was done

- Pass 1: read every page image with the OCR (`./scan pagetext 46 55`), wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/kap4.ptx`. Prose from the OCR checked against the page
  images; every display, every subscripted triangle (Δ_k, Δ_t, Δ_ts), the primes on PDF
  52-53, the Greek quotation (600 dpi) and the letterspaced phrases read on zooms
  (`transcription/entries/kap4/zoom/`).
- 8 figures cropped by hand (`assets/kap4-figure-28` … `-35`, named by their printed
  numbers), each checked by viewing the cropped PDF; the printed "Fig. N." left out.
- Pass 3: `./scan validate`: clean, every reference has its target.

Counts: 4 sections (§§ 18-21); 8 Sätze (24-31, `theorem`); 3 proofs (Satz 24, 26, 29);
4 definitions; 2 "Erklärung" paragraphs; 8 figures; 3 footnotes; 11 displays (PDF 49: 2,
PDF 52: 5, PDF 53: 4), equal to the count made on the pages. No numbered displays.

## Structural decisions (for the reviewer)

Following kap1's choices (its notes):

- **Sätze** are `theorem`, ids `kap4-satz-N`; printed number in the `Original` comment.
  PreTeXt numbers them in the chapter's block counter. Statements of Satz 28 and 30 are
  italic in the original, the others upright; PreTeXt sets all italic (typography).
  Satz 30's statement has the words "und umgekehrt:" upright inside the italic (PDF 54);
  left plain (comment in the file).
- **"Beweis."** is `proof`. Satz 26's head is "Beweis:" with a colon (PDF 48); comment.
  The proof of Satz 24 (PDF 47) is taken to include the paragraph "Der Beweis der zweiten
  Aussage des Satzes 24 ergiebt sich nunmehr ohne Schwierigkeit." The proof of Satz 29
  runs from "Beweis." (PDF 50) to "… vollständig erbracht." (PDF 51).
- The proof of **Satz 28** comes later, in § 20 (PDF 52, "Aus der letzteren Thatsache
  entnehmen wir unmittelbar den Beweis des Satzes 28"), with no "Beweis" head: plain
  paragraphs.
- **"Definition."** paragraphs are `definition` blocks (four: PDF 46 twice, 49, 51).
  The definition of the Flächenmass of a triangle (PDF 49) holds its two displays. The
  definition of the Flächenmass of a polygon (PDF 51) is one printed paragraph that goes
  on to a consequence ("Aus dieser Definition entnehmen wir …"); kept whole inside the
  block rather than splitting the paragraph. A reviewer may prefer to end the block at
  "… eindeutig bestimmt."
- **"Erklärung."** stays a paragraph with `<em>Erklärung.</em>` (kap1's choice).
- **Figures** are placed after the block or paragraph they stand in or beside: Fig. 28
  after Satz 24 (it interrupts the proof), Fig. 30 after Satz 26, Fig. 31 after the
  definition on PDF 49, Figs. 32-33 after Satz 29 (inside its proof on the page), Fig. 34
  after the second paragraph of § 21, Fig. 35 after the paragraph it interrupts (PDF 53-54).
  Captions empty (the original prints only "Fig. N."); PreTeXt numbers them 4.1-4.8.
  Fig. 29 (two drawings, no lettering, one label) is one crop. Descriptions in German.
- **Letterspaced** words are `em` (kap1's convention), including inside Satz 27
  ("inhaltsgleich"), where PreTeXt's italic statement turns them upright. Spacing checked
  on zooms: e.g. PDF 46 "P zerfällt in P₁ und P₂, oder P₁ und P₂ setzen P zusammen" has
  only "zerfällt in", "setzen", "zusammen" spaced; PDF 52 "inhaltsgleiche Polygone haben
  gleiches Flächenmass" has "haben" unspaced.
- **Greek quotation** (PDF 49): `<q><foreign xml:lang="grc">Καὶ τὸ ὅλον τοῦ μέρους μεῖζόν
  ἐστιν</foreign></q>`, accents and breathings read at 600 dpi. The original sets it in
  italic Greek type; not marked em.
- **"39ster"** (PDF 49): "ster" is a superscript on the page; PreTeXt has no superscript
  in text, so written "39ster" (comment).
- Footnotes 1)-3) on PDF 54 hang on the names F. Schur, W. Killing, O. Stolz, as printed.
  Journal/book titles in them are `pubtitle`.

## References

- In this entry: Sätze 24-31 and §§ 18, 20 are `xref`s with the printed number as text.
- `Kapitel III` (whole entry): `xref` to `kap3`. `Kap. II § 12` (PDF 48): `xref` to
  `kap2-sec-12`. `Axiome I 1—2` (PDF 46): `xref` to `kap1-axiom-I1`, as kap1 does for
  ranges; "II—IV" names axiom groups and stays plain text (kap1's choice).
- kap3 is not yet transcribed, so these are text with comments:
  `Satz 21<!-- XREF: kap3, Satz 21 -->` (PDF 46 and PDF 54),
  `Satz 22<!-- XREF: kap3, Satz 22 -->` (PDF 49), `Satz 23<!-- XREF: kap3, Satz 23 -->`
  (PDF 53), `Kapitel III § 15<!-- XREF: kap3, § 15 -->` (PDF 54).

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 18 | Section 4.1 | kap4-sec-18 |
| § 19 | Section 4.2 | kap4-sec-19 |
| § 20 | Section 4.3 | kap4-sec-20 |
| § 21 | Section 4.4 | kap4-sec-21 |

Other entries that cite Satz 24-31 can link to `kap4-satz-N`.

## Conventions to add

- **Triangle sign Δ** (slanted capital delta, used as a name for a triangle, PDF 49-51):
  written `\Delta` (plain, upright in output; the original's is slanted). Subscripts
  `\Delta_k`, `\Delta_t`, `\Delta_{ts}`.
- **½** in formulas (PDF 52): `\tfrac{1}{2}`, matching the small printed fraction.
- Figures cropped as `kapN-figure-<printed number>`.

## Kept as printed (checked on zooms)

- PDF 49: "Um dies einzusehen. haben wir …": a full stop, not a comma, before the
  lower-case "haben" (600 dpi: a round dot, no tail). Comment in the file.
- PDF 49: "d. h.," with a comma after it ("übereinstimmen, d. h., ob ein Rechteck").

## Glyph readings

- Fig. 31 (PDF 49): the side label "a" and the subscript of "h_a" in the drawing look
  like α in the hand-lettering of the figure; the text prints h_a, a (Latin, checked on
  the zoom of the definition). The description follows the text. Not a question for the
  transcription since the figure is a crop.
- "AF = t" (PDF 48): italic t, checked at 400 dpi.
- PDF 53: the triangles are "BC'B' und BC'C" (OCR "DC'C"), the lines "BC' und B'C".

## Other remarks

- OCR misreadings corrected from the image, none of them printer's errors: "Satz 23"
  for "Satz 28" (PDF 49, "Es gelingt nun, den Satz 28"), "Sätzen 27 und 25" for "27 und
  28" (PDF 54), "Zerleguug", "Scite", "crsten", "ohme", "vorisen", "Sciten",
  "Zransversale", "AUD" for ACD, "ADFD" for ABFD.
- No macros added.
