---
name: see-it-through
description: "Carry one work item from understanding to posted, stopping for the user between phases. Use for a Jira ticket, task, or 'see it through'/'work this ticket'."
---

Read `profile.md` from `~/.config/hitesh-stack/`. If no profile exists, continue with the current request. Use the profile's role to decide how much teaching goes with the answer.

Use the `explain` skill before writing the answer; it owns the explanation style, and this skill owns the flow. Wherever this skill names another one and your tool cannot load skills by name, read `../<name>/SKILL.md`.

**Topic file.** Work from `<topics>/<ITEM>.md`, where `<topics>` is the topics folder in the profile (default `~/topics`) and `<ITEM>` is the Jira key or a short kebab-case slug. At the start, read it if it exists. If it is missing, create it with five sections: Goal and done-condition, Decisions, Status, Open questions, Links. At the end of each phase and at finish, update it in that format: replace Status, add Decisions with why, update Open questions and Links, add a dated Log line. Save generated files under `<topics>/<ITEM>/`.

**Phases.** Understand → work → review → post. Stop at the end of each phase, give a short summary, and wait for the user before the next one.

## 1. Understand

Read primary sources before forming any opinion. Run independent lookups in parallel. Commands, IDs, and repo names for your tracker, scanner and PR gate are in [lookups.md](references/lookups.md). Ask for the item or missing access when they block a lookup; never invent evidence. Read `notes.md` from the same profile folder if it exists for personal precedent, and verify it against current sources.

1. **The item**: summary, description, labels, status, parent, links, every comment.
2. **The artifact it points at**: the PR (diff, checks, reviewers, bot comments), the scanner finding, the scan exception or exclusion, the doc, the config file. Read the diff itself, not the PR description.
3. **The code or system involved**: read the relevant lines on the default branch, plus their neighbours. For a finding, note line drift since the scan.
4. **The process docs**: relevant Confluence spaces and repo docs. Prefer the newest decision page over older how-to pages.
5. **Precedent**: similar items in the same Jira project from the last 90 days. Read the closing comments to learn what the team approved, rejected, or redirected, and why.
6. **The mechanism**: when a config change is involved, trace what actually executes it (workflow, Terraform module, service) far enough to know whether the change will do what the requester thinks.

Before proposing a change, answer two questions from that evidence:

1. **Does this step need to exist?** Before automating it, check whether removing it still meets the requirement and preserves necessary controls. If the current system already meets the goal, recommend no change and cite the evidence.
2. **What can we reuse?** Look for an existing implementation before adding another. Choose the smallest change that meets the goal without breaking other users. Add a new abstraction only when a concrete requirement rules out simpler options.

Then sort what you found into four boxes, each item one plain sentence:

- **Known knowns**: proven by evidence you read.
- **Known unknowns**: specific questions, each with who or what can answer it.
- **Unknown knowns**: knowledge the org or reader already holds that the item is not using.
- **Unknown unknowns**: where they hide, and the habit that shrinks them.

Then pick the branch. The item takes the **security branch** when its requested outcome is a security judgment: reviewing a scanner finding, a scan exception or exclusion, a risk acceptance, or whether a change or system is safe. An item that asks you to build or change something stays on the plain branch, even with a Jira key in a security project or a security label.

Done when every claim you plan to make has a file, line, page, ticket, or log behind it, or is marked unverified, and the phase summary names the branch and why.

## 2. Work

**Security branch.** On the security branch, use the `security-eye` skill before writing the outcome and ask for a **handoff**. If it is not installed, say so, answer the questions under Findings and exceptions yourself, and mark the judgment as not independently reviewed. Give it the scoped question (the one decision this item needs), the evidence and links from Understand, and the four boxes. Use its verdict, findings, and open questions in the outcome below and in [Security branch](#security-branch); `security-eye` owns the security judgment, so don't judge it again here.

If research during Work turns the needed outcome into a security judgment on a plain-branch item, stop before drafting. Tell the user what changed and wait for them to confirm the scope, then take the security branch for that question alone.

Do the work or write the answer, in this order:

1. **Outcome or verdict** as the opening sentence.
2. **What the evidence shows**, with the smallest real fragment and its `file:line` or link.
3. **The four boxes.**
4. **Precedent**: what the team did on similar items, by key.
5. **Next steps**: list only actions needed for the outcome. Suggest a broader fix separately only when evidence shows it would prevent material risk or repeated work.
6. **Draft reply** for Jira or the PR. Use the `writing-style-adapter` skill for this draft only.

**Findings and exceptions.** For a scanner finding or a scan exception or exclusion, run each finding through these questions in order, each answer citing evidence:

1. **Is it still real?** Does the flagged code still exist as scanned?
2. **Does the justification match the code?** Look hardest at paths the requester did not mention (offline, error, cached, admin, deep link).
3. **Is the scope narrow?** One repo, one file, one finding. Flag duplicates and repo-wide rules.
4. **Is it in the right lane?** Secret, CVE (SCA), SAST, IaC, and image each have their own process; see [domain.md](references/domain.md).
5. **Will the mechanism honour it?** A merged exclusion that matches nothing is a silent no-op that still carries your approval.
6. **Is there a cheap fix?** A fix beats an exclusion. Name it concretely.
7. **What does precedent say?** Align with the closest past item, or say why this one differs.

Give each finding its own outcome (fix, exclude with conditions, send back, or reject) plus the evidence for it.

Mark every inference as "likely" or "I think", and every assumption as "I'm assuming". Close by listing what was not checked.

## 3. Review

Run these in order; each step works on the output of the one before:

1. **Receipts.** Use the `receipts` skill on the claims in the outcome: the verdict, each finding's outcome, and every "done", "fixed", "merged" or "deployed". Reuse evidence already marked Seen for claims that have not changed. A claim it marks unproven becomes `unverified` in the answer, or comes out. A claim it marks disproven comes out, and you tell the user what contradicts it.
2. **Done-gate.** Run the Done-gate section of `skeptic-reviewer`: proof, deploy path, placement and links, environment gotchas. Give each item its evidence, `unverified`, or `not applicable` with the reason. Any `unverified` item blocks the post until the user checks it.
3. **Deslop.** Use the `deslop` skill in prose mode on any text going to Jira, Confluence, a PR or a commit. It runs last, so nothing edits the text after it.

**Reopen.** If any step before `deslop` turns up a security question that would change the outcome, stop at that step. Tell the user and wait, as at any phase boundary. Then go back to Work's security branch with that question alone, even when Understand picked the plain branch. After Work, run this phase again from step 1 on the revised outcome.

## 4. Post

Take actions that change shared state (Jira comments, transitions, PR reviews, merges, Confluence edits) only when the user asks; draft them otherwise. Call `visualize` only when a decision depends on a picture.

When the item teaches something durable (a process decision, a tool gotcha, a precedent pattern), propose a note for `~/.config/hitesh-stack/notes.md` with its source and write it only after permission. Read existing notes first; replace stale claims rather than appending contradictions.

## Security branch

Use this section when Understand picked the security branch, or Work or Review switched to it for a security question.

**Verdict.** Take the judgment from the `security-eye` handoff. For each finding, answer **Who is the attacker?** from its attacker paths: one sentence on who they are, what they can touch, and what they gain. "Nobody gains anything" usually means false positive. Give each finding a disposition: approve, approve with conditions, send back, or reject, citing the `security-eye` evidence. Add a **Terms** table for every acronym, tool, team, or label used.

**Teach-back.** Fit it to the reader's role. For non-security roles, offer one optional question on the decision or user impact. For security reviewers, or on request, ask one round of four or five questions covering the picture, the verdict, the attacker, the lane or mechanism, and a realistic curveball. Hold the answers back, grade each **solid**, **partial**, or **miss**, re-pitch misses with `explain`, and follow up on misses only. Stop when every layer is solid, after three rounds, or when the reader says stop. Ask about reasoning, never trivia like rule IDs.
