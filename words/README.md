# Original-language word data for Abide

- `words/<BOOK>.json` — each verse's Hebrew (OT) or Greek (NT) words: [original, transliteration, English gloss, Strong's number, Spanish gloss (NT only)].
- `words/lex/<bucket>.json` — dictionary entries by Strong's number: [lemma, transliteration, short meaning, definition, times used, first 240 verses].

Sources (all free to use):
- STEP Bible data (Tyndale House, Cambridge), https://github.com/STEPBible/STEPBible-Data — CC BY 4.0. Credit: "STEP Bible" (www.STEPBible.org). Files used: TAHOT, TAGNT, TBESH, TBESG. Changes made here: cantillation marks removed from Hebrew, transliteration simplified, definitions shortened to about 900 characters, verse lists capped at 240.
- Strong's numbering (James Strong, 1890) — public domain.
- Dictionary texts inside TBESH/TBESG: abridged Brown-Driver-Briggs (1906) and Abbott-Smith (1922) — public domain.
