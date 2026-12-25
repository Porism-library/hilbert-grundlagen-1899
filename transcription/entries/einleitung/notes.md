# Notes: Einleitung (PDF 9, printed p. 3)

## What was done
- Pass 1: read PDF 9 (the whole entry) against its OCR; manifest in `manifest.md`.
- Pass 2: transcribed `source/entries/einleitung.ptx` from the page image, every line read on
  300-dpi zooms (motto also at 600 and 1000 dpi). The entry has no mathematics, no displays
  (count: 0 on PDF 9, 0 in the file), no figures.
- Pass 3: `./scan validate` is clean; every reference has its target.
- No macros added to `main.ptx`. No cross-references to other entries.

## Judgments for the reviewer
1. **Motto placement (PDF 9).** The Kant motto stands above the heading. PreTeXt's schema
   allows no `epigraph` in a `preface` (validation refused it), so it is a `blockquote`
   with an `attribution` (two `line`s, as the page breaks it), placed right after the
   `title`. It therefore prints below the heading, not above it, and not right-aligned.
2. **"Anschauungen" in the motto (PDF 9, line 2 of the motto).** The page shows
   "Anschauungon": at 1000 dpi the penultimate letter is round with no visible crossbar,
   while the e's of "geht", "Ideen" in the same lines show one. Read as a worn/broken e
   (the meaning is unchanged, and Kant's word is "Anschauungen"); transcribed
   "Anschauungen" with a comment. If the reviewer judges it a true misprint, change it
   back to "Anschauungon".
3. **Spaced type (Sperrsatz) as `<em>` (PDF 9).** "Axiome" (para 1) and "einfaches",
   "vollständiges", "unabhängiger" (para 2) are letter-spaced for emphasis; marked `<em>`.
4. **Italic names as `<em>` (PDF 9).** *Euklid* in the text; *G. Veronese*, *A. Schepp*,
   *F. Klein*, *Lobatschefskiy* in the footnote are italic on the page and are `<em>`.
5. **Titles in the footnote (PDF 9).** The page prints both titles upright in „…“ quotes.
   Veronese's book is `<pubtitle>` (PreTeXt sets it italic, without quotes); Klein's article
   is `<articletitle>` (PreTeXt supplies the quotes); the journal abbreviation "Math. Ann."
   (upright on the page) is `<pubtitle>`. "Lobatschefskiy-Preises": the hyphen is printed
   mid-line (with a little space before it), kept as a plain hyphen.
6. **Line-end hyphens joined (PDF 9):** Grund-/thatsachen → Grundthatsachen (the word appears
   unhyphenated on the next line), Geo-/metrie → Geometrie, ein-/ander → einander,
   Fol-/gerungen → Folgerungen (this last hyphen is faint/broken on the page).
7. **Page comment.** The page prints no folio; "page 3" follows the survey's page map and the
   Inhalt. The "1*" at its foot is a signature mark, left out.

## Old spellings kept as printed
"Grundthatsachen", "heissen", "Litteratur", "dass", "Lobatschefskiy", "Bd." — the page's own.

## What looks wrong in the original
- Only the motto's "Anschauungon" (item 2 above), resolved as a worn letter.

## Renumbered divisions
- None.

## Conventions to add
- Letter-spaced (gesperrt) words in the prose are `<em>`.
- Italic personal names (author names in text and footnotes) are `<em>`.
- A motto printed above an entry's heading, where the root element allows no `epigraph`
  (`preface`), is a `blockquote` with `attribution` right after the `title`.
