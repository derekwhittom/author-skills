# House rules: The Glass Tide

<!-- A filled-in example for an invented fantasy series by an invented author, Jo Calder.
     None of these books or people are real. -->

## 1. Where things live

- **Manuscripts:** `books/<book-number>-<slug>/` in this project, one Markdown file per chapter (`ch01.md`, `ch02.md`, ...). A scene break is a line with `* * *`.
- **How edits are applied:** edit the chapter files directly, after approval.
- **Backups before edits:** `git commit -am "before <pass> on Book <n>"` before the first change of each pass.
- **Series bible:** `bible/` folder: `cast.md`, `places.md`, `timeline.md`, `world-rules.md`, `pronunciation.md`.
- **Rulings and notes:** `RULINGS.md`, newest first, one dated line per ruling.
- **Book metadata:** `books/<n>-<slug>/metadata.md` (title, subtitle, description, back cover copy, keywords, also-by, about the author, ISBNs, Before You Go text).
- **Reports:** Markdown files in `reports/`, named `<date>-<book>-<pass>.md`.

## 2. Books and locks

| # | Title | Status | Locked? |
|---|---|---|---|
| 1 | The Drowned Ledger | published 2025 | locked |
| 2 | Salt and Signal | in edits | locks on 2027-03-01 |
| 3 | The Last Lantern | drafting | no |

## 3. Pen names and branding

| Pen name | Genres | Newsletter | Keep separate from |
|---|---|---|---|
| Jo Calder | fantasy | https://example.com/jo/subscribe | J.C. Lake |
| J.C. Lake | contemporary romance (18+) | https://example.com/jc/subscribe | Jo Calder |

The two names never share an Also By list, a newsletter or cross-links.

## 4. Canon and world rules

- Harrowmere has two moons; tides come every nine hours, not twice a day. (search: tide, moon, high water)
- There are no horses or cattle. Beasts of burden are tarrocks; milk comes from goats. (search: horse, cow, cattle, ox, saddle, milk)
- Money: one crown = twelve skellings. Nobody uses "dollars", "pounds" or "coins" as a unit. (search: coin, crown, skelling, pound)
- Glass tide magic only works within sight of the sea, and every use costs the user a memory. (search: glass, tide-work, remember)
- Ostria is landlocked: no ports, ships or quays there. (search: Ostria, port, ship, quay, harbor)

## 5. Series style rules

- "the Salt Court" (lowercase "the" mid-sentence); "the Tidewrit" (the law book) is always capitalized.
- Spell out numbers of things: "three hundred skellings", not "300 skellings".
- American spelling. Em dashes, no spaces.
- Plain speech tags (said, asked). No tag adverbs; no gesture clauses hung on tags.
- "Quay" and "wharf" are interchangeable in Harrowmere; don't flag them.

## 6. Character voices

- **Teo Marrow** (first-person narrator): dry, understated, short sentences. Book 1: "The ledger was wet. So, it turned out, was the man holding it."
- **Captain Isolde Venn:** formal, no contractions, never swears.
- **Pell** (dockside fixer): fast, slangy, drops subjects ("Saw him. Didn't like him.").
- For anyone else, Book 1's portrayal is the baseline.

## 7. The author's voice

- Keep the "turn" sentence: a plain statement followed by a deflating second clause. Never flag or thin it out.
- Keep flat emotional lines ("That was bad."). Don't upgrade them.
- Trim "let out a breath" and "stared at" to the Book 1 rate, not to zero.
- Never add similes about glass or water; the series overused them in Book 1 drafts.

## 8. Audiobook voice tags

- Dialogue only: `["Line."]{voice="Name"}`. Narration is untagged.
- Unnamed speakers: `voice="Minor"`. Quoted signs or words in narration: `voice="Narrator"`.

## 9. Publishing defaults

- **Print trim size:** 6 x 9 in.
- **Stores:** KDP (ebook in KDP Select), paperback on KDP and IngramSpark.
- **Email platform:** MailerLite. **Social scheduler:** Buffer.
- **Before You Go page:** thank-you, review link, newsletter with the free prequel novella, next book link. No Also By list there.

## 10. Translation

- **Spanish:** neutral Latin American (ustedes, no vosotros).
- **Glossaries and style guides:** `translation/<language>/glossary.md`, `style-guide.md`, `standing-rules.md`, `decisions.md`, `source-map.md`, `pronunciation.md`.
