# Hitesh Stack

AI can explain any file to you, and you can still be unable to question it. It can also tell you the work is done when it isn't. These skills are for the person who has to answer for the result.

Read it from the bottom up. Apart from Build, each step is a question to answer before you move on:

<img src="assets/hitesh-stack.svg" width="100%" alt="The Hitesh Stack drawn as a stack of six pancakes, from bottom to top. Ask: Did it get what I meant? (in-your-own-words). Understand: Could I question this? (explain, teach-in-phases, walk-me-through, bro). Build: Your agent does this part. (no skill here). Prove: Is it really done? (receipts). Review: What will my team find? (skeptic-reviewer). Write: Would I say it like this? (writing-style-adapter, deslop). Change one and everything on top is remade.">

[Addy Osmani's map](https://github.com/addyosmani/agent-skills) shows what the agent does at each step, and it gave me the idea. This one shows what you need to know.

| Step | Skill | What it does |
|---|---|---|
| Ask | [in-your-own-words](skills/in-your-own-words/SKILL.md) | Plays your request back, with its guesses marked, so you can correct it early |
| Understand | [explain](skills/explain/SKILL.md) | Shows the real lines and sorts each part into forced or chosen |
| | [teach-in-phases](skills/teach-in-phases/SKILL.md) | Uses the same method, one idea per turn, for a topic that is new to you |
| | [walk-me-through](skills/walk-me-through/SKILL.md) | Covers a whole PR, file or design in one response |
| | [bro](skills/bro/SKILL.md) | Gives you the point in about half the words |
| Build | None | Your agent does this part. [Addy Osmani](https://github.com/addyosmani/agent-skills) and [Matt Pocock](https://github.com/mattpocock/skills) have skills for it |
| Prove | [receipts](skills/receipts/SKILL.md) | Finds evidence for each claim, then tries to knock it down |
| Review | [skeptic-reviewer](skills/skeptic-reviewer/SKILL.md) | Labels every problem BLOCKER, VALID or PICKY before your team sees it |
| Write | [writing-style-adapter](skills/writing-style-adapter/SKILL.md) | Drafts in your voice from a writing sample |
| | [deslop](skills/deslop/SKILL.md) | Removes the signs of AI writing from text and code |

Two skills sit outside the steps. [see-it-through](skills/see-it-through/SKILL.md) carries one ticket from Understand to posted and stops for you between phases. [worth-it](skills/worth-it/SKILL.md) asks whether a skill, tool or product should exist at all.

## Forced or chosen

This is the idea behind `explain`. **Forced** means there is no other way to do it. A Dockerfile has to copy the source before the line that builds it. **Chosen** means there was another way, so you can ask why this one was picked. Copying the package list first is a choice: it keeps the restore cached.

## Install

A plugin updates itself. The `skills` CLI copies editable files that you update by hand. Pick one per agent; installing both gives you every skill twice. The skills call each other, so install them as a set.

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add hiteshChhillar16/skills
claude plugin install hitesh-stack@hitesh
```

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong></summary>

```bash
copilot plugin marketplace add hiteshChhillar16/skills
copilot plugin install hitesh-stack@hitesh
```

</details>

<details>
<summary><strong>Gemini CLI</strong> (manual updates)</summary>

```bash
gemini skills install https://github.com/hiteshChhillar16/skills.git --path skills
```

Re-run to update.

</details>

<details>
<summary><strong>Any other agent, or editable files</strong> (manual updates)</summary>

```bash
npx skills@latest add hiteshChhillar16/skills            # all skills
npx skills@latest add hiteshChhillar16/skills --list     # browse first
```

</details>

Then run `/setup-hitesh-stack` once. It writes a short profile to `~/.config/hitesh-stack/` (your role, background, preferred depth and what you know), optionally saves a writing sample, and on Copilot CLI can install a citation rule. Every skill works without a profile; the profile just makes explanations and drafts fit you.

### Explanations that start from what you know

Setup asks what you know well, which languages and technologies you are comfortable in, and what is new to you. The explaining and teaching skills first judge how much of the topic you already hold. If you know the ground, you get the whole thing in plain terms. If it is new, they start from a picture that is simpler than the topic, then show the real implementation beside it. A gardener learning Kubernetes might hear that a node is a raised bed and pods are the plantings sharing its soil, then see the real `kubectl` output with the same parts named.

Change it whenever you like:

```text
/setup-hitesh-stack set my familiar subjects to farming and cooking
/setup-hitesh-stack I'm comfortable in Python now, not .NET
/setup-hitesh-stack Kubernetes is new to me
```

You can also override it for one conversation by asking, for example "explain this with farming".

## Fill in your own organisation

`see-it-through` ships with two reference templates, [lookups.md](skills/see-it-through/references/lookups.md) and [domain.md](skills/see-it-through/references/domain.md). Fill in your Jira site and project, Confluence space, repos, scanner and approval process. The method works without them, but precedent search and lane checks get much better with them.

## Works well with

A few skills name skills that live elsewhere. Each one carries on without them:

- `worth-it` interviews the owner through a `grilling` skill. [Matt Pocock's `grilling`](https://github.com/mattpocock/skills) fits.
- `worth-it` and `see-it-through` can hand security judgments to a `security-eye` skill, which is not published yet.

`in-your-own-words`, `worth-it` and `setup-hitesh-stack` are meant to run only when you ask for them by name. Claude Code reads that from `SKILL.md` and Codex from `agents/openai.yaml`. A tool that supports neither may start one by itself.

## Licence

[MIT](LICENSE)
