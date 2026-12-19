# Hitesh Stack

Agent skills I use every day as a security and platform engineer: explaining systems, teaching them in phases, proving work is really done, reviewing before I share, and writing like a person instead of a chatbot.

The skills are small and work together. `explain` holds the explanation method, and the teaching and review skills call it. `receipts` checks claims, and the reviewing skills call it. `deslop` cleans prose, and the writing skills call it. Install them as a set.

## Install

A plugin updates itself. The `skills` CLI copies editable files that you update by hand. Pick one per agent; installing both gives you every skill twice.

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

Then run `/setup-hitesh-stack` once. It writes a short profile to `~/.config/hitesh-stack/` (your role, background, preferred depth, and subjects you know well for comparisons), optionally saves a writing sample, and on Copilot CLI can install a citation rule. Every skill works without a profile; the profile just makes explanations and drafts fit you.

## Skills

### Understand

| Skill | What it does | Use when |
|---|---|---|
| [explain](skills/explain/SKILL.md) | Explains through one concrete case, in the order things really happen, with the hard part and the trade-off | "How does this work?", "why is it like this?", comparisons |
| [teach-in-phases](skills/teach-in-phases/SKILL.md) | Teaches one idea per turn from a numbered map, and waits for you | "Teach me", "help me understand", onboarding |
| [walk-me-through](skills/walk-me-through/SKILL.md) | A full walkthrough of a PR, file, design or article in one response, with alternatives and a recommendation | "Walk me through this PR" |

### Check

| Skill | What it does | Use when |
|---|---|---|
| [receipts](skills/receipts/SKILL.md) | Proves each claim or acceptance criterion with evidence gathered in the session, tries to knock each one down, then gives a verdict | "Is this actually done?", "prove it" |
| [skeptic-reviewer](skills/skeptic-reviewer/SKILL.md) | Blunt infra and security review, every comment labelled BLOCKER, VALID or PICKY | Before you share a PR, runbook, config or design |
| [worth-it](skills/worth-it/SKILL.md) | Decides whether a skill, agent, plugin or product should exist: Keep, Shrink, Merge, Replace or Kill | `/worth-it <thing>` |

### Do

| Skill | What it does | Use when |
|---|---|---|
| [see-it-through](skills/see-it-through/SKILL.md) | Carries one work item from understanding to posted, stopping for you between phases | "See it through", "work this ticket" |

### Write

| Skill | What it does | Use when |
|---|---|---|
| [deslop](skills/deslop/SKILL.md) | Removes AI tells from code or prose with a light touch | "Deslop this" |
| [writing-style-adapter](skills/writing-style-adapter/SKILL.md) | Drafts or rewrites text in your own voice from a writing sample | "Write this like me" |
| [bro](skills/bro/SKILL.md) | Restates the last answer bluntly, in half the words | `/bro` |
| [in-your-own-words](skills/in-your-own-words/SKILL.md) | Plays back what you asked for so you can catch missing context | `/in-your-own-words` |

### Setup

| Skill | What it does |
|---|---|
| [setup-hitesh-stack](skills/setup-hitesh-stack/SKILL.md) | Creates or edits your profile and installs the optional citation rule |

## Fill in your own organisation

`see-it-through` ships with two reference templates, [lookups.md](skills/see-it-through/references/lookups.md) and [domain.md](skills/see-it-through/references/domain.md). Fill in your Jira site and project, Confluence space, repos, scanner and approval process. The method works without them, but precedent search and lane checks get much better with them.

## Works well with

A few skills name skills that live elsewhere. Each one carries on without them:

- `worth-it` interviews the owner through a `grilling` skill. [Matt Pocock's `grilling`](https://github.com/mattpocock/skills) fits.
- `worth-it` and `see-it-through` can hand security judgments to a `security-eye` skill, which is not published yet.

## Licence

[MIT](LICENSE)
