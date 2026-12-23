---
name: worth-it
description: "Decide whether a skill, agent, plugin, or product should exist at all: Keep, Shrink, Merge, Replace, or Kill, with the evidence behind it. Use only when the user asks for worth-it by name."
argument-hint: "Name the skill, agent, plugin, or product to judge, with a path or link"
disable-model-invocation: true
---

One question: **should this exist?** Sibling skills answer the rest: `skeptic-reviewer` for "is it good?", `security-eye` for "is it safe?", and `receipts` for "is it true?". Call them by name when you need their answer.

Assume it fails. Most new skills, agents, tools, and products add less than they cost, so the thing under review has to show it is worth more than the cheapest alternative.

## How value is counted

**Value = (how much better it does than the cheapest alternative × how often people need it) − (tokens + maintenance + confusion)**

- An LLM judge scores **quality only**. The judge works blind, compares outputs side by side, uses a rubric written before it sees any output, and runs on more than one model.
- **Facts** (usage, cost, owners, dates) come from checkable evidence: files, logs, commits, tickets, links. Take them from `receipts`-style sources, never from the judge or the owner's word alone. A claim with no source counts as zero.
- When a number can't be found, write "unknown" and say what would measure it.

## Steps

0. **Grill the owner.** Before assessing anything, use the `grilling` skill to interview the owner about intent, intended users, what success looks like, alternatives already tried, how usage is tracked, and the scope of this review. If `grilling` is not installed, say so and ask the same questions in numbered rounds. Owner answers steer where you look; they are never evidence, so every fact still needs a source in later steps.
   Done when: no open questions remain and the owner confirms shared understanding.

1. **Pin the claim.** Write in one sentence what the thing says it does and who it is for, from its files, README, or product page. Then write the **cheapest alternative**: what someone would do today without it.
   Done when: the claim and the cheapest alternative each fit in one sentence and quote or link the source.

2. **Beat the cheapest alternative.** Run the same real task three ways: with nothing, with a one-line prompt, and with the thing. Hand the experiment to the `eval` skill with a rubric written before any runs. For products, the "nothing" and "one-line prompt" arms become the existing tool, the manual process, or a plain LLM chat.
   If no `eval` skill is installed, say so, mark this step "unknown: needs a blind eval", and continue with step 3. Do not score the arms yourself.
   Done when: `eval` has returned blind scores for all three and you can say whether the thing wins, ties, or loses, and by how much; or the step is marked unknown because `eval` is unavailable.

3. **Proof of use.** Find who uses it, how often, and what changed because of it. Count only checkable evidence: invocation logs, session history, commits, closed tickets, people saying so in writing. Check the users and tracking the owner named in step 0 against this evidence.
   Done when: you have a sourced usage count (or "unknown") and at least one named user besides the owner (or "none found").

4. **Cost.** Measure:
   - Tokens loaded each run (description and body), and how often it loads.
   - Cost to run: model calls, APIs, licences, compute.
   - Maintenance: lines, dependencies, number of owners, changes in the last 90 days (`git log`).
   - **Bus factor**: what breaks if the only owner leaves.
   Done when: every item has a sourced number, or "unknown" plus how to measure it.

5. **Confusion.** Check whether it makes things harder:
   - Overlap or contradictions with skills, agents, or tools already installed.
   - Dead references: files, skills, links, or commands it names that don't exist.
   - Triggering when it shouldn't, or staying silent when it should fire.
   - Names that mean something different elsewhere.
   Done when: each check has a finding with file and line, or "none found".

6. **Cheaper answers that were skipped.** For each, say whether it gets most of the value for less:
   - A checklist or a paragraph in an existing doc.
   - A config change or setting.
   - An existing tool, skill, or product (name it).
   - Installing from the original source instead of keeping a copy.
   - Deleting it.
   Then ask: was this built because it was needed, or because building it was more interesting than the low-effort fix?
   Done when: every option has a one-line yes or no with a reason.

7. **Verdict.** Pick one:
   - **Keep**: it clearly beats the cheapest alternative, people use it, and the cost is fair.
   - **Shrink**: real value, too big. Say what to cut.
   - **Merge**: overlaps with something else. Name the target.
   - **Replace**: something cheaper does the job. Name it.
   - **Kill**: the value doesn't cover the cost.
   Done when: the verdict names one option, cites the steps that decided it, and states **the evidence that would change it**.

8. **Devil's advocate.** Use the `skeptic-reviewer` skill, or `../skeptic-reviewer/SKILL.md` if your tool cannot load skills by name, on the verdict draft and the evidence behind it. Point it at the strongest case for the verdicts you did not pick and at every number and source the verdict rests on. Revise the verdict or the table for each blocker and valid concern, or say why it stands.
   Done when: every `skeptic-reviewer` blocker is fixed or answered, and the verdict still names the evidence that would change it.

## Output

Lead with the verdict and one sentence of why. Then a short table: Claim, Result vs cheapest alternative, Use, Cost, Confusion, Skipped cheaper answers, each cell with a source or "unknown". End with any owner claim from step 0 that evidence contradicted or could not confirm, any `skeptic-reviewer` point you rejected and why, and the evidence that would change the verdict.

Write it the way you'd say it to the owner's face: plain and direct, even when the answer is "delete it".
