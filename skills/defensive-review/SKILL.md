---
name: defensive-review
description: "Defensive security review orchestrator for own/authorized repositories and live URLs. Fingerprints the tech stack, dynamically routes to matching Claude-BugHunter `skills/hunt-*` checklists and installed platform skills (or searches Marketplace for missing ones), performs passive HTTP/TLS/header + white-box code/CI/CD review, outputs a risk-rated report, and optionally archives v1/v2 reports to `obsidian-vault-backup`."
---

# Defensive Security Review (`defensive-review`)

Conduct a strictly **defensive** security review of an authorized codebase and/or live web deployment—identifying vulnerabilities, misconfigurations, and missing controls with concrete code/header evidence and actionable remediations, **without** generating weaponized exploits, attack payloads, or mutating production data.

## Usage

Provide any combination of:
- Live URL(s) (e.g. `https://app.example.com`)
- GitHub repository (`owner/repo` or URL) or local workspace path
- Optional flags: `--v2` (compare against previous review), `--archive` (save to `obsidian-vault-backup`)

---

## Phase 1 — Target & Stack Fingerprinting

1. **Repository inspection** (via local path or `gh` CLI clone into scratch):
   - Identify runtime/framework: `package.json`, `wrangler.*`, `go.mod`, `pyproject.toml`, `composer.json`, `Dockerfile`, `schema.sql`, `.github/workflows/*`.
   - Identify auth/session boundaries, DB/storage bindings, third-party integrations (Turnstile, OAuth, Stripe, Supabase, etc.), and secret handling (`.env.example`, `.gitignore`).
2. **Live passive probing** (read-only `GET` / `HEAD` / `OPTIONS` only; **never** `POST`/`PUT`/`DELETE` to mutate production state):
   - Check `http://` → `https://` redirect behavior.
   - Inspect security headers: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Access-Control-Allow-*`, `Cache-Control`.
   - Check `robots.txt`, public API `GET` endpoints, and whether production JS bundles leak server-side secrets.

---

## Phase 2 — Dynamic Skill Routing & Gap Lookup

Load **only** the checklists that match the fingerprinted stack (do not blindly load all skills):

1. **Always-on defensive checks**:
   - `skills/hunt-api-misconfig/SKILL.md` (input validation, verb tampering, rate-limit/abuse surface)
   - `skills/hunt-cicd/SKILL.md` (GitHub Actions permissions, `pull_request_target`, secret exposure)
   - `skills/hunt-clickjacking/SKILL.md`, `skills/hunt-cors/SKILL.md`, `skills/hunt-tls-network/SKILL.md`
2. **Stack-conditional `Claude-BugHunter` skills**:
   - SQL/D1/ORM present → `skills/hunt-sqli/SKILL.md`
   - Frontend/SPA/DOM rendering → `skills/hunt-xss/SKILL.md`, `skills/hunt-dom/SKILL.md`
   - Auth/Session/OAuth/JWT → `skills/hunt-auth-bypass/SKILL.md`, `skills/hunt-session/SKILL.md`, `skills/hunt-jwt-crypto/SKILL.md`, `skills/hunt-oauth/SKILL.md`
   - Cloud/Infra/Containers → `skills/hunt-cloud-misconfig/SKILL.md`, `skills/hunt-k8s/SKILL.md`
   - Next.js / Node.js → `skills/hunt-nextjs/SKILL.md`, `skills/hunt-nodejs/SKILL.md`
3. **Platform skills & Marketplace fallback**:
   - Load matching installed platform skills (e.g., `workers-best-practices`, `turnstile-spin`, `drupal-deploy-safety`, `scry`).
   - If the target uses a platform/service with **no** installed skill (e.g., Supabase, Vercel, Stripe, Netlify), call `search_marketplace` to check for an official/community plugin or skill and surface it to the user; if not installed, fall back to general OWASP ASVS / Top 10 defensive review.

---

## Phase 3 — Risk-Rated Defensive Report

Present findings objectively, anchored to exact file paths/line numbers or observed HTTP responses:

1. **Risk Summary Matrix**: `ID | Finding | Severity (Critical/High/Medium/Low/Info) | Scope | Status`
2. **Detailed Findings**:
   - **Location**: exact file/symbol or endpoint
   - **Mechanism & Evidence**: what the code/header actually does
   - **Defensive Impact**: concrete risk (data exposure, quota abuse, missing defense-in-depth)
   - **Remediation**: specific config/code/WAF fix
3. **Verified Positive Controls**: document what is already well-defended (e.g., parameterized SQL, JSX escaping, secret isolation, HTTPS redirects).
4. **Prioritized Action Plan**: Immediate (edge/config) → Short-term (PR) → Hygiene.

---

## Phase 4 — Optional Obsidian RAG Archive (`obsidian-vault-backup`)

When requested (or `--archive` is passed):
1. Clone/open `bryaninjapan/obsidian-vault-backup`.
2. Write the report (using portable repo-relative paths, no local scratch links) to:
   `wiki/projects/YYYY-MM-DD-<project>-security-review-v<N>.md`
   with standard frontmatter (`type: project-analysis`, `title`, `created`, `updated`, `tags`, `source`, `status`, `related`).
3. Update `wiki/index.md` under the current year's project section and prepend an entry to `wiki/log.md`.
4. Commit and push only the modified wiki files.
