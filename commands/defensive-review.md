---
name: defensive-review
description: "Run a defensive security review against a repository and/or live URL using stack fingerprinting, Claude-BugHunter skills, and optional obsidian-vault-backup RAG archiving. Usage: /defensive-review <url-or-repo> [--v2] [--archive]"
---

# /defensive-review

Lightweight command wrapper for the `defensive-review` skill (`skills/defensive-review/SKILL.md`).

## Usage

```text
/defensive-review https://example.com --repo owner/repo
/defensive-review https://example.com --repo owner/repo --v2 --archive
```

## Execution

1. Load and follow `skills/defensive-review/SKILL.md`.
2. Stay strictly defensive: passive `GET`/`HEAD`/`OPTIONS` probing only, no destructive mutations, and no weaponized exploit payloads.
3. Fingerprint the stack first, load only matching `skills/hunt-*` and installed platform skills (or query `search_marketplace` for missing stacks), then output the risk-rated report.
4. If `--archive` is requested (or confirmed by the user), file the report into `obsidian-vault-backup` (`wiki/projects/YYYY-MM-DD-<project>-security-review-v<N>.md`) and update `wiki/index.md` and `wiki/log.md`.
