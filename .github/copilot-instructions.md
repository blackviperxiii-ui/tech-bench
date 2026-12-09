# Command Centre board guide (GitHub access only)

Work is planned on the Notion board "Grok Bot Command Centre". Cards with
Status = Ready sync to GitHub issues on blackviperxiii-ui/tech-bench (Project = Tech Bench; the issue sync is being rolled out here after GrokHub).
You don't need Notion access: the issue is your copy of the card.

## Finding your work
1. Open issues with your label: claude, copilot or jules.
2. Do High priority first, then lowest Order (both are shown on the card, linked from the issue).
3. Each issue links its Notion card and copies its Evidence / Fix / Acceptance.
4. Don't start a new issue while you already have 2 open PRs.

## Board terms used in issues
- Status: Idea, Ready, Doing, Waiting, Needs you, Done, Notes.
- Assigned: Claude, Copilot or Jules (matches your label).
- Priority: High, Medium, Low, Eh... Whenever.
- Order: pickup sequence. Lower goes first.
- Result: the card's outcome line. Picked up / Done at: start and finish dates.

## Working an issue
- Start: comment on the issue saying you've started (the card moves to Doing).
- PR body must include:
  - `Closes #N` (the issue number)
  - the Notion card URL from the issue
  - a one-line summary of the change
- On merge to beta, the board's coding agent sets the card to Done, fills in
  Done at, and puts the PR link in Result. Don't do this yourself.
- Blocked: comment on the issue with what blocked you and what's needed,
  then stop. The card goes back to Ready with your note.

## Never
- Work issues labelled for another coder, or change their labels.
- Close or delete issues, or relabel your own issue to someone else.

## Repo rules
- PRs target beta only. Never main or genesis.
- Squash-merge style: one clean subject line, no Co-authored-by lines.
- No force-pushes.
- Run fmt, lint and tests locally before pushing, then push once.
- At most 2 open PRs per coder.
- Merges: once your PR into beta is green and not held, squash-merge it into
  beta yourself, with no review hold. Rebase on the beta tip first and,
  if beta moved past the PR's version, renumber it and let CI rerun. Never merge into main.
- No personal info in the repo: write 'user' for names and /home/user for paths.

## vstack skills
Load the vstack skills before you start (`npx skills add blackviperxiii-ui/vstack -g -y`, or read them from `https://github.com/blackviperxiii-ui/vstack/blob/main/skills/<name>/SKILL.md`). Do not copy them into this repo.
- Every issue: `viper-mode` to plan and verify, `follow-through` from your start comment to the PR.
- Before touching shared code: `blast-radius`. Bugs: `tdd`. PR body: `technical-writing`.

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
