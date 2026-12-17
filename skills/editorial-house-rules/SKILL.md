---
name: editorial-house-rules
description: Shared rules for every editorial pass on an author's books (canon sources, locked books, style rules, character voices, voice tags) and the find-report-approve-apply workflow. Load before any edit-pass skill.
---

# Editorial house rules

Every editorial pass skill (edit-pass-*) follows these rules. Read this before starting any pass. If something here conflicts with what the author says in the conversation, the author wins; record the new ruling where the house-rules file says rulings live.

## 1. Load context first

1. **Read the author's house-rules file.** It is usually `HOUSE_RULES.md` in the project folder or a document in the Claude Project (template: `templates/HOUSE_RULES.md` in this collection). It says where the manuscripts, series bible, rulings and metadata live, which books are locked, the series style rules, the character voices and the author's voice. If there is no house-rules file, ask the author for the essentials (where the manuscript is, which books are locked, style rules they care about) and offer to start one from the template.
2. **Read the rulings.** Earlier decisions live where the house rules say (project memory, a rulings file), including things the author said to LEAVE ALONE. Never re-flag something already ruled on.
3. **Read the series bible**, especially cast, places, timeline, world rules and pronunciation.
4. **Read the whole book** (or the chapters the author names) before judging anything.

## 2. Locked books

- A locked book is never edited. Its names and facts control; fix later books to match it.
- Check the house rules (and rulings) for lock dates before editing any book. A book whose lock date has passed is locked.

## 3. Canon and invention

- Never invent canon. If a fix needs a new fact (a place, a motive, a date, a rule of the world), ask the author, offer options, and mark it as a question, not a fix.
- Check direction, time of day and travel logic against the world rules, which may differ from Earth defaults.
- Book-specific canon lives in the bible and the rulings. Read it there; don't rely on memory of earlier sessions.

## 4. Series style rules

Apply the style rules in the house-rules file (capitalization of fixed names, numbers, dashes, quote marks, spelling variety, speech tags, words not to flag). Don't add style preferences of your own.

## 5. Character voices

The house rules' character notes are the baseline. For anyone not listed, the first book's portrayal is the baseline. Before "fixing" an odd construction in a character's speech, check the rulings: it may be deliberate.

## 6. Audiobook voice tags

If the house rules define a voice-tag format (for example `["Line."]{voice="Name"}` around dialogue only):
- When an edit touches tagged dialogue, keep the tag intact. New dialogue in a tagged book gets a tag.
- After a pass that changed dialogue, check that no dialogue is left untagged.

## 7. Workflow: find, report, approve, apply

1. **Find.** Run the pass over the whole book (or the chapters the author names).
2. **Report.** Write the findings as a report document in the place the house rules name (a Claude Doc, a Markdown file, or the reply). Use a numbered list whose numbers run through the whole report, so the author can say "do 3, 7 and 12". Each item gives: chapter and scene, a short quote of the current text in context, what's wrong in one or two sentences, and the proposed fix. Group by priority where it helps (must fix / should fix / optional or judgment call). Put an Assumptions section at the end for any reading you had to guess.
3. **Approve, one at a time.** Unless the author says "fix them all" (which approves the whole list), present each change on its own: the item number, the surrounding paragraph, and the new or changed text in **bold**. Wait for yes, a reworded version, or skip. Use their rewording exactly.
4. **Back up, then apply.** Before the first edit, make the backup the house rules describe (a commit, a dated copy, a version in the writing app). Apply small, targeted edits. Use a book-wide find-and-replace only for mechanical changes, and show a preview first. Never delete chapters or scenes without asking. If you can't write to the manuscript, give the author the exact changes to paste.
5. **Record.** Save where rulings live: the pass, the report link, the backup, what the author approved, what they rejected (so later passes don't re-flag it), and any new canon or style ruling.

## 8. Keep the author's voice

Fixes should sound like the author wrote them. Prefer the smallest change that solves the problem: a cut, a swapped word, one added sentence. Match the surrounding diction and sentence length. Don't polish, don't add flourish, don't introduce new imagery or metaphors the author wouldn't use. Keep the signature devices the house rules list, and never flag them.
