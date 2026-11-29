# AGENTS.md: the `.github` repository

Read [AGENTS-base.md](AGENTS-base.md) first. It holds the organization-wide rules for every Win Metta repo (the workspace-root `AGENTS.md` links to it), and everything there applies here too. This file covers only what is specific to the `winmetta/.github` repo. Where the two differ, this file wins for this repo.

## What this repo is

The organization's `.github` repository: the public profile ([profile/README.md](profile/README.md)), the shared agent context for the whole workspace, the shared editor settings and the one-command workspace setup. [README.md](README.md) lists every file.

## Which file is which

- [AGENTS-base.md](AGENTS-base.md) and [GEMINI-base.md](GEMINI-base.md) are for the **workspace root** (usually `~/winmetta`). The root's `AGENTS.md` and `GEMINI.md` are symlinks to them. Edit these to change what agents read in every repo.
- [AGENTS.md](AGENTS.md) and [GEMINI.md](GEMINI.md) (this file and its Gemini counterpart) are for **this repo** only. Don't link them into the workspace root.
- [.vscode-base/](.vscode-base) holds the shared VS Code settings, tasks and extension recommendations. The root's `.vscode` is a symlink to it. It is not named `.vscode` so VS Code ignores it when this repo is opened alone.
- Keep the `-base` names. The root symlinks, [bootstrap-winmetta-dev.sh](bootstrap-winmetta-dev.sh), its test and the README all refer to them.

## Commands

Run them from the workspace root (the parent of this repo), or use the tasks in `.vscode-base/tasks.json`:

- Test the setup script: `bash .github/scripts/bootstrap-winmetta-dev.test.sh`
- Lint shell scripts: `shellcheck -s bash -x -P SCRIPTDIR .github/*.sh .github/scripts/*.sh` and `shfmt -d .github/*.sh .github/scripts/*.sh`
- Check Markdown: `markdownlint-cli2 '.github/*.md'` and `prettier --check '.github/*.md'` (fix with `--fix` and `--write`)
- Git hooks: `lefthook install` once per clone; they run the same checks, `gitleaks` and the Conventional Commits check. CI (`.github/workflows/ci.yml`, job `checks`) runs them again and the ruleset requires it.

## Conventions

- `bootstrap-winmetta-dev.sh` runs on a fresh Mac, so it stays on bash 3.2, passes `shellcheck` and `shfmt`, and is safe to re-run. Change its behaviour together with `scripts/bootstrap-winmetta-dev.test.sh` and the README's "Developer setup".
- When the setup changes what it links into the workspace root, update the layout diagram in the README and the matching text in `AGENTS-base.md` in the same change, and add a migration for links older versions created.
- Changing `rulesets/default.json` or any repository setting needs the user's explicit confirmation (see `AGENTS-base.md`).
- This repo is public. Keep people, roles, access and operations details out of it; they belong in `winmetta-platform-private`.
