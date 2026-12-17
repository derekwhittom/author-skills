---
name: translation-pronunciation
description: "Adapt a book's audiobook pronunciation guide for a narrator or voice engine in another language: how each kept name and invented word should sound in the target language."
---

# Pronunciation guide adaptation

Load translation-house-rules and the target language's section of translation-language-notes first.

## 1. Collect

- The source-language guide: the audiobook pronunciation guide (if any) and the bible's pronunciation page. Note which entries are confirmed by the author and which are guesses.
- Every name and invented word kept as is in the target glossary (translated terms are read as normal target-language words and need no entry unless they are unusual).
- Respellings and renames ruled in the decisions log.

## 2. Decide each entry

The default is to keep the author's intended sound, expressed with the target language's sounds:
- Map English sounds the target language lacks to the nearest native ones (for example English /θ/, /æ/, /ʌ/, /dʒ/ for Spanish; /θ/, /w/, /dʒ/ for German), and keep the stress where the author puts it.
- Where a target narrator will misread the spelling (Spanish J, German W, V, Z, S), the entry must say so explicitly.
- If keeping the English sound makes a name awkward or comic in the target language, raise it through translation-wordplay-flags rather than changing it here.
- Note names that now sound alike in the target language even though they don't in English.

## 3. Write the guide

For each entry: the word, IPA, a sounds-like respelling in target-language spelling (e.g. an English J sound written "Y" in Spanish, "Dsch" in German), stress, and status (confirmed / guess). Write it to the language's pronunciation file (translation-house-rules §3) and present it to the author. Only entries the author confirms go into the target audiobook's pronunciation settings. Never mark a guess as confirmed.

## 4. Test

If the audiobook tool can export a lexicon or SSML script, export one chapter with many names and check the entries come through. If a voice engine is in use, note any word it still mispronounces and the respelling that fixes it, and log it.

## 5. Narrator notes

Add a short note for a human narrator: the language variant, any English-derived names that keep English sounds on purpose, and the voice cast mapping (voice names stay the same as the English cast).