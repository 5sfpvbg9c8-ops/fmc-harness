# Book Translation

> Section group: Film Selection and Translation/Production

## Checklist

- [ ] Confirm the original language and edition; if a Chinese translation already exists, do not translate it again
- [ ] Extract the source text from EPUB / DOCX: preserve chapters and paragraphs, and remove platform watermarks and export markers
- [ ] First create a glossary of proper nouns (people's names, film titles, organizations), then translate
- [ ] Use Claude (best quality) or a local model (free, see next section) for the translation; retain the copyright page and author and translator credits
- [ ] Lay out a bilingual edition: source paragraph + translated paragraph; check fonts before generating EPUB / PDF
- [ ] Book cards on the site: Chinese pages use the Chinese or bilingual edition, foreign-language pages use the original edition, and links should clearly state the edition
- [ ] After uploading to R2 or attaching as an attachment, read back the hash and size

## Flower Moon Notes

- EPUBs and reading book cards on the site are stored separately by language: Chinese pages get the Chinese edition; other languages get the English edition or the original edition.

## Practice

We want to make a bilingual EPUB. What should be done first?

- Throw the whole book at the model to translate first
- First confirm the original edition and whether a Chinese translation exists, then extract the source text and create a glossary of proper nouns
- First re-typeset the EPUB

**Answer**: First confirm the original edition and whether a Chinese translation exists, then extract the source text and create a glossary of proper nouns
- Throw the whole book at the model to translate first — without the original structure and glossary, the translation will be messy and names will be wrong.
- First confirm the original edition and whether a Chinese translation exists, then extract the source text and create a glossary of proper nouns — Correct. Once the edition and proper nouns are settled, the translation and layout will be stable.
- First re-typeset the EPUB — Layout comes after the final draft; laying it out before the source text is extracted cleanly will be wasted work.
