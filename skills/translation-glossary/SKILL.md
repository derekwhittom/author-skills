---
name: translation-glossary
description: "Build or update a translation glossary (termbase) for a book series in one target language: invented names, titles, places and terms, each kept as is or given one fixed rendering."
---

# Translation glossary

Load translation-house-rules and the target language's section of translation-language-notes first.

## Goal

One termbase per target language, used by every chapter and every book, so a term is rendered the same way everywhere. It lives where translation-house-rules §3 says (a bible page or `translation/<language>/glossary.md`).

## 1. Harvest terms

From the bible (cast, places, standing rules, pronunciation page), the book's list of italicized words (if the author keeps one), and a read of the source text, collect:
- Personal names, family and clan names, nicknames and aliases (including disguises).
- Peoples, divisions and their demonyms and adjectives (e.g. -ian forms).
- Places, buildings, institutions, and fixed names (e.g. "the Salt Court").
- Titles and ranks, forms of address.
- Invented common nouns (objects, magic, money, foods, creatures), and invented verbs or idioms.
- Religious terms, oaths and curses.
- Recurring phrases, epithets, catchphrases, chapter titles and the book titles.
- English words used as terms of art in the series (e.g. a sailing word used as a direction) and words with a fixed series style rule.

Note the first chapter each term appears in, and how often.

## 2. Decide each term

For each term choose one treatment and give the reason:
- **Keep**: invented names and words stay as they are by default. Check spelling against how a target reader will say it (translation-language-notes, "Reading names aloud"); if that changes the sound badly or makes an unfortunate word, send it to translation-wordplay-flags instead of deciding here.
- **Translate**: titles, descriptive place names and English-word terms (e.g. the Salt Court, the Tidewrit) get one rendering.
- **Adapt**: only where keeping breaks something (a name that is a word in the target language, a pun). Always a the author decision.

Record grammar the target language needs: gender, plural, and for German the genitive; demonym and adjective forms; capitalization; whether the term is italicized (mirror the English italic list unless the style guide says otherwise).

## 3. Entry format

A table per category with columns: English | Target | Treatment (keep / translate / adapt) | Grammar (gender, plural, adjective) | Notes and first use | Status (proposed / approved).

## 4. Report and approve

Present the proposed entries as a report, numbered, with open questions first (terms with more than one good rendering, with two or three options and a recommendation). The author approves in bulk or item by item. Only approved entries are binding; translate-chapter may use proposed entries but lists them in its report.

## 5. Maintain

New terms found while translating are added as proposed and reported. A changed rendering is a decision: log it with the date in the decisions log, then run translation-consistency to find every earlier use.