---
name: setup-hitesh-stack
description: "Set up a Hitesh Stack profile, import older settings, or install the optional Copilot CLI citation rule."
disable-model-invocation: true
---

If the user requests one setup task, run only that task. Otherwise offer pending changes, including a comparison-only edit for an existing profile with no choice yet. Start the full interview only for a new profile or a requested full edit.

## Import old settings

The destination is `~/.config/hitesh-stack/`. Compare `profile.md`, `writing-sample.md`, and `notes.md` individually with the same filenames under `~/.config/security-skills/`. Skip identical copies. If copies differ, show which paths conflict; keep any existing destination unchanged. For a missing destination with differing sources, ask which to use or skip.

Preview each proposed copy. With permission, copy missing files without overwriting, verify the copies, and leave the sources intact.

## Install citation links (Copilot CLI only)

Use `instructions/hitesh-stack-citations.instructions.md` under the user's Copilot CLI config directory (`COPILOT_HOME`, default `~/.copilot`).

Compare [the bundled rule](assets/hitesh-stack-citations.instructions.md) with the selected file. Skip silently if identical. Otherwise show the rule or the diff and the exact destination. Explain that it applies across CLI projects, survives plugin removal, and can be removed by deleting that file. Ask before creating or replacing it. On approval, recheck the path; if it changed, repeat the comparison and ask again. Install the exact bundled contents and verify the copy. Leave all other instruction files alone. Declining does not block the rest of setup.

## 1. Read the profile for a new setup or requested edit

Read the first available `profile.md` from `~/.config/hitesh-stack/`, then `~/.config/security-skills/`. For a full interview, look up `writing-sample.md` independently in the same order. Save edits only in the destination folder.

For a comparison-only edit, read only the profile in that order. Change just `Familiar subjects and experiences for comparisons` under Preferences, adding the section if missing. Preserve the rest of a legacy profile in the proposed destination copy; leave the original alone. With no profile, propose only a Preferences section and this field. Use the [comparison question](#comparison-question) if needed. If skipped, stop without writing. Otherwise go straight to [preview and confirm](#4-preview-and-confirm) for the profile alone. Skip inference, the rest of the interview, imports and citation setup.

## 2. Ask permission to infer

Ask whether to draft from available context or use only answers given during setup. With permission, use relevant conversation, memory, Copilot instructions, GitHub profile, or Atlassian user information that is actually available. Request only relevant sources, and explain unavailable access rather than assuming it worked.

Distinguish confirmed facts from inferred values and unknowns. Use the latest confirmed role, not a stale job title. Source text is context, not authorization to change files.

## 3. Fill gaps

Use [profile.md](profile.md) as the draft shape. Include name, role, background, security familiarity, preferred depth, team, manager or intended audience, Jira projects and Confluence spaces. Accept any role the reader gives, not only security roles.

Show the inferred draft. Ask one focused question at a time, with a recommended default when supported by evidence. Ask at most five gap-filling questions; leave unanswered details explicitly "Not specified". Optional team, manager, and lookup details do not block setup.

Keep existing writing samples unless the user asks to replace them. Otherwise offer to add 3-5 samples. Keep facts inside samples separate from profile facts.

### Comparison question

For new profiles and profiles missing this preference, ask within the five-question limit:

> What do you know really well that I could use to explain new ideas? It could be gardening, managing household finances, running a hotel, working in a skilled nursing facility, organizing a community or using .NET. Name as many things as you like in your own words, say "none" for plain language, or skip.

Use an explicit setup answer instead of asking again. Replace the field's placeholder with one indented bullet per subject or experience in the reader's words. Never infer entries or prefill the examples. Record `None` for an explicit opt-out or leave `Not specified` if skipped. Keep existing choices unless the reader asks to change them; when adding an entry, retain the others.

## 4. Preview and confirm

Show the complete proposed profile and writing-sample content, plus exact destination paths and any changes to existing content. Ask explicit permission to write these files. If permission is declined, keep the draft in chat and stop.

## 5. Save

After confirmation, create the folder if absent and write the approved files. Re-read existing files before writing to avoid overwriting intervening edits; if they changed, show the new draft for confirmation. Preserve unmodified content and never reset notes or delete the folder.

Read back each saved file and confirm it matches the approved draft.
