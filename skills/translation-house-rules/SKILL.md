---
name: translation-house-rules
description: Shared rules for translating an author's books - what never changes, where glossaries and style guides live, markup and voice tags, and the translate-review-approve workflow. Load before any translation skill.
---

# Translation house rules

Every translation skill (translation-*, translate-chapter) follows these rules. Read this first, then translation-language-notes for the target language. If the author says something different in the conversation, the author wins; save the ruling where the rulings live and, if it is about terms or style, to the glossary or style guide.

## 1. Load context first

1. Load editorial-house-rules and read the author's house-rules file: canon, locked books, series style rules, character voices, and its translation section (target languages, variants, where translation files live). Those rules describe the source; this skill says how they carry into another language.
2. Read the rulings, including any translation decisions. Never reopen a settled choice.
3. Read the series bible, especially world rules, cast, places, pronunciation, and the translation files for the target language (section 3).
4. Read the source chapters in hand, plus enough before them to know who knows what.

## 2. The source is fixed

- Translation never edits the source book. Write only to the translation.
- If the source has an error (a slip in a name, a contradiction), translate what the canon intends, and list it in the report as a source issue so the author can decide whether to fix it. Don't fix it silently.
- Translate, don't improve. No added explanation, imagery, jokes or flourish; no trimming. Keep paragraphing, scene breaks and chapter titles' function.
- Don't localize the world. Invented currencies, foods and creatures keep their names. Don't let Earth animals or Earth religion slip in through target-language idioms (watch for idioms like "otro gallo cantaría" or "Schwein haben", and exclamations like "Dios mío" or "Gott sei Dank" where the source has none). Use the series' own oaths from the glossary.
- Canon that sounds wrong still stands (a sun that rises in the west, an odd calendar). Never "correct" it.

## 3. Where translation data lives

Per target language, where the house rules say (bible pages, or files such as `translation/<language>/`), so every session can read it:
- **Glossary** (termbase; built by translation-glossary)
- **Style guide** (built by translation-style-guide)
- **Pronunciation** (built by translation-pronunciation)
- **Decisions log** (dated rulings, wordplay and culture flag outcomes)
- **Standing rules** (one-time defaults decided once: variant, quote marks and dialogue punctuation, name handling, address defaults, italics, numbers; set up by translation-wordplay-flags)
- **Source map** (one row per translated scene: target chapter and scene | source chapter and scene | source version it was translated from | date translated)

If one doesn't exist yet, say so and offer to build it before translating. Keep a one-line status per language and book with the rulings (what is translated, reviewed, locked).

## 4. The translation target

- Each language gets its own copy of the book (its own files or document), which the author sets up or approves. If none exists, ask; never write a translation into the source book.
- The source book is the single source of truth. Mirror its structure: same chapters, same scene splits, same order. Chapter titles are translated through the glossary.
- Record every translated scene in the source map, with the source version it was translated from (a commit, a dated backup, a version number). Never put this in the book text. translation-consistency uses it to find translated scenes whose source has changed since.
- A published translation locks like its original. Its renderings then control later books in that language.

## 5. Markup and voice tags

- Keep all markup the manuscript uses: italics, bold, styled spans, paragraph styles, links, image lines (unchanged except alt text, which is translated).
- If the book uses audiobook voice tags (house rules), they wrap dialogue only: `["Line."]{voice="Name"}` becomes the same span around the translated line, with the target-language dialogue punctuation inside. The voice name never changes (it is a cast id, not text). Narration and speech tags stay outside the span.
- Per scene, the target must have the same number of voice-tagged spans in the same voice order as the source, unless a line is split or merged for grammar; note any such case.
- Before translating a whole book in a new language, translate one scene and check that the dialogue punctuation and tags come out right in the author's audiobook tool, if they use one. Record the result in the style guide.

## 6. Workflow: glossary first, then translate, review, approve

1. **Prepare.** Required before the first chapter of a book: the standing rules are complete, the glossary and style guide exist, and translation-wordplay-flags has swept the book and the author has ruled on every must-decide flag. If any of this is missing, stop and offer to do it; don't translate around it.
2. **Translate** with translate-chapter, scene by scene.
3. **Check** with translation-back-check (per chapter) and translation-consistency (per batch of chapters or per book).
4. **Report** findings as a report: numbered items running through it, each with chapter and scene, the source line, the current translation, the problem, and the proposed rendering in bold. Group as must fix / should fix / judgment call. Assumptions at the end.
5. **Approve and apply** as in editorial-house-rules: one at a time unless the author says "fix them all"; back up before the first edit; apply targeted edits.
6. **Record.** New terms go to the glossary, new style rulings to the style guide, decisions to the decisions log, status to the rulings.

## 7. Human review

A machine translation is a strong draft, not a publishable final. Recommend a native-speaker reader (of the chosen variant) before publication, and give them the style guide, glossary and decisions log. Their corrections are rulings like the author's: record them.
