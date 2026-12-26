# Notes: kap7, Kapitel VII. Die geometrischen Konstruktionen auf Grund der Axiome I—V

PDF 84-94, printed pp. 78-88. From the chapter heading at the top of PDF 84 to the end of
§ 39 ("… gelöst werden kann.") on PDF 94, which ends with a short rule. Schlusswort begins
on PDF 95.

## What was done

- Pass 1: read every page image with the OCR (`./scan pagetext 84 94`), wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/kap7.ptx`. Prose from the OCR checked against the page
  images; every display, the surds of PDF 88, the superscripts k^{(s-1)}, k^{(m-1)}
  (PDF 88-89), ξ/ζ (PDF 89, 600 dpi), the punctuation of the displays on PDF 92, and the
  √f expressions of PDF 93-94 read on zooms (`transcription/entries/kap7/zoom/`).
- Three figures cropped (`assets/kap7-figure-48`, `-49`, `-50`, named by printed number),
  each checked by viewing the crop; the printed "Fig. N." left out.
- Pass 3: `./scan validate`: clean, every reference has its target.

Counts: 4 sections (§§ 36-39); 5 Aufgaben (`problem`); 5 Sätze (40-44, `theorem`); 3
proofs (Satz 40, 43, 44); 1 definition; 3 figures; 2 footnotes; 10 displays (PDF 89: 1,
90: 2, 91: 2, 92: 1 of three rows, 93: 2, 94: 2), equal to the count made on the pages.
One hand-labelled display (1).

## Structural decisions (for the reviewer)

- **Aufgabe 1-5** (PDF 84, letterspaced run-in labels) are `problem` blocks, ids
  `kap7-aufgabe-N`, statement only, printed number in the `Original` comment. PreTeXt
  prints its own label and number for them. References "Aufgabe 2", "Aufgaben 1—4"
  link to the problem (a range to its first item, as kap1 does for axioms).
- **Sätze 40-44**: `theorem`, ids `kap7-satz-N`. Satz 40, 42, 44 italic in the original,
  41 and 43 upright; PreTeXt sets its own style. In Satz 44 the two letterspaced "alle"
  are `em` (they come out upright inside PreTeXt's italic).
- **Proof of Satz 40** runs from "Beweis." (PDF 85) to "… damit der Satz 40 vollständig
  bewiesen." (PDF 86), i.e. it includes the solutions of Aufgabe 5 and Aufgabe 4, as the
  closing sentence says. Figs. 48-50 are placed inside it, each after the paragraph it
  stands beside (Fig. 49 sits at the foot of PDF 85, in the middle of the Aufgabe 5
  paragraph).
- **Proof of Satz 43**: "Beweis." (PDF 89) to "… vollständig erbracht." (PDF 91). The
  paragraph "Es dürfte sehr schwierig sein …" follows outside the proof.
- **Proof of Satz 44**: "Beweis." (PDF 92) to "… Falle eines Parameters p." (PDF 94).
  The two closing paragraphs ("Die allgemeine Richtigkeit …", "Als Beispiel …", "Was
  weitere …") follow outside it.
- **Satz 42** has no proof block: the following discussion ("Der Beweis dieses Satzes
  bietet erhebliche Schwierigkeiten dar …") is plain paragraphs.
- **"Definition."** (PDF 88-89, total positiv) is a `definition` block; its paragraph
  runs over the page turn. "total positiv in k" and "total positiv" are italic: `em`.
- **Display (1)** (PDF 90), number at the left margin: `\tag{1}` on the `mrow`, which
  carries the id `kap7-eq-1` (kap3's convention for restarting numbers). "Wegen (1)"
  (PDF 91) is an `xref text="custom"`.
- The three-row display on PDF 92 ends in a row of dots: written as an `mrow` of
  `\ldots`.
- Inline fractions on PDF 90-91 (f(x)/{p(x)}², f(x)/p(x), F(x)/f(x)) are set within the
  line in the original and kept as `m`.
- "Funktion m^{ten} Grades" (PDF 90): superscript "ten" written `m^{\text{ten}}`.
- Footnotes: article titles `articletitle`, journal names `pubtitle`.
- Letterspaced words `em`: "Lineals", "Streckenübertrager" (PDF 85), "alle" ×2, "eines",
  "zuerst" (PDF 92), "an zweiter Stelle" (PDF 93), "an dritter Stelle", "eines" (PDF 94).
  Italic: "Fermat" (PDF 88). "Malfattische", "Apollonische" are roman.
- The chapter title uses `<mdash/>` for "I—V" (the placeholder had `<ndash/>`); the page
  prints the same long dash used for ranges elsewhere, and kap4 writes such ranges with
  `<mdash/>`.

## References

- "Axiom III" (PDF 84) → `kap1-axiom-III`. "Axiome I", "Axiome I—V", "Congruenzaxiome
  IV", "Gruppen II und V" name groups: plain text (kap1-kap4's choice).
- "§ 14" (PDF 86) → `kap3-sec-14`; "§ 17" (PDF 87) → `kap3-sec-17`; "§ 9" (PDF 87 and
  88) → `kap2-sec-9`; "§ 36" (PDF 86) → `kap7-sec-36`.
- "im nächsten Paragraphen" (PDF 89) names no number; left plain.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 36 | Section 7.1 | kap7-sec-36 |
| § 37 | Section 7.2 | kap7-sec-37 |
| § 38 | Section 7.3 | kap7-sec-38 |
| § 39 | Section 7.4 | kap7-sec-39 |

Other targets: Satz 40-44 → `kap7-satz-40` … `-44`; Aufgabe 1-5 → `kap7-aufgabe-1` …
`-5`; Fig. 48-50 → `kap7-fig-48` … `-50`. Inhalt's "§ 36" … "§ 39" can link to the section
ids.

## Conventions to add

- Run-in "Aufgabe N." (a construction problem): `problem` with statement, id
  `<entry>-aufgabe-N`.
- |√2| printed with vertical bars (PDF 88): `\lvert\sqrt{2}\rvert`.
- ξ / ζ (PDF 89): ξ has an extra bend in the middle (three turns), ζ a single top hook
  and one curve. Write `\xi, \zeta`.
- A numbered display's id goes on its `mrow` (the schema refuses `xml:id` on an `md`
  that holds `mrow`s).

## Kept as printed (checked on zooms)

- PDF 85: "zur Ausführung der Aufgabe 3 dient d. h. das Abtragen …": no comma before
  "d. h." (comment in the file).
- PDF 89: "k, k', … k^{(s-1)}" without a comma before the last term (comment), whereas
  the next line has "k, k', …, k^{(s-1)}".
- PDF 93: f₂ = (f₂² + ψ₁(p))/φ₁(p) and PDF 94: f₃ = (f₃² + ψ₂)/φ₂, as printed (they
  follow from the quadratic equations given just before them).
- PDF 94: the display for f₃ has no punctuation after it.
- Spellings vary within the entry and follow the page each time: konstruiren /
  construiren, konjugirt / conjugirt, Werte / Werthe.

## Glyph readings

- ω (PDF 88, "Ist nun ω irgend eine Zahl"): curled tips, no bar: `\omega` (conventions).
- Greek variants on PDF 90-94: φ (curly, `\varphi`), ϑ (`\vartheta`), ϱ (`\varrho`),
  ψ, χ, per the conventions file.
- "∢CAE = β" (PDF 86): two bars, = (600 dpi), not ≡.
- PDF 92, first formula ends with ";", second with "," (600 dpi).
- PDF 89 display: αξ² + βη² + γζ² (first ξ, last ζ, 600 dpi); text "ξ, η, ζ".
- PDF 86: "Halbkreise über BC" (OCR "DC"); "auch FH auf BC" (OCR "ZH").

## Scan defects read at their sensible reading

- PDF 91: a speck after the second square "{ψ(ϑ)}²" in the first display; not a mark
  (comment in the file).
- c printed for e (missing bar) on PDF 93-94 and in places on 89 ("Lincals", "belicbigen",
  "Zichens", "cin", "sicht", "Zahleneoefficienten", "sämtlieh", "aueh"): read as e.
- Fig. 48 shows "P." with a dot after the label; it is in the crop.

## Unreadable

None.
