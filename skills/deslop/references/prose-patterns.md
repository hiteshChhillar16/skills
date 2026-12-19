# Prose patterns

Each rule names a tell and its fix. Fix a span only when it matches a rule; the light-touch rules in [`../SKILL.md`](../SKILL.md) still bind every fix.

## Content

1. **Superficial -ing tails.** A clause like "..., highlighting / ensuring / reflecting / showcasing / fostering ..." tacked on to sound significant. Delete it. If it carries a real fact, make that fact its own sentence.
2. **Vague attributions.** "Experts believe", "Industry reports suggest", "Some critics argue". Name the source when the text already has it; otherwise delete the attribution. Never invent a source.
3. **Generic conclusions.** "The future looks bright." Cut it, or replace it with a specific plan or fact the text already states.
4. **Feelings instead of mechanisms.** "SQL you can read" or "types that follow your schema" names a feeling. Name the mechanism instead, using what the text already says: "`.toSQL()` returns the exact string sent to the database." A sentence that could appear unchanged in another project's docs and carries no fact gets cut.

## Words

5. **AI vocabulary and inflated words.** additionally, crucial, delve, enduring, enhance, foster, garner, interplay, intricate, landscape (abstract), pivotal, showcase, tapestry, testament, underscore, vibrant; utilize, leverage, facilitate, numerous. Use the plain word: "use", "help", "many", "important".
6. **Abstract metaphor nouns.** substrate, wedge, vector, locus, vantage, nexus, primitive, harness, surface, bedrock, scaffolding, modality, paradigm, gold-plating, ratchet, evacuate, endgame, north star, flywheel. Pick the concrete word: "substrate" becomes "base", "wedge in" becomes "add", "evacuate" becomes "move out", "ratchet" becomes "a limit that only tightens". Keep a term of art the field uses literally: "attack surface", "attack vector", "cryptographic primitive".
7. **Fancy ways to say "is".** "serves as", "stands as", "boasts", "features". Write "is" or "has".
8. **Filler phrases.** "In order to" becomes "to". "Due to the fact that" becomes "because". "It is important to note that" goes.
9. **Stacked hedging.** "could potentially possibly be argued that it might" becomes "may". Keep one hedge where the uncertainty is real.
10. **Adverb crutches.** "runs quickly" becomes "is fast"; "significantly improves" becomes the measured delta when the text has it, or "improves" when it does not.

## Sentence shape

11. **"Not just X, but Y."** State the point directly.
12. **Forced threes.** Ideas padded into groups of three. Use the natural number.
13. **Synonym cycling.** "protagonist", "main character", "central figure" in one paragraph. Pick one name and repeat it.
14. **False ranges.** "from X to Y" where X and Y are not on one scale. List the items.
15. **Dense sentences.** If the reader must backtrack to parse it, split it or drop clauses. One idea per sentence.
16. **Passive voice.** "queries are validated" becomes "the compiler validates queries" when the text names the actor. Passive stays when the actor is unknown or irrelevant.
17. **Mannered prose.** Aphorisms ("wire it or delete it"), rhetorical fragments, personified code ("the plan holds it"), figurative verbs ("rides along"). Say it literally: "a dial worth turning" becomes "a parameter worth varying".
18. **Over-compression.** Dropped articles, verbless fragments, arrows, and abbreviations the reader must decode. "Parser rejects bad date → exit 2, no write" becomes "The parser rejects a bad date, exits with code 2, and writes nothing."

## Punctuation and formatting

19. **Em dashes.** Replace each with a period or a comma, restructuring the sentence if needed. Swapping in an en dash, hyphen, or parentheses still counts as the tell.
20. **Colon as connector.** A colon before a list or example is fine. A mid-sentence colon joining two clauses ("If you're coming from X: instead of A, you do B") becomes a plain sentence.
21. **Bold overuse and inline-header lists.** Unbold proper nouns and acronyms. A bold label plus colon that restates its line ("**Performance:** Performance improved...") becomes prose. A bold lead-in ending in a period, followed by new detail, is fine.
22. **Mechanical tells.** Title Case headings become sentence case. Decorative emojis in headings and bullets go. Curly quotes become straight quotes.

## Chat artifacts

23. **Chatbot and sycophantic phrases.** "I hope this helps!", "Let me know if...", "Certainly!", "Great question!", "You're absolutely right!", "Found the smoking gun!" Delete them and answer directly.
