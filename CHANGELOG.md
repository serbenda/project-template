# Changelog

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioned with [SemVer](https://semver.org/).

## [Unreleased]
### Security
- **mcp-builder skill: `mcp>=1.30.0`.** Its `scripts/requirements.txt` allowed MCP Python SDK versions with ten known
  advisories (PYSEC-2026-1616, -1617, -1618, -3482, -3483 and GHSA-5h93-6whr-6q8j, GHSA-84m7-p3x7-pcfv,
  GHSA-qx49-fqc8-xw99, GHSA-rwrf-2pqf-9j8j, GHSA-w4fh-qvv9-3v23), reported by Scorecard in projects made from the
  template.

### Changed
- The Semgrep image: 1.185.0 (Dependabot).

### Fixed
- **Records: the diagram check only runs on the template's Spanish guide.** It compared `docs/WORKFLOWS.md` with any
  `README.es.md`, so a project that used that file for a Spanish README of its own failed Records on every PR. Now it
  compares them only while `README.es.md` starts with the guide's title (`# Guía de la plantilla`).

## [1.0.1] - 2026-11-19
### Security
- **guard.sh: git and gh only on the project's repository.** git and gh run outside the sandbox, and git runs the
  programs named in the config of the repository it works on (`core.fsmonitor` on status, `diff.external` on
  diff…). The tripwire vetted only the project's `.git/config`, while `git -C <dir>`, a `cd` before git or the
  session's own directory could point git at a repository planted under any name. The guard now finds the
  repository git would use (from the hook input's `cwd` and any `-C`, as git does) and refuses anything but the
  project's; git or gh after a `cd`, or after any command that could write, in the same command are refused, and
  so are `-C` paths with variables, `~`, an empty value or `..` after a folder, `git submodule`,
  `git archive --remote` and `upload-pack`, `git clone`/`ls-remote` from a folder or `file://` (only origin or a
  remote URL), a `git add` that would take in another repository (at any depth, or an ignored one with `-f`;
  `git add -f` of everything), and a project with submodules (until the owner reviews them).
- **guard.sh, older gaps closed:** risky short options inside a group (`git grep -nO<program>`, `clone -qc…`,
  `archive -vo…`) and abbreviated long ones (`clone --recurs`, `--ref`) are refused; before git runs hooks in a
  linked worktree, its `.githooks` and `.claude/hooks` must match its last commit. `git push -u origin HEAD` from a
  work branch and `PAGER=cat git …` are allowed, as the rules meant.
- **`.claude/settings.json` passes git `safe.bareRepository=explicit` and `core.fsmonitor=false`** (`env`), so a
  repository planted under another name is refused by git itself when the command runs, whatever the guard saw
  before. The guard's own git calls in the project run with `core.fsmonitor=false`.
- **sync-from-template.sh `--apply`** refuses a project whose `.git/config` defines filters (or includes or a
  per-worktree config that could add them; Git LFS's standard filter is fine) before running `git status` there,
  which runs clean filters, refuses when it can't read that config, runs that status without entering submodules;
  and its
  temporary files come from `mktemp` instead of a name from the process ID, so a symlink planted at that name
  can't redirect the write outside the project.

## [1.0.0] - 2026-11-16
### Added
- `/challenge` and the read-only `challenger` subagent: an independent second opinion on any decision, plan, idea or text. Two challengers get only a brief (never the agent's reasoning), attack it from two lenses, ideally on another model, and the owner gets a side-by-side comparison with the agent's view. Every proposed decision is challenged first; ADRs gain a *Challenge* section.
- `docs/WORKFLOWS.md`: every way of using the template as 13 Mermaid diagrams (what to do, new project, modes, sessions, full and light work, decisions, from a change to `main`, security layers, blocks, release, syncing old projects, updating skills); the same diagrams in Spanish in `README.es.md`.
- A showcase `README.md` for the template, with banner and badges. New projects start from `docs/templates/README.project.md`, which `setup-repo.sh` moves into place on the first run (removing the banner).
- **SAST** and **Dependencies** CI jobs, required on `main`: Semgrep (`p/default`, any language) and OSV-Scanner (any lockfile), both pinned by image digest. `setup-repo.sh` now updates an existing "Protect main" ruleset, so older repos get the new checks.
- Claude Code **sandbox** in `.claude/settings.json`: shell commands write only inside the project, reach only an allow-list of package and GitHub domains, and can't read SSH/AWS/gh credentials or the keychain; no escape hatch (`allowUnsandboxedCommands: false`).
- `docs/THREAT_MODEL.md`, a *Security impact* section in every phase file, and a concrete security Definition of Done (server-side authorisation per object, password hashing, rate limits, CORS, security headers, cookies, uploads, least-privilege database, tested backups). `security-reviewer` checks changes against the threat model.
- Global Claude Code settings in `SECURITY_GUIDE.md` extended: no editing its own settings, shell profiles, git config or SSH keys; no reading GPG, 1Password or browser data; bypass-permissions mode disabled; project MCP servers need approval.
- *Owner approvals* in the phase file: `/new-phase` records each approval with its date and `/close-phase` checks owner-dependent criteria against it.
- **Records** CI check (`scripts/check-records.sh`, 6 tests): PRs that change more than documentation need a worklog entry, and `docs/STATE.md` can't exceed 150 lines. Added to the required checks of `main`.
- `.githooks/pre-commit`: Gitleaks scans staged changes before the commit exists.
- `.github/dependabot.yml` for the pinned GitHub Actions (stack-independent).
- `scripts/sync-from-template.sh`: reports and applies template improvements to existing projects, never on `main`, never overwriting project-adapted files, and records the template version in `.claude/TEMPLATE_VERSION`.
- Project mode, light or full (`docs/STATE.md` → *Mode*, `MODE=light ./scripts/setup-repo.sh`): light keeps only VISION, STATE, WORKLOG and SETUP and plans in chat; full uses phases, roadmap, ADRs, risks and CHANGELOG. Claude proposes switching to full when the project grows.
- Stack checklist for phase P03 in `docs/SETUP.md` (run/verify commands, `launch.json`, CI job, Dependabot, CodeQL or Semgrep, `.gitignore`, required check); `/new-phase` copies it into the P03 acceptance criteria.
- `README.es.md`: Spanish guide explaining the structure, the workflow, the subagents and every skill.
- 6 skills from [anthropics/skills](https://github.com/anthropics/skills) (commit `2c5958e`) for software work: `mcp-builder`, `claude-api`, `skill-creator`, `webapp-testing`, `frontend-design` and `doc-coauthoring`, registered in `UPSTREAM.md` with the reasons the other 13 are left out.
- Own `record-changes` skill and `docs/WORKLOG.md`: after every change, the agent records what, why, what was discarded, commits, how it was tested and what is pending, and updates `CHANGELOG.md` if the change is visible.
- Work organization with agents ([decision 0001](docs/decisions/0001-working-with-ai-agents.md)): `docs/VISION.md`, `docs/STATE.md`, `docs/ROADMAP.md` (stages `S0…`, phases `P01…`), phase files in `docs/phases/`, ADRs in `docs/decisions/`, `docs/RISKS.md`, `docs/ARCHITECTURE.md` and `docs/SETUP.md`.
- Commands `/status`, `/new-phase`, `/close-phase` and `/decision`, and the `architecture-reviewer` subagent. `/prepare-pr` runs `make verify` and the three reviewers.
- `Makefile` with `make dev`, `make test`, `make lint`, `make links` and `make verify` (reproduces CI locally).
- `.claude/launch.json` for preview, `.vscode/` with recommended extensions and settings, and `.env.example`.

- Initial structure: Definition of Done, development → main flow, CI (Gitleaks, formatting, HTML, links), CodeQL, Dependabot, GitHub Pages publishing and setup script.
- Cloudflare's `security-audit` skill in `.claude/skills/`, pinned to commit `c1c8a8c`.
- Skills `web-perf` (Cloudflare, `cbf893b`) and `repo-security-posture` (superagent-ai, `0da315b`).
- Claude Code configuration in `.claude/`: no attribution in commits and PRs, deny/ask/allow permissions, `guard.sh` hook with tests, `security-reviewer` and `dod-reviewer` subagents, and the `/prepare-pr` command. `CLAUDE.md` imports `AGENTS.md`.
- Skills move from `.agents/skills/` to `.claude/skills/`.
- Git hook `.githooks/commit-msg` and CI **Authorship** job against AI attribution and wrong authors.
- GitHub Actions pinned to a SHA, and shellcheck in CI.
- `docs/SECURITY_GUIDE.md` and `docs/claude-settings-global.json`.
- Independent security review applied: the agent cannot modify `.claude/` or `.githooks/`; `--no-verify`, remote changes, making the repo public, `--author`, reading `.env` by any means, push-to-main variants and the "Generated by" attribution are blocked; CI also checks the committer and PR edits; lint tools pinned to exact versions. 62 hook tests.

### Changed
- The owner's identity (name, email, login) lives in one guardrail file, `.github/OWNER`, read from the last commit by the hooks and the guard and from the PR's base by CI. `setup-repo.sh` writes it for each new project; `sync-from-template.sh` gives older projects the template's.
- The scanner images (Semgrep, OSV-Scanner) move from `.github/scanners/` to `.scanners/`: GitHub lets only the github-actions ecosystem open Dependabot PRs that change `.github/`, so their updates were refused. `sync-from-template.sh` lists the old folder as one to remove and warns while `dependabot.yml` or `ci.yml` still read it.
- The dev container installs Node.js 22 from nodejs.org (checksum verified; Ubuntu's 18 is below Claude Code's minimum) and runs with seccomp, AppArmor and `/proc` paths unconfined so Claude Code's bubblewrap sandbox can start; the trade-off is in `docs/SECURITY_GUIDE.md`.
- CHANGELOG is written once per phase by `/close-phase` (full mode only) and the worklog after every change, so the two no longer repeat each other.
- Everything translated to English, including file, folder, command, subagent, skill and hook names (`docs/phases/`, `docs/decisions/`, `RISKS.md`, `ARCHITECTURE.md`, `SECURITY_GUIDE.md`, `WORKLOG.md`, `/status`, `/new-phase`, `/close-phase`, `/prepare-pr`, `guard.sh`, `record-changes`). Stages are now `S0…` and phases `P01…`. CI checks renamed to Secrets, Authorship and Hook.
- Template reduced to Claude and security: `Makefile`, `.vscode/`, `.editorconfig`, `.gitattributes`, `.env.example`, `CONTRIBUTING.md`, CodeQL, Dependabot, CODEOWNERS and the issue and PR templates are removed. CI is down to three jobs: Secrets, Authorship and Hook. How to start and verify each project is written in `docs/SETUP.md` (phase P03).
- Claude template for any kind of development, no longer a website: `index.html`, `css/`, `js/`, GitHub Pages publishing and the `web-perf` skill are removed (still available as a global skill). `make test` and `make lint` detect the stack (npm, Python, Flutter, Go, Rust); `make dev`, `.claude/launch.json`, the CI setup and CodeQL's language are defined in phase P03. Definition of Done, rules and docs free of web assumptions.
- No license: `LICENSE` (MIT) is removed and the README states "all rights reserved". If a project goes public and reuse should be allowed, a license is chosen through an ADR.

### Removed
- Skills `claude-api`, `skill-creator` and `doc-coauthoring` (the first two ship with Claude Code and the account, and a pinned `claude-api` would go stale; `doc-coauthoring` overlapped with the template's own docs method), and `ANTHROPIC_THIRD_PARTY_NOTICES.md`, which no remaining skill needs.
- `docs/claude-settings-global.json`: its content is now a block in `docs/SECURITY_GUIDE.md` → *Global Claude Code settings*, since it is installed once per Mac, not per project.

### Security
- The agent's instructions (`AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, in any folder) are owner-only in every layer, so a prompt injection can't make the agent rewrite its own rules.
- `gh` writes go only to this repository (no gists, new repositories or `-R` to another one; no `GH_REPO`/`GH_HOST`), and the static deny list in `settings.json` covers every guardrail path, root and nested. A test checks that the hooks, the guard and CODEOWNERS name the same guardrails.
- CI checks that the README's test counts match the suites.
- `pre-commit` refuses any commit that changes the guardrails, however it was staged (owner: `GUARDRAILS_OWNER_CHANGE=1`), and refuses every commit when Gitleaks is missing. New `scripts/test-githooks.sh`, run in CI.
- Guard: `git config` read-only, no `git -c`, no `GIT_*` variables, no git plumbing that writes objects, the index or refs, no `gh alias`, more environment-dump forms blocked. 168 hook tests.
- Optional agent account (`AGENT_BOT=<login>`): write access only, and every PR into `main` needs the owner's approval as code owner (new `.github/CODEOWNERS`). Optional dev container where Claude sees only the project, built in CI when it changes.
- Simpler: one worklog entry per piece of work; light mode removes ROADMAP, RISKS and phases; the Records check keeps the Spanish diagrams in step with `docs/WORKFLOWS.md`.
- Tests for `setup-repo.sh` and `sync-from-template.sh` (fixed: a second `setup-repo.sh` run stopped silently); `sync --apply` copies only committed template files and never writes through symlinks; actionlint in CI; Dependabot keeps the scanner images current.
- Method order: Definition of Done split into before-the-PR (1–6) and after-the-merge (7); `/prepare-pr` requires closed phases and `development` up to date with `main`, and fills in the new PR template; `/status` reminds of the after-merge steps.
- Fail closed: the guard hook blocks if the guard is missing or crashes. The Records check requires a real worklog entry (dated heading, Why, Tested), counts Markdown under `.claude/` as code and only exempts PRs opened by Dependabot (as GitHub reports it, not the commit author).
- Guard round 5: commands are split by a quote-aware scanner instead of text patterns, so quotes can't hide commands (`echo " -m 'x" ; git push origin main ; echo "'"`), and subshells, `if`/`then`, `{ }`, `!`, `&`, redirections, `eval`, `sh -c` and `find -exec` no longer hide git; a commit or plain push after a branch or directory change in the same command is refused; main can't be moved, renamed or recreated locally or checked out in another worktree. New `pre-push` hook refuses pushes to `main` and force pushes, however they were typed. 232 guard tests, 19 git hook tests.
- Guard round 4: `git config` values bound to their own key; git inside `$( )`/backticks and `command --` wrappers blocked; quoted commit messages ignored by the git rules (no false positives on text); `git pull` blocked and merges only with `--no-ff`/`--no-commit`; `git -C` only for reading. `git am` covered by the hook tests.
- Guard reads the real git subcommand (no false positives on commit messages), refuses path-qualified or wrapped git, `VAR=value` before git, unexpected global options, `PATH`/`BASH_ENV`/loader variables, `rebase`, `am`, `notes`, and `cherry-pick`/`revert` without `--no-commit`.
- `pre-merge-commit` and `pre-applypatch` hooks run the same checks as `pre-commit`; protected directories replaced by symlinks are caught; file names read safely (`-z`). CI installs Gitleaks (pinned, checksum verified) so every hook test runs.
- Guardrails extended to `.github/` and the enforcement scripts (deny rules, hook and sandbox `denyWrite`): the agent can no longer weaken the CI or the checks that constrain it.
- Pushes are an allow-list: only `git push [-u] origin development` or a work branch; refspecs (`+HEAD:x`, `HEAD:main`), variables, other remotes and `--config-env` are blocked. Environment dumps from interpreters (`os.environ`, `process.env`) blocked. 107 hook tests, including the bypasses found by the Codex review.
- Docker no longer bypasses the sandbox; `main` requires up-to-date checks and squash merges are disabled.
- GitHub Actions bumped: `actions/checkout` v4.4.0 → v7.0.1 and `gitleaks/gitleaks-action` v2.3.9 → v3.0.0 (Node 20 is gone from GitHub runners; v3 only moves to Node 24). Pinned by SHA.

### Fixed
- A second `setup-repo.sh` run (to update the rulesets) replaced `PROJECT_NAME` again and rewrote the places a project's docs name it on purpose; it now replaces it only on the first run. Tested against the real GitHub API: merge settings and the main, development and tags rulesets apply as designed.
- CI: the guard tests failed on Linux runners (no `TMPDIR`), and the setup-repo tests on macOS (no Gitleaks for the pre-push hook).
- Hook and records tests depended on the current branch and on the system temp folder: they failed on `main` and inside the sandbox. They now run in throwaway repos under `$TMPDIR` and stop if `mktemp` fails.
- Dependabot had no cooldown (flagged by the new SAST job): new versions now wait 7 days.
- Guard: read-only commands that only mention `.claude/` (`... 2>/dev/null`, `git grep -- ':!.claude/skills'`) and reading `git config user.email` were blocked. Writes to protected paths are now checked per subcommand only for simple commands; anything with `cd`/`pushd`, loops, `find`/`xargs`, variables or command substitution stays strict. Also covers a bare `.claude` path, `dd of=`, `git checkout/restore --`, `patch`, `tar`, `unzip`, `rsync` and `git config --unset/--add`. 83 hook tests.
- `.claude/settings.json` had `Write(...)` deny rules, which Claude Code ignores (only `Edit(...)` rules apply to file tools); removed.
- `docs/RISKS.md` shipped an example risk marked High/OPEN, so every new project started with an open High risk; it is now a commented example.
- `setup-repo.sh` replaced `PROJECT_NAME` inside the README's "How to use this template" section; it now removes that section on the first run.
- New projects inherited the template's own CHANGELOG and WORKLOG history: `setup-repo.sh` now starts both empty on its first run and records the origin in `.claude/TEMPLATE_VERSION`.
- Claude could not fill in `.claude/launch.json` in phase P03: the deny rules covered all of `.claude/`. They now cover only settings, hooks, agents, commands and skills, matching the hook (new hook test).
- `setup-repo.sh` aborted halfway on private repos with GitHub Free (rulesets refused) and on a second run (duplicate ruleset). It now warns up front, skips existing rulesets, configures everything else and exits with an error if `main` could not be protected.
- `setup-repo.sh` replaced `PROJECT_NAME` inside a third-party skill script (`web-artifacts-builder`); skills and `README.es.md` are now excluded.
- `guard.sh` failed with macOS's bash 3.2 (`mapfile` does not exist and BSD `sed` does not understand `\n`): it exited with code 1, which Claude Code does not treat as a block, so **it blocked no shell command on Mac**. It is now bash 3.2 compatible and the tests pass on macOS.

<!--
Possible sections: Added, Changed, Deprecated, Removed, Fixed, Security
## [1.0.0] - YYYY-MM-DD
-->
