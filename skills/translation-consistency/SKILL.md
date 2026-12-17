---
name: translation-consistency
description: "Check a translated book or batch of chapters, and the translated series so far, for consistent terms, forms of address, character voices, recurring phrases and voice tags."
---

# Translation consistency check

Load translation-house-rules, translation-language-notes and the language's Standing rules, glossary, style guide and decisions log first.

## Scope

A batch of chapters, a whole translated book, or the series in one language. Earlier published translations control (house rules §4): fix the later text to match them unless the author rules otherwise.

## Checks

1. **Glossary compliance.** Search the target text for each source-language term and each approved rendering. Flag English terms left untranslated where the glossary translates them, variant spellings, wrong gender or plural agreement, wrong capitalization, and italics that differ from the style guide.
2. **Proposed terms.** List every proposed (unapproved) rendering in use and where, so the author can approve them together.
3. **Forms of address.** For each pair in the matrix, check every exchange uses the right form, and that any switch happens at the recorded point and not before. Flag pairs that speak but aren't in the matrix.
4. **Character voices.** Sample each major speaker across chapters; flag drift from the style guide (formality creeping in or out, a tic that appears in some chapters only).
5. **Recurring phrases.** Epithets, oaths, catchphrases, repeated lines and callbacks to earlier books: rendered the same each time, so the echo survives. A callback in Book 2 must match the wording in the Book 1 translation.
6. **Names of things across books.** Chapter titles that echo, book titles referenced in the text, place names.
7. **Standing rules and decisions log.** Every standing rule (quote marks, dialogue punctuation, name handling, italics, numbers) and every logged ruling is applied everywhere it applies. A flagged passage translated against its ruling is a must fix. A new hazard the sweep missed (wordplay, a name clash) is reported as a new flag for translation-wordplay-flags, not decided here.
8. **Numbers and series style rules** carried over (spelled-out numbers, fixed names).
9. **Stale scenes.** For each row of the language's source map, compare the recorded source version with the source book now (diff the files or compare against the backup). List every translated scene whose source changed after it was translated, with what changed, and propose the matching update. Structure follows the source: flag scenes or chapters added, split, merged, moved or deleted in the source that the translation doesn't mirror.
10. **Voice tags.** Voice-tagged span count per chapter equals the source; report any untagged dialogue in the target.

## Report

Numbered findings as a report, grouped by check, each with location, current text and the fix in bold. Mechanical fixes (a single term spelled two ways) can be proposed as one item with a find-and-replace preview on the target book. Apply under the house-rules workflow and update the glossary and decisions log.