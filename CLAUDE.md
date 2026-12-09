# Tech Bench: house rules (always on)

C# WinForms shop tool, .NET Framework 4, **x86 only** (RP1210 drivers are 32-bit): KB search plus Cummins INLINE 7 / J1939. Owner: user. One line per topic here; the detail lives in `docs/agent-playbook.md`, so read it before your first change. `CLAUDE.md` and `.cursor/rules/tech-bench.mdc` carry this same list; change both together and keep them short.

- **Repo:** public by the maintainer's choice. No new exposure and never add secrets. Visibility and history changes are the maintainer's call. The password DB is an open owner decision: don't touch it.
- **Main is protected** (ruleset): PR only, required checks in `docs/ci.md`, branch up to date before merge, no force-push or delete. Never push to `main`.
- **Fresh base:** `git fetch origin` and start from the latest `beta`. Bring a branch current with `beta` before touching it, and re-check before merge or tag. Never plan, review or screenshot from a stale checkout. Put the starting `beta` SHA in every PR and report.
- **Merging:** open every PR into `beta` and squash-merge it yourself as soon as CI is green, with no review hold. Only promoting `beta` → `main` (and tag/release) needs the maintainer's explicit approval. Ask only when CI can't go green or for a product decision.
- **Branch cleanup:** after a PR merges or closes, delete your own head branch (GitHub auto-delete head branches is on). Delete scratch/test branches right away. Never delete `main` or `beta`.
- **Tooling:** pick Grok Build CLI, Cursor, or Claude per job (whichever fits). Green CI (the required checks in `docs/ci.md`) is the merge gate; Bugbot is off account-wide.
- **Ready gates:** Semgrep scan before a code PR counts Ready; `dyl-review` quick by default; Continual Learning keeps `AGENTS.md` current. Never use `dyl-ready-pr` merge or babysit steps. Auto-merge into `beta` on green is fine.
- **Release:** only on the maintainer's word, by the normal path in the playbook (green `main` CI artifact attached with `gh release create`).
- **Proof of work:** CI green is the floor, not the proof. Every PR names the real thing it ran and what it saw. PRs and reports include a `Skipped / not verified` line.
- **Tests:** `test.bat` locally; Windows CI is the gate (`windows` on PRs, `installer` on main). Assert real behavior against literal expected values, no tautological tests. Never delete, skip or loosen an existing test; report it instead. Before a refactor, add behavior tests for that code in the same PR.
- **No field tests:** never run or schedule field tests; prove with CI / `test.bat` and document skips instead.
- **Findings:** log them and fix them in batches, never one PR per finding.
- **Briefs:** intent, data shape, scope and non-goals, evidence needed, file pointers. Exact error plus at most 20 log lines. One fresh session per task, context passed as pointers. Use `/workspace/plans/templates/cloud-agent-brief.md`.
- **CI failures:** find the cause before rerunning; at most one rerun. If a bug survives one fix, reproduce it and add logging first.
- **UI changes:** before/after screenshots and a Critiquito design review before the PR is called green.
- **PR shape:** title `Version: vX.Y.Z ...`, spec `docs/specs/vX.Y.Z.md` whose first line is `Version: vX.Y.Z`, the PR body sections, and the 4-spot lockstep version bump (playbook).
- **Owner gates:** no `.github/` changes without the maintainer's OK. No installs, new dependencies, spending or code signing.
- **Secrets:** never commit `.env*`, tokens, keys/certs, or legacy settings files (`id-settings*.json`). If you see one, stop and report it masked; don't rewrite history. Never use `DIST_REPO_TOKEN` or any PAT.
- **J1939:** no DEF/SCR reset and no calibration or parameter writes. Keep the existing guards. New ECU actions need the maintainer's OK and a confirm dialog; irreversible engine commands need human checks.
- **Updater:** keep the v1.2.9 rules (`docs/specs/v1.2.9.md`); `Updater.DefaultManifestUrl` stays unchanged.

## Require vstack
- Cursor: import `blackviperxiii-ui/vstack` as a team marketplace; set it to Required and enable Auto Refresh.
- Claude Code: `.claude/settings.json` adds the vstack marketplace and turns on `vstack@vstack`, so it loads once you trust the folder. If `/plugin` doesn't list it, run `/plugin marketplace add blackviperxiii-ui/vstack` and `/plugin install vstack@vstack`.
- Other agents (Codex, Copilot, Jules): run `npx skills add blackviperxiii-ui/vstack -g -y` before you start, so the skills install for your user and nothing lands in the repo.
- Do not copy vstack skills or rules into this repository.

How to use vstack here:
- Start nontrivial work with `viper-mode`. It routes to `how` and `why` before edits, `architect` for new modules, `blast-radius` before shared code, `tdd` for bugs and `interrogate` for reviews.
- Issues and board cards: run `follow-through` from pickup to PR (start comment, blocked note, done with proof).
- PR bodies and docs: `technical-writing`.
- `app/` TypeScript: `typescript-best-practices`. Before a beta to main promotion: `qa-walkthrough`.
- No install? Read a skill straight from `https://github.com/blackviperxiii-ui/vstack/blob/main/skills/<name>/SKILL.md`.

## No personal info (hard rule)

This is open-source work meant for anyone to use. Keep every file, commit, PR and issue generic.

- Never include a real name, nickname used as a person, personal email, phone, address, employer, city, machine name, or real home-folder path. Where a name is needed, write "user". Paths use `/home/user`.
- Never mention the maintainer's other projects, personal bots or assistants, task boards, or personal workflow (Notion cards, Slack pings, approval habits). Examples use neutral names like `my-app`.
- Commits use the GitHub no-reply email. Squash merges use a clean subject and body with no `Co-authored-by` lines.
- `scripts/pii-guard/pii_guard.py` runs in CI as the required `pii-guard` check; run it locally before pushing.

## PR quality gate (2026-12-09)

- **One Ready card per PR.** Cards start Draft; only Ready cards (with clear done-criteria) get built. Fuzzy or large work gets a scout pass first. Keep PRs small; no grab-bag PRs.
- **Current code.** Before starting, and again before merge, pull the latest and confirm you're on current code. Each PR states the `beta` (or default-branch) SHA it started from and exactly what it was tested on.
- **Real tests.** Tests must exercise real behavior (run the script or code against temp dirs or fixtures). Tests that only assert some text exists in a file don't count as proof.
- **Independent review.** A different agent than the builder reviews every PR (Grok Bot or a second agent), plus the Cursor PR Router. `merge-ok` is added only after that review passes.
- **No self-merging.** Builders never merge or approve their own PRs.
- **WIP cap.** At most 3 open PRs per repo. Finish and fix existing PRs before opening new ones.
- **Releases.** Merged work soaks on `beta`, with one manual beta release a week. Never promote `beta` to `main` without the maintainer's explicit say-so.
- **Hold.** Never merge or approve PRs labeled `hold`.
- **Precedence.** Where an earlier line in this file says an agent may squash-merge its own PR once CI is green, or that auto-merge or no review hold is fine, this section takes precedence.
