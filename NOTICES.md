# Notices

The book itself is released under **CC0 1.0 Universal** (see [`LICENSE`](LICENSE)). CC0 can only
waive rights the author holds. This file lists what it does **not** cover, and what a reuser is
therefore responsible for clearing.

Nothing here restricts the book. It records provenance so that reuse can be informed.

## Embedded typefaces

The PDF and EPUB embed font data. Those licences continue to apply to the font files themselves,
independently of the CC0 waiver on the text.

| Typeface | Licence | Used for |
|---|---|---|
| Noto Sans (Regular, Bold) | SIL Open Font License 1.1 | body text and headings |
| Noto Sans SC | SIL Open Font License 1.1 | CJK coverage |
| DejaVu Sans | DejaVu Fonts License (Bitstream Vera + Arev) | symbol and fallback coverage |
| Roboto Condensed | Apache License 2.0 | condensed titling |
| Unbounded | SIL Open Font License 1.1 | display titling |

The full licence texts shipped with the project are in `v2/fonts/use/`:

- `NOTICE-NotoSansCJK.txt` — the SIL Open Font License 1.1 in full
- `NOTICE-RobotoCondensed.txt` — why this face is here, and its Apache 2.0 terms

**No proprietary typeface is embedded.** This is a build rule, not a preference: the font chain in
`v2/test/build_test_pdf.py` is closed, and a Windows-supplied face may not join it even to rescue a
single glyph. The CJK families are excluded from version control for weight only, and are
re-downloadable from Google Fonts.

**Illustrations are pictures, not text.** The diagrams, the composed pages, the worksheets and the
covers are delivered as images (PNG, and SVG drawn as outlines). They were drawn with the typefaces
available on the build machine, some of which ship with Windows: Segoe UI and Bahnschrift in every
language, plus Microsoft YaHei (Chinese), Malgun Gothic (Korean), Yu Gothic (Japanese), Leelawadee UI
(Thai) and Nirmala UI (Hindi, Bengali). No font file is distributed with them, and none is embedded
in the PDF or EPUB.

## Illustrations of people

**This changed with the French Edition 2, and the two states coexist across languages.**

- **French edition.** The eight figures honoured in the preface are represented by **abstract
  symbols of what they contributed** — a curved sheet, a deflecting needle, two orbits, an
  asymmetric axis, and so on. A symbol depicts no one. There is no likeness, and therefore no
  photographer's copyright and no personality right to clear.
- **The twenty other languages.** Until the French edition propagates, their prefaces still carry
  **drawings derived from photographs** of real people, four of whom are living. Two sets of rights
  apply there that are not the author's to waive: the photographer's copyright in the source image,
  and the subject's personality and image rights, protected differently in each country. **Reusing
  those illustrations, particularly outside the book, is at the reuser's own risk.**

The derived portraits are **not** in this repository: `v2/test/_png/` is excluded from version
control. They survive only inside the built files of the editions that still use them.

## Generated and retouched imagery

The eighteen portraits of the *Lumen* crew in `v2/assets/avatars-equipage/` (chapter 10) were
**generated with Midjourney, under a paid Pro plan subscription, in private mode** — the
subscription was taken out for that mode, so the images were **never posted to Midjourney's public
gallery**. They were then **retouched by the author in Affinity Photo 1.10.6.1665**.

They depict **fictional characters**, not real people: no photograph of an identifiable person was
used as a source, and no personality or image right is engaged.

**The author places no restriction on their reuse**, consistently with the CC0 waiver on the rest of
the work. Two things a reuser should nonetheless know:

- **Midjourney's own terms govern the generated base**, independently of the CC0 waiver on the text,
  and those terms differ by subscription tier and by generation mode. Consult the terms in force
  rather than relying on this note.
- **These images are not purely machine output.** A wholly machine-generated image may attract no
  copyright at all in several jurisdictions, notably the United States; the author's retouching is a
  human contribution, and whatever right it carries is waived here like the rest of the work. The
  practical effect is the same either way — nothing in this repository restricts reuse — but the two
  layers do not have the same legal footing, and only one of them is the author's to waive.

Affinity Photo is the editing tool used, not a rights holder in its output; it is named for
provenance only.

## Third-party reference images

`v2/assets/penrose-ref.webp` is the 1280 px rendering of **[`File:Impossible
staircase.svg`](https://commons.wikimedia.org/wiki/File:Impossible_staircase.svg)** from Wikimedia
Commons, by the contributor **Sakurambo**, own work. Its declared copyright status is *copyrighted,
dedicated to the public domain by the copyright holder* — not an absence of copyright, but a
deliberate release by the person who held it.

**The book does not reproduce that file.** `v2/test/render_accueil.py` re-traces the line art into
the book's own palette; what the reader sees is a redraw. The reference is kept in the repository so
that the redraw remains reproducible.

Provenance was established by comparison, not assumption: the local file and the Commons rendering
are **pixel-identical**, same dimensions and a root-mean-square difference of 0.000.

## Trademarks and product names

Product names, company names and trademarks cited in the text remain the property of their owners.
CC0 expressly excludes trademark rights, and nothing here grants any.

Two emblems of an earlier draft borrowed the silhouette of identifiable Apple products. **Both were
redrawn** for the French Edition 2 precisely so that no product shape remains: the visor no longer
carries the product's proportions, and the pixel grid is a generic motif rather than a system icon.

## Quoted material

Passages quoted from third-party authors remain under their own regime. Quotation for the purpose
of comment and criticism is what the book relies on; a reuser extracting those passages on their
own is responsible for their own basis.

## Donation addresses

The book ends with a voluntary donations section carrying payment addresses. Because CC0 permits
modification and redistribution without attribution, an altered copy carrying different addresses
would be indistinguishable to a reader. **Always verify donation addresses against this repository
before sending anything.**

## No warranty

This work is provided as-is, without warranty of any kind, express or implied. It describes design
practices; applying them is a professional judgement that remains the reader's.

---

## Journal des provenances — comment chacune a été établie

**Aucune provenance de ce fichier n'a été supposée.** Les deux qui manquaient au premier jet ont
été closes le 06/09, l'une par la mesure, l'autre par l'auteur.

**Réglé le 06/09 — `penrose-ref.webp`, par comparaison.** Le fichier local et le rendu 1280 px de
`File:Impossible staircase.svg` sur Wikimedia Commons sont **pixel pour pixel identiques**, mêmes
dimensions, écart quadratique moyen 0,000. La source n'est donc pas déduite d'un nom de fichier,
elle est prouvée. Voir la section « Third-party reference images » ci-dessus.

**Réglé le 06/09 — les dix-huit portraits de l'équipage.** Générés avec Midjourney, abonnement Pro
payant, **en mode privé**, l'abonnement ayant été pris pour ce mode, puis **retouchés par l'auteur
dans Affinity Photo 1.10.6.1665**. L'auteur ne pose **aucune restriction** à leur réutilisation.
Voir la section « Generated and retouched imagery » ci-dessus.

⚠ **Ce qui reste hors de portée, et c'est assumé** : je n'ai pas pu lire les conditions de
Midjourney, `midjourney.com` étant derrière un contrôle Cloudflare qui bloque la requête, y compris
sur `robots.txt`. La section publiée **renvoie donc le lecteur aux conditions en vigueur au lieu de
les résumer**. C'est délibéré : un résumé de mémoire sur un texte contractuel ne vaut pas mieux
qu'une licence récitée.
