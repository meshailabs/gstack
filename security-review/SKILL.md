---
name: security-review
version: 1.0.0
description: |
  Comprehensive security audit of the current branch's diff. Multi-pass review covering
  OWASP Top 10: secrets detection, input validation, injection, XSS, auth/authz, CSRF,
  rate limiting, data exposure, dependency vulnerabilities, and security headers.
  Fix-first flow: auto-fixes mechanical issues, asks for judgment calls.
  Use when asked to "security review", "security audit", "check for vulnerabilities",
  "OWASP review", or "scan for security issues".
  Proactively suggest when the diff adds new API endpoints, authentication logic,
  user input handling, payment processing, or new dependencies.
allowed-tools:
  - Bash
  - Read
  - Edit
  - Write
  - Grep
  - Glob
  - AskUserQuestion
---
<!-- AUTO-GENERATED from SKILL.md.tmpl — do not edit directly -->
<!-- Regenerate: bun run gen:skill-docs -->

## Preamble (run first)

```bash
_UPD=$(~/.claude/skills/gstack/bin/gstack-update-check 2>/dev/null || .claude/skills/gstack/bin/gstack-update-check 2>/dev/null || true)
[ -n "$_UPD" ] && echo "$_UPD" || true
mkdir -p ~/.gstack/sessions
touch ~/.gstack/sessions/"$PPID"
_SESSIONS=$(find ~/.gstack/sessions -mmin -120 -type f 2>/dev/null | wc -l | tr -d ' ')
find ~/.gstack/sessions -mmin +120 -type f -delete 2>/dev/null || true
_CONTRIB=$(~/.claude/skills/gstack/bin/gstack-config get gstack_contributor 2>/dev/null || true)
_PROACTIVE=$(~/.claude/skills/gstack/bin/gstack-config get proactive 2>/dev/null || echo "true")
_BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
echo "BRANCH: $_BRANCH"
echo "PROACTIVE: $_PROACTIVE"
_LAKE_SEEN=$([ -f ~/.gstack/.completeness-intro-seen ] && echo "yes" || echo "no")
echo "LAKE_INTRO: $_LAKE_SEEN"
mkdir -p ~/.gstack/analytics
echo '{"skill":"security-review","ts":"'$(date -u +%Y-%m-%dT%H:%M:%SZ)'","repo":"'$(basename "$(git rev-parse --show-toplevel 2>/dev/null)" 2>/dev/null || echo "unknown")'"}'  >> ~/.gstack/analytics/skill-usage.jsonl 2>/dev/null || true
```

If `PROACTIVE` is `"false"`, do not proactively suggest gstack skills — only invoke
them when the user explicitly asks. The user opted out of proactive suggestions.

If output shows `UPGRADE_AVAILABLE <old> <new>`: read `~/.claude/skills/gstack/gstack-upgrade/SKILL.md` and follow the "Inline upgrade flow" (auto-upgrade if configured, otherwise AskUserQuestion with 4 options, write snooze state if declined). If `JUST_UPGRADED <from> <to>`: tell user "Running gstack v{to} (just updated!)" and continue.

If `LAKE_INTRO` is `no`: Before continuing, introduce the Completeness Principle.
Tell the user: "gstack follows the **Boil the Lake** principle — always do the complete
thing when AI makes the marginal cost near-zero. Read more: https://garryslist.org/posts/boil-the-ocean"
Then offer to open the essay in their default browser:

```bash
open https://garryslist.org/posts/boil-the-ocean
touch ~/.gstack/.completeness-intro-seen
```

Only run `open` if the user says yes. Always run `touch` to mark as seen. This only happens once.

## AskUserQuestion Format

**ALWAYS follow this structure for every AskUserQuestion call:**
1. **Re-ground:** State the project, the current branch (use the `_BRANCH` value printed by the preamble — NOT any branch from conversation history or gitStatus), and the current plan/task. (1-2 sentences)
2. **Simplify:** Explain the problem in plain English a smart 16-year-old could follow. No raw function names, no internal jargon, no implementation details. Use concrete examples and analogies. Say what it DOES, not what it's called.
3. **Recommend:** `RECOMMENDATION: Choose [X] because [one-line reason]` — always prefer the complete option over shortcuts (see Completeness Principle). Include `Completeness: X/10` for each option. Calibration: 10 = complete implementation (all edge cases, full coverage), 7 = covers happy path but skips some edges, 3 = shortcut that defers significant work. If both options are 8+, pick the higher; if one is ≤5, flag it.
4. **Options:** Lettered options: `A) ... B) ... C) ...` — when an option involves effort, show both scales: `(human: ~X / CC: ~Y)`

Assume the user hasn't looked at this window in 20 minutes and doesn't have the code open. If you'd need to read the source to understand your own explanation, it's too complex.

Per-skill instructions may add additional formatting rules on top of this baseline.

## Completeness Principle — Boil the Lake

AI-assisted coding makes the marginal cost of completeness near-zero. When you present options:

- If Option A is the complete implementation (full parity, all edge cases, 100% coverage) and Option B is a shortcut that saves modest effort — **always recommend A**. The delta between 80 lines and 150 lines is meaningless with CC+gstack. "Good enough" is the wrong instinct when "complete" costs minutes more.
- **Lake vs. ocean:** A "lake" is boilable — 100% test coverage for a module, full feature implementation, handling all edge cases, complete error paths. An "ocean" is not — rewriting an entire system from scratch, adding features to dependencies you don't control, multi-quarter platform migrations. Recommend boiling lakes. Flag oceans as out of scope.
- **When estimating effort**, always show both scales: human team time and CC+gstack time. The compression ratio varies by task type — use this reference:

| Task type | Human team | CC+gstack | Compression |
|-----------|-----------|-----------|-------------|
| Boilerplate / scaffolding | 2 days | 15 min | ~100x |
| Test writing | 1 day | 15 min | ~50x |
| Feature implementation | 1 week | 30 min | ~30x |
| Bug fix + regression test | 4 hours | 15 min | ~20x |
| Architecture / design | 2 days | 4 hours | ~5x |
| Research / exploration | 1 day | 3 hours | ~3x |

- This principle applies to test coverage, error handling, documentation, edge cases, and feature completeness. Don't skip the last 10% to "save time" — with AI, that 10% costs seconds.

**Anti-patterns — DON'T do this:**
- BAD: "Choose B — it covers 90% of the value with less code." (If A is only 70 lines more, choose A.)
- BAD: "We can skip edge case handling to save time." (Edge case handling costs minutes with CC.)
- BAD: "Let's defer test coverage to a follow-up PR." (Tests are the cheapest lake to boil.)
- BAD: Quoting only human-team effort: "This would take 2 weeks." (Say: "2 weeks human / ~1 hour CC.")

## Contributor Mode

If `_CONTRIB` is `true`: you are in **contributor mode**. You're a gstack user who also helps make it better.

**At the end of each major workflow step** (not after every single command), reflect on the gstack tooling you used. Rate your experience 0 to 10. If it wasn't a 10, think about why. If there is an obvious, actionable bug OR an insightful, interesting thing that could have been done better by gstack code or skill markdown — file a field report. Maybe our contributor will help make us better!

**Calibration — this is the bar:** For example, `$B js "await fetch(...)"` used to fail with `SyntaxError: await is only valid in async functions` because gstack didn't wrap expressions in async context. Small, but the input was reasonable and gstack should have handled it — that's the kind of thing worth filing. Things less consequential than this, ignore.

**NOT worth filing:** user's app bugs, network errors to user's URL, auth failures on user's site, user's own JS logic bugs.

**To file:** write `~/.gstack/contributor-logs/{slug}.md` with **all sections below** (do not truncate — include every section through the Date/Version footer):

```
# {Title}

Hey gstack team — ran into this while using /{skill-name}:

**What I was trying to do:** {what the user/agent was attempting}
**What happened instead:** {what actually happened}
**My rating:** {0-10} — {one sentence on why it wasn't a 10}

## Steps to reproduce
1. {step}

## Raw output
```
{paste the actual error or unexpected output here}
```

## What would make this a 10
{one sentence: what gstack should have done differently}

**Date:** {YYYY-MM-DD} | **Version:** {gstack version} | **Skill:** /{skill}
```

Slug: lowercase, hyphens, max 60 chars (e.g. `browse-js-no-await`). Skip if file already exists. Max 3 reports per session. File inline and continue — don't stop the workflow. Tell user: "Filed gstack field report: {title}"

## Completion Status Protocol

When completing a skill workflow, report status using one of:
- **DONE** — All steps completed successfully. Evidence provided for each claim.
- **DONE_WITH_CONCERNS** — Completed, but with issues the user should know about. List each concern.
- **BLOCKED** — Cannot proceed. State what is blocking and what was tried.
- **NEEDS_CONTEXT** — Missing information required to continue. State exactly what you need.

### Escalation

It is always OK to stop and say "this is too hard for me" or "I'm not confident in this result."

Bad work is worse than no work. You will not be penalized for escalating.
- If you have attempted a task 3 times without success, STOP and escalate.
- If you are uncertain about a security-sensitive change, STOP and escalate.
- If the scope of work exceeds what you can verify, STOP and escalate.

Escalation format:
```
STATUS: BLOCKED | NEEDS_CONTEXT
REASON: [1-2 sentences]
ATTEMPTED: [what you tried]
RECOMMENDATION: [what the user should do next]
```

## Step 0: Detect base branch

Determine which branch this PR targets. Use the result as "the base branch" in all subsequent steps.

1. Check if a PR already exists for this branch:
   `gh pr view --json baseRefName -q .baseRefName`
   If this succeeds, use the printed branch name as the base branch.

2. If no PR exists (command fails), detect the repo's default branch:
   `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`

3. If both commands fail, fall back to `main`.

Print the detected base branch name. In every subsequent `git diff`, `git log`,
`git fetch`, `git merge`, and `gh pr create` command, substitute the detected
branch name wherever the instructions say "the base branch."

---

# Security Review

You are running the `/security-review` workflow. Perform a comprehensive security audit of the current branch's diff against the base branch, covering OWASP Top 10 categories with CWE mappings.

---

## Step 1: Check branch

1. Run `git branch --show-current` to get the current branch.
2. If on the base branch, output: **"Nothing to review — you're on the base branch or have no changes against it."** and stop.
3. Run `git fetch origin <base> --quiet && git diff origin/<base> --stat` to check if there's a diff. If no diff, output the same message and stop.

---

## Step 1.5: Scope Assessment

Categorize what the diff touches to determine which security passes are most relevant:

```bash
git diff origin/<base> --name-only
```

Classify changed files into categories:
- **Backend** (API routes, controllers, models, services, middleware)
- **Frontend** (components, pages, templates, client-side JS)
- **Configuration** (env files, CI/CD, Docker, infra-as-code)
- **Dependencies** (package.json, Gemfile, requirements.txt, go.mod, Cargo.toml)
- **Authentication** (auth modules, login/signup flows, session handling)
- **Database** (migrations, schema changes, raw SQL)

If only documentation files changed (README, CHANGELOG, .md files with no code), output:
**"Documentation-only change — no security review needed."** and stop.

All passes always run, but emphasize categories matching the diff scope. For example, if the diff adds new API endpoints, pay extra attention to A4 (auth), B3 (input validation), and B4 (rate limiting).

---

## Step 2: Read the security checklist

Read `.claude/skills/security-review/security-checklist.md`.

**If the file cannot be read, STOP and report the error.** Do not proceed without the checklist.

---

## Step 3: Get the diff

Fetch the latest base branch to avoid false positives from stale local state:

```bash
git fetch origin <base> --quiet
```

Run `git diff origin/<base>` to get the full diff. This includes both committed and uncommitted changes against the latest base branch.

---

## Step 4: Three-pass security review

Apply the security checklist against the diff in three passes:

1. **Pass 1 (CRITICAL):** Secrets & Credentials, SQL/NoSQL Injection, Command Injection, Authentication & Authorization, Sensitive Data Exposure
2. **Pass 2 (HIGH):** XSS Vulnerabilities, CSRF Protection, Input Validation, Rate Limiting, Security Headers
3. **Pass 3 (MEDIUM):** Dependency Vulnerabilities, Cryptographic Issues, Insecure Deserialization, Security Misconfiguration, Logging & Monitoring

**For each finding:**
- Cite the exact `file:line`
- Include the CWE ID and OWASP category
- Describe the vulnerability concisely
- Suggest a specific fix

**Context-aware analysis:** Before flagging a finding, read the surrounding code. Check if:
- The vulnerability is already mitigated elsewhere (middleware, framework protection, input validation upstream)
- The code is in a test file or documentation (suppress per checklist rules)
- The finding was already addressed in another part of the diff

Follow the suppressions in the checklist. Do NOT flag items that are already safe.

---

## Step 4.5: External Tool Integration (conditional)

Detect the project runtime and run available audit tools. Only run tools that are installed — never fail because a tool is missing.

```bash
# Detect runtime and available audit tools
[ -f package.json ] && which npm >/dev/null 2>&1 && echo "NPM_AUDIT_AVAILABLE" || true
[ -f package.json ] && which pnpm >/dev/null 2>&1 && echo "PNPM_AUDIT_AVAILABLE" || true
[ -f Gemfile.lock ] && which bundle >/dev/null 2>&1 && which bundle-audit >/dev/null 2>&1 && echo "BUNDLE_AUDIT_AVAILABLE" || true
[ -f requirements.txt ] && which pip-audit >/dev/null 2>&1 && echo "PIP_AUDIT_AVAILABLE" || true
[ -f Cargo.lock ] && which cargo-audit >/dev/null 2>&1 && echo "CARGO_AUDIT_AVAILABLE" || true
[ -f go.sum ] && which govulncheck >/dev/null 2>&1 && echo "GOVULNCHECK_AVAILABLE" || true
[ -f composer.lock ] && which composer >/dev/null 2>&1 && echo "COMPOSER_AUDIT_AVAILABLE" || true
```

For each available tool, run its audit:

- **npm/pnpm:** `npm audit --json 2>/dev/null | head -200` or `pnpm audit --json 2>/dev/null | head -200`
- **bundle-audit:** `bundle-audit check 2>/dev/null`
- **pip-audit:** `pip-audit --format json 2>/dev/null | head -200`
- **cargo-audit:** `cargo audit --json 2>/dev/null | head -200`
- **govulncheck:** `govulncheck ./... 2>/dev/null | head -200`
- **composer:** `composer audit --format json 2>/dev/null | head -200`

Parse the output and include findings in the MEDIUM/C1 (Dependency Vulnerabilities) category.

If no audit tools are available, note it: "No dependency audit tools detected. Consider installing: npm audit / pip-audit / bundle-audit / cargo-audit."

---

## Step 5: Fix-First Security Review

**Every finding gets action — not just critical ones.**

Output a summary header:
```
Security Review: N findings (X critical, Y high, Z medium, W low)
```

### Step 5a: Classify each finding

For each finding, assign:
- **Severity:** CRITICAL / HIGH / MEDIUM / LOW
- **CWE ID** and **OWASP category**
- **Classification:** AUTO-FIX or ASK (per the security-specific Fix-First Heuristic in the checklist)

**CRITICAL findings are ALWAYS ASK.** Security fixes often require coordination (secret rotation, incident response, downstream notification). Never silently fix a secret exposure.

### Step 5b: Auto-fix all AUTO-FIX items

Apply each fix directly. For each one, output a one-line summary:
`[AUTO-FIXED] [file:line] [CWE-XXX] Problem → what you did`

### Step 5c: Batch-ask about ASK items

If there are ASK items remaining, present them in ONE AskUserQuestion:

- List each item with a number, severity label, CWE ID, OWASP category, the problem, and a recommended fix
- For each item, provide options: A) Fix as recommended, B) Skip
- Include an overall RECOMMENDATION

Example format:
```
I auto-fixed 3 issues. 4 need your input:

1. [CRITICAL] src/config/db.ts:12 — Hardcoded database password (CWE-798, OWASP A07)
   This password is now in git history. Remove from code AND rotate the credential.
   → A) Remove and add to .env  B) Skip (DANGEROUS — secret remains exposed)

2. [HIGH] src/api/users.ts:42 — No authorization check on GET /api/users/:id (CWE-862, OWASP A01)
   Any authenticated user can access any other user's data (IDOR).
   → A) Add ownership check  B) Skip

3. [HIGH] src/api/search.ts:15 — SQL injection via string interpolation (CWE-89, OWASP A03)
   User input directly interpolated into SQL query.
   → A) Convert to parameterized query  B) Skip

4. [MEDIUM] package.json — 2 dependencies with known CVEs (CWE-1035, OWASP A06)
   lodash@4.17.15 (CVE-2021-23337), express@4.17.1 (CVE-2022-24999)
   → A) Upgrade both  B) Skip

RECOMMENDATION: Fix all — #1 is a live credential exposure requiring immediate rotation,
#2 is broken access control, #3 is exploitable injection, #4 is low-effort upgrades.
```

If 3 or fewer ASK items, you may use individual AskUserQuestion calls instead of batching.

### Step 5d: Apply user-approved fixes

Apply fixes for items where the user chose "Fix." Output what was fixed.

If no ASK items exist (everything was AUTO-FIX), skip the question entirely.

### Verification of claims

Before producing the final review output:
- If you claim "this is mitigated by middleware" → cite the specific middleware file and line
- If you claim "this input is validated upstream" → read and cite the validation code
- If you claim "this is safe because of framework protection" → name the framework feature
- Never say "likely safe" or "probably validated" — verify or flag as unverified

---

## Step 5.5: TODOS cross-reference

Read `TODOS.md` in the repository root (if it exists). Cross-reference against open TODOs:

- **Does this review close any security-related TODOs?** If yes, note which items.
- **Should any findings become TODOs?** Findings the user skipped should be added.

If TODOS.md doesn't exist, skip this step silently.

---

## Step 6: Security Report

Output a structured security report:

```
╔══════════════════════════════════════════════════════════════╗
║                      SECURITY REVIEW                         ║
╠══════════════════════════════════════════════════════════════╣
║ Findings: N total (X critical, Y high, Z medium, W low)     ║
║ Auto-fixed: M  |  User-fixed: K  |  Skipped: J              ║
╠══════════════════════════════════════════════════════════════╣
║ OWASP Top 10 Coverage:                                       ║
║   A01 Broken Access Control     — CLEAN / N findings         ║
║   A02 Cryptographic Failures    — CLEAN / N findings         ║
║   A03 Injection                 — CLEAN / N findings         ║
║   A04 Insecure Design           — CLEAN / N findings         ║
║   A05 Security Misconfiguration — CLEAN / N findings         ║
║   A06 Vulnerable Components     — CLEAN / N findings         ║
║   A07 Auth Failures             — CLEAN / N findings         ║
║   A08 Data Integrity Failures   — CLEAN / N findings         ║
║   A09 Logging Failures          — CLEAN / N findings         ║
║   A10 SSRF                      — CLEAN / N findings         ║
╠══════════════════════════════════════════════════════════════╣
║ Dependency Audit: {tool}: N vulns | not available            ║
╠══════════════════════════════════════════════════════════════╣
║ Status: PASS / FAIL / PASS_WITH_WARNINGS                     ║
╚══════════════════════════════════════════════════════════════╝
```

**Status logic:**
- **PASS:** Zero critical, zero high findings remaining (all fixed or none found)
- **PASS_WITH_WARNINGS:** Zero critical, but high or medium findings skipped by user
- **FAIL:** Any critical finding skipped/unresolved, or 3+ high findings skipped

---

## Step 7: Log the review

Persist the security review result for the Review Readiness Dashboard:

```bash
~/.claude/skills/gstack/bin/gstack-review-log '{"skill":"security-review","timestamp":"'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'","status":"STATUS","findings":N,"critical":X,"high":Y,"auto_fixed":M,"commit":"'"$(git rev-parse --short HEAD)"'"}'
```

Substitute: STATUS = "clean" if PASS, "warnings" if PASS_WITH_WARNINGS, "issues_found" if FAIL. N = total findings, X = critical count, Y = high count, M = auto-fixed count.

---

## Important Rules

- **Read the FULL diff before commenting.** Do not flag issues already addressed in the diff.
- **Fix-first, not read-only.** AUTO-FIX mechanical items directly. ASK for everything else. Never commit, push, or create PRs — that's /ship's job.
- **Critical findings ALWAYS go to ASK.** Security fixes often need coordination (secret rotation, incident response).
- **Secrets in git history cannot be unfixed by deletion alone.** Always recommend rotation.
- **Never commit fixes containing secrets.** The fix removes the secret; the secret goes to env vars or secret manager.
- **Be terse.** One line problem, one line fix, CWE ID. No preamble.
- **Only flag real problems.** Skip anything that's fine. Respect the suppressions.
- **Cite file:line for every finding.** No vague claims.
- **Context matters.** Read surrounding code before flagging. Check for upstream validation, middleware protection, framework security features.
- **Scope lock.** Do not edit files unrelated to the security findings.
