# Author skills for Claude

38 skills that help a fiction author with what happens after the first draft: editorial passes, release prep for KDP, translation, and drafting a short novella. They're written to be careful with your book: Claude finds and proposes, and you approve each change before anything in your manuscript is touched.

Everything specific to your series (which books are locked, your world's rules, your characters' voices, your pen names, your tools) lives in one file you write once: **`HOUSE_RULES.md`**. The skills read it before they start.

## What's included

**Editorial passes** (run one at a time, big to small, or all in order with `editorial-passes`)

| Skill | What it checks |
|---|---|
| `editorial-house-rules` | Shared rules and the find, report, approve, apply workflow every pass follows |
| `editorial-passes` | Runs the full sequence in order, or a subset |
| `edit-pass-developmental` | Story logic, stakes, arcs, agency, plants and payoffs |
| `edit-pass-save-the-cat` | The 15 Save the Cat beats against their % positions |
| `edit-pass-continuity` | Contradictions within the book, with earlier books and the bible |
| `edit-pass-structure` | Scene purpose, order, splits and merges, chapter openings and endings |
| `edit-pass-pacing` | Sags, rushes, repetition, number overload, hooks |
| `edit-pass-characterization` | Voice drift, out-of-character choices, knowledge slips |
| `edit-pass-show-dont-tell` | Named emotions and summarized moments that should be beats |
| `edit-pass-white-room` | Scenes with no sense of place |
| `edit-pass-transitions` | Jumps in time, place or topic with no bridge |
| `edit-pass-speech-attribution` | Unclear speakers, tag style, audiobook voice tags |
| `edit-pass-name-collisions` | Names that look or sound alike, across the series |
| `edit-pass-worldbuilding-rules` | The text against your world's standing rules |
| `edit-pass-britishisms` | British spelling and idiom in American-English prose |
| `edit-pass-audiobook-readiness` | Voice tags, pronunciations, print-only effects |
| `edit-pass-age-content-safety` | For books with sexual content: anything that could read as involving a minor, plus the 18+ note |
| `bible-sync` | Brings the series bible up to date after a book |
| `plants-payoffs-ledger` | A running ledger of setups and payoffs across the series |

**Release prep**

| Skill | What it does |
|---|---|
| `book-release-checklist` | Status table for one book, then runs whatever is missing |
| `book-prep-trim-size` | Print trim matches your standard; flags the spine change |
| `book-prep-matter-check` | Front and back matter, ISBNs, Also By lists per pen name |
| `book-prep-keywords` | 7 KDP keyword phrases that follow Amazon's rules |
| `book-prep-kdp-categories` | 3 categories per format, checked against current KDP paths |
| `book-prep-description-blurb` | Store description and back cover blurb, spoiler-safe |
| `book-prep-before-you-go` | The end-of-book page: review ask, newsletter, next book |
| `release-newsletter` | Release-day email, created as a draft in Kit or MailerLite if connected |
| `launch-social-posts` | A launch week of posts, saved to Buffer or similar if connected |

**Translation** (glossary first, then translate, then check)

| Skill | What it does |
|---|---|
| `translation-house-rules` | What never changes, where translation files live, the workflow |
| `translation-language-notes` | Spanish and German: punctuation, address, capitalization, false friends |
| `translation-wordplay-flags` | Puns, name clashes and culture traps to decide before translating |
| `translation-glossary` | One fixed rendering per name and invented term |
| `translation-style-guide` | Register, tú/usted and du/Sie per character pair, each voice |
| `translation-pronunciation` | Pronunciation guide for a narrator in the target language |
| `translate-chapter` | Scene by scene, against the glossary and style guide |
| `translation-back-check` | Blind back-translation to catch drift and omissions |
| `translation-consistency` | Terms, address forms and voices across chapters and books |

**Drafting**

| Skill | What it does |
|---|---|
| `save-the-cat-novella` | Plans and drafts a ~25,000-word novella on the Save the Cat beats, leaving marked placeholders for scenes you write yourself |

## Getting started

1. **Install the skills.**
   - **Claude Code:** `/plugin marketplace add derekwhittom/author-skills`, then `/plugin install author-skills@author-skills`.
   - **Claude apps (claude.ai, desktop):** zip a skill's folder (for example `skills/edit-pass-pacing/`) and upload it in Claude's skills settings. Repeat for each skill you want, and always include `editorial-house-rules` (and `translation-house-rules` for translation).
2. **Write your house rules.** Copy `templates/HOUSE_RULES.md` into your project (as `HOUSE_RULES.md` in your project folder, or as a doc in your Claude Project) and fill it in. `examples/the-glass-tide/HOUSE_RULES.md` shows a completed one for an invented fantasy series.
3. **Ask for a pass.** For example: "Run the continuity pass on Book 2", "Do the release checklist for Salt and Signal", or "Build the Spanish glossary for the series".

## How the skills behave

- **Nothing changes without your yes.** Each pass writes a numbered report first. You approve items one at a time, or say "fix them all".
- **Backups first.** Before the first edit, Claude backs up the way your house rules say (a git commit, a dated copy, your writing app's version history).
- **Locked books stay locked.** Published books are never edited; later books are fixed to match them.
- **No invented canon.** When a fix needs a new fact, Claude asks and offers options.
- **Your rulings stick.** Decisions are recorded where your house rules say, so the same question isn't asked twice.
- **Any manuscript format.** Markdown files, Word documents, Google Docs, or a writing tool with a Claude connector. If Claude can't write to your manuscript, it gives you the exact changes to paste.

## A note on the age and content-safety pass

`edit-pass-age-content-safety` exists to keep books with adult content clear of anything that could read as sexual content involving a minor, which retailers remove and which no story needs. Its KDP advice reflects the guidelines at the time of writing; check KDP's current content guidelines before you publish.

## License

MIT. See [LICENSE](LICENSE).
