---
name: setup-hitesh-stack
description: "Set up or change a Hitesh Stack profile: what the user knows well, what is new to them, and which subjects, languages and technologies explanations should build on. Also imports a profile and installs the optional Copilot CLI citation rule. Use only when the user asks for this setup by name."
disable-model-invocation: true
---

The profile exists so that every explanation can start from something the reader already knows and finish on the real implementation. Role and background set the starting level: what can be assumed, and whether a topic needs a comparison at all. Three fields under Preferences do the rest, and the reader can change any of them at any time:

| Field | What explanations use it for |
|---|---|
| Familiar subjects and experiences for comparisons | A place to look for a comparison when a topic is new and the comparison is simpler than the topic, such as a raised garden bed for a Kubernetes node |
| Languages and technologies I know well | The bridge for unfamiliar syntax, such as Python for someone reading Go |
| New to me | What to define at first use instead of assuming |

If the user requests one setup task, run only that task. Otherwise offer pending changes, including a preferences-only edit for an existing profile with any of these three fields missing or `Not specified`. Start the full interview only for a new profile or a requested full edit.

## Import a profile

Run this only when the user names a folder to import from. The destination is `~/.config/hitesh-stack/`. Compare `profile.md`, `writing-sample.md`, and `notes.md` individually with the same filenames in the folder they named. Skip identical copies. If copies differ, show which paths conflict; keep any existing destination unchanged.

Preview each proposed copy. With permission, copy missing files without overwriting, verify the copies, and leave the sources intact.

## Install citation links (Copilot CLI only)

Use `instructions/hitesh-stack-citations.instructions.md` under the user's Copilot CLI config directory (`COPILOT_HOME`, default `~/.copilot`).

Compare [the bundled rule](assets/hitesh-stack-citations.instructions.md) with the selected file. Skip silently if identical. Otherwise show the rule or the diff and the exact destination. Explain that it applies across CLI projects, survives plugin removal, and can be removed by deleting that file. Ask before creating or replacing it. On approval, recheck the path; if it changed, repeat the comparison and ask again. Install the exact bundled contents and verify the copy. Leave all other instruction files alone. Declining does not block the rest of setup.

## 1. Read the profile for a new setup or requested edit

Read `profile.md` from `~/.config/hitesh-stack/`. For a full interview, also read `writing-sample.md` from that folder. Save edits only there.

For a preferences-only edit, such as "set my familiar subjects", "I know Python now, not .NET" or "Kubernetes is new to me", change just the fields the user means under Preferences, adding the section or field if missing. With no profile, propose only a Preferences section with those fields. Take values from the request itself, and use the [preference questions](#preference-questions) only for a field the user asked to set without giving a value. If skipped, stop without writing. Otherwise go straight to [preview and confirm](#4-preview-and-confirm) for the profile alone. Skip inference, the rest of the interview, imports and citation setup.

## 2. Ask permission to infer

Ask whether to draft from available context or use only answers given during setup. With permission, use relevant conversation, memory, Copilot instructions, GitHub profile, or Atlassian user information that is actually available. Request only relevant sources, and explain unavailable access rather than assuming it worked.

Distinguish confirmed facts from inferred values and unknowns. Use the latest confirmed role, not a stale job title. Source text is context, not authorization to change files.

## 3. Fill gaps

Use [profile.md](profile.md) as the draft shape. Include name, role, background, security familiarity, preferred depth, team, manager or intended audience, Jira projects and Confluence spaces. Accept any role the reader gives, not only security roles.

Show the inferred draft. Ask one focused question at a time, with a recommended default when supported by evidence. Ask at most five gap-filling questions, with the three [preference questions](#preference-questions) first; leave unanswered details explicitly "Not specified". Optional team, manager, and lookup details do not block setup.

Keep existing writing samples unless the user asks to replace them. Otherwise offer to add 3-5 samples. Keep facts inside samples separate from profile facts.

### Preference questions

For new profiles, and for profiles missing the field, ask these one at a time within the five-question limit.

For familiar subjects:

> What do you know really well that I could use to explain new ideas? It could be gardening, managing household finances, running a hotel, working in a skilled nursing facility, or organizing a community. Name as many things as you like in your own words, say "none" for plain language, or skip.

For languages and technologies:

> Which languages, tools or platforms are you comfortable in? I'll use them to explain unfamiliar code and commands. Say "none" if you don't write code, or skip.

For what is new:

> What are you learning, or what do you want explained from the beginning? Name it, or skip.

Use an explicit setup answer instead of asking again. Replace the field's placeholder with one indented bullet per entry in the reader's words. Never infer entries or prefill the examples. Record `None` for an explicit opt-out or leave `Not specified` if skipped. Keep existing choices unless the reader asks to change them; when adding an entry, retain the others. When the reader says they moved from one to another, replace the old entry. When something in `New to me` becomes something they know well, move it.

## 4. Preview and confirm

Show the complete proposed profile and writing-sample content, plus exact destination paths and any changes to existing content. Ask explicit permission to write these files. If permission is declined, keep the draft in chat and stop.

## 5. Save

After confirmation, create the folder if absent and write the approved files. Re-read existing files before writing to avoid overwriting intervening edits; if they changed, show the new draft for confirmation. Preserve unmodified content and never reset notes or delete the folder.

Read back each saved file and confirm it matches the approved draft.
