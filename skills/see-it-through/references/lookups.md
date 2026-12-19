# Lookups

Fill this in for your organisation. Verify an ID still resolves before relying on it.

## Jira

- Atlassian site: `<your-site>.atlassian.net`. Fetch the ticket as Markdown with fields `summary, description, status, labels, comment, parent, issuelinks`.
- Project key for the team's work items: `<KEY>`. Parent epic for assessments, if any: `<KEY-123>`.
- Precedent search (JQL): `project = <KEY> AND summary ~ "<ticket's summary pattern>" ORDER BY created DESC`. Results can be large; save them to a file and summarise key, date, status, assignee, request type, finding IDs and last comment.

## Confluence

- Search: `type = page AND text ~ "<tool or topic>" ORDER BY lastmodified DESC`.
- Team space key: `<SPACE>`.
- Pages that matter (process decisions, exception process, scanner guide):

| Page ID | Title | Why |
|---|---|---|
| `<id>` | `<title>` | `<why it matters>` |

## GitHub (use `gh`, org `<your-org>`)

- PR: `gh pr view <n> -R <repo> --json title,state,body,files,reviews,reviewRequests,comments` then `gh pr diff` and `gh pr checks`.
- File at default branch: `gh api repos/<repo>/contents/<path> --jq .content | base64 -d`. Check `default_branch` first; some repos use `develop`.
- Workflow log: `gh run view -R <repo> --job <job-id> --log`.
- Org-wide search: `gh search code "<term>" --owner <your-org>`.

| Repo | Holds |
|---|---|
| `<org>/<repo>` | Exception or exclusion files, CODEOWNERS, workflows |
| `<org>/<repo>` | Code that turns exclusions into scanner ignore rules |
| `<org>/<repo>` | The PR gate and its config |

## Scanner

Finding links in tickets often open the scanner console and need a browser login. Many scanners encode the rule ID, file path and line range in the link itself; decode it before asking for access.
