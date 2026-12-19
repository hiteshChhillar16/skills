# Domain

Fill the bracketed parts in for your organisation. Each entry should carry its source; verify it against current evidence. Personal learnings belong in `~/.config/hitesh-stack/notes.md`, not this installed reference.

## How the scanning pieces fit

- **The scanner** finds problems: SAST (risky patterns in your own code), SCA (CVEs in dependencies), secrets, IaC misconfigurations and container image CVEs.
- **The PR gate** often scans nothing itself. It reads scanner results and sets a merge check to pass or fail. Check which one a request is really about.
- **Policy modes**: `audit` reports only; `enforce` blocks. Note which finding types are always enforced (secrets usually are) and which teams opt in.

## The exclusion pipeline

Write down your real path from request to effect, for example: request form, then a bot PR in `<repo>` plus a ticket, then security review (CODEOWNERS on the exclusion files), then merge, then a workflow that turns the YAML into scanner ignore rules, then the gate refreshes its cache. Trace it once against the code so you know what each step actually executes.

## Lanes by finding type

| Finding | Identifier | Lane |
|---|---|---|
| Secret | hash of the secret | Exclusion, but rotate first if the credential is real. |
| SCA / CVE | `CVE-...` | Exclusion, with an exploitability check. |
| Container image | `CVE-...` plus image name | Exclusion; check whether it applies to every tag. |
| IaC | cloud configuration rule ID | Exclusion. |
| SAST | rule ID plus file and line | Often a per-finding ignore rather than a file-wide rule. |

## Gotchas worth checking every time

- **An ignore rule may match rule plus file, not one finding**, so it can hide a later real bug in the same file. Prefer per-finding ignores for SAST.
- **PR scans and scheduled scans may use different finding IDs**, so one exception can need two ignores and two approvals.
- **The request form's type field can decide where an exclusion is filed.** The wrong type can file it in a section that matches nothing, which is a silent no-op that still carries an approval.
- **Multi-finding forms can duplicate entries** when the same link is added twice.
- **Scan line numbers drift.** Match on the code pattern on the default branch, not the line number.
- **A switch is not a control.** If anyone with write access can flip a repo variable, it is a developer choice, not an approval gate. When the ask is "only approved X can do Y", control the credential Y needs, not the switch that asks for it.
- **Pinned callers miss new gates.** Workflows pinned to old SHAs or tags, or copied workflows, can bypass a gate added later.
- **Look for a second credential path** (repo secrets outside the central secret store) before calling anything locked down.

## Precedent patterns

Record what your team approves, rejects and redirects, with ticket keys, for example:

- Secrets with a clear story get approved with a one-line reason (a sealed secret, a fake token in a unit test).
- CVEs get an exploitability check written into the comment.
- Wrong-type requests are closed and resubmitted correctly.

## People

List who approves which kind of decision, and who owns the gate and scanner config.

## Review habits worth keeping

- "Never trust the client": any decision made only on a device the user controls is the user's decision. For mobile, check against OWASP MASVS (STORAGE, AUTH).
