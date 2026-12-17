---
name: translate-chapter
description: "Translate a chapter of a book into a target language, scene by scene, against the series glossary and style guide, keeping manuscript markup and audiobook voice tags intact."
---

# Translate a chapter

Load translation-house-rules, the target language's section of translation-language-notes, and that language's glossary, style guide and decisions log (where translation-house-rules §3 says). Also load the standing rules and the source map. If the standing rules, glossary or style guide is missing, or translation-wordplay-flags hasn't swept this book with the author's rulings on the must-decide flags, stop and offer to do that first. Never write into the source book.

## Before the first scene

1. Open the source and the target book; match chapters and scenes. If the target chapter doesn't exist, plan to add it in the same position.
2. Read the whole source chapter, and the end of the previous chapter (translated version too, if it exists) for continuity of tone, address forms and terms.
3. List the glossary terms, wordplay flags and address-matrix pairs that occur in the chapter. Apply every logged ruling and standing rule without asking again. Any open (unruled) flag in the chapter: ask the author before translating that passage, or translate with the recommended option and list it in the report. Note the source book's current version (commit, backup date or version number).

## Each scene

1. **Translate** the whole scene, following the glossary exactly and the style guide's voice notes and address matrix. Work for meaning, tone and rhythm at the sentence and paragraph level, not word by word. Keep paragraph breaks.
2. **Markup check.** Compare source and target: count of voice-tagged spans and their voice order; italics and bold; style spans and paragraph styles; image lines; links. Fix any mismatch.
3. **Self-review.** Re-read the target as a native reader would: anything that sounds translated (English word order, calques, false friends), a register slip, a term not from the glossary, an Earth idiom or deity exclamation the English doesn't have. Fix before writing.
4. **Write** the scene to the target book (add it, or replace an existing draft after a backup).
5. **Record** a source map row: target chapter and scene, source chapter and scene, the source version translated from, and the date. When re-translating a scene because its source changed, update the row.

## After the chapter

1. Translate the chapter title through the glossary (or propose one) and set it on the target book.
2. Report, as a short report or reply:
   - Translator's notes, numbered: places where you chose between readings, lost or changed wordplay, a proposed glossary rendering used, a source issue (house rules §2), a line split or merged that changes the voice-tag count.
   - New terms added to the glossary as proposed.
   - Markup check results per scene.
3. Update the translation status line with the rulings.
4. Suggest translation-back-check for the chapter next.

## Batches

For several chapters, translate in order, one chapter at a time, and collect translator's notes into one numbered list for the batch. Run translation-consistency after each batch.