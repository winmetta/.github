# winmetta/.github

Org-wide defaults, shared AI-agent context, and the **starting point for workspace setup** for every repo in the [Win Metta](https://winmetta.org/about/) GitHub organization.

- [AGENTS-base.md](AGENTS-base.md): context for AI coding agents about Win Metta and the local workspace. The workspace root's `AGENTS.md` links to it. [AGENTS.md](AGENTS.md) is the agents file for this repo itself.
- [GEMINI-base.md](GEMINI-base.md): the Gemini / Antigravity additions to that context. The workspace root's `GEMINI.md` links to it. [GEMINI.md](GEMINI.md) is the one for this repo.
- [profile/README.md](profile/README.md): the public introduction displayed on the Win Metta GitHub organization's Overview tab
- [bootstrap-winmetta-dev.sh](bootstrap-winmetta-dev.sh): sets up everything for developing `winmetta-platform` and the related repos: workspace symlinks, repo clones, shared dev tools, git hooks, the platform's dependencies and its agent skills
- [scripts/bootstrap-winmetta-dev.test.sh](scripts/bootstrap-winmetta-dev.test.sh): tests for that script, run in a throwaway workspace with stub tools
- Machine setup (tools, git, shell, vim, terminal) is not here: it lives in [winmetta/bootstrap-dev-env](https://github.com/winmetta/bootstrap-dev-env)
- [.editorconfig](.editorconfig): shared indentation, line-ending and column settings for Markdown and shell scripts
- [.markdownlint.json](.markdownlint.json): shared markdownlint rules (long lines allowed)
- [.prettierrc.json](.prettierrc.json): Prettier settings for the Markdown in this repo (long lines are not re-wrapped)
- [lefthook.yml](lefthook.yml): git hooks for this repo: pre-commit checks (shellcheck, shfmt, markdownlint, prettier, gitleaks secret scan) and a Conventional Commits check on the commit message
- [.github/workflows/ci.yml](.github/workflows/ci.yml): the CI job `checks` that runs the same checks on every pull request
- [scripts/conventional-commit.sh](scripts/conventional-commit.sh): the Conventional Commits check shared by the git hook and CI
- [rulesets/default.json](rulesets/default.json): the branch ruleset for the default branch, the same as `winmetta-platform`'s
- [.vscode-base/](.vscode-base): the shared VS Code settings, tasks and recommended (optional) extensions for the whole workspace. The workspace root links `.vscode` to it. It is not named `.vscode` so that VS Code does not read it when you open this repo alone.

## Developer setup

Do these steps once, in order, then follow the README / `CONTRIBUTING.md` of the repo you want to work on.

### 1. Install tools

#### Required

- [Git](https://git-scm.com/downloads)
- [GitHub CLI (`gh`)](https://cli.github.com/)

#### Recommended

- [Visual Studio Code](https://code.visualstudio.com/download)
- AI coding tools used in Win Metta development:
  - **Google Gemini:** [Antigravity IDE and CLI](https://antigravity.google/download#antigravity-cli) (`agy`)
  - **Anthropic Claude:** [Claude desktop app](https://claude.com/download) (Claude Code) and Claude Code CLI (`claude`)
  - **OpenAI GPT:** [ChatGPT desktop app](https://openai.com/chatgpt/download/) and Codex CLI (`codex`)

### 2. Run the setup script

All Win Metta repos are cloned side by side under one **workspace root**. The recommended path is `~/winmetta`, but any path works (e.g. `~/Projects/winmetta`). The workspace root itself is not a git repo. It is just the folder that holds this `.github` clone and the other repo clones.

Clone this repo into the workspace root and run the setup script. It does everything below in one go:

```bash
WORKSPACE=~/winmetta   # or ~/Projects/winmetta, etc.
mkdir -p "$WORKSPACE" && cd "$WORKSPACE"
gh auth login          # if not already logged in
gh repo clone winmetta/.github
./.github/bootstrap-winmetta-dev.sh
```

It is safe to re-run: finished steps are skipped, and a failing step does not stop the others (every failure is listed at the end, with exit code 1). Steps, in order:

1. Checks that `git` and `gh` are installed and `gh` is logged in.
2. Links the shared workspace files into the workspace root (layout below), so editors and AI agents opened anywhere in the workspace pick up the shared context.
3. Clones `agent-skills`, `bootstrap-dev-env` and `winmetta-platform`, plus the private `winmetta-platform-private` if you have access (it is skipped with a warning if you do not). Existing clones are left alone.
4. Runs [`bootstrap-dev-env/bootstrap.sh`](https://github.com/winmetta/bootstrap-dev-env#readme): mise, the CLI tools, shared git settings, the shell prompt and helpers, editors and the terminal profile (macOS; Linux and Windows are planned). Run it with the `--containers` option by hand if you need Docker.
5. Installs this repo's git hooks (`lefthook install`).
6. Runs `winmetta-platform/scripts/setup-local-dev.sh`: Node, locked dependencies and the Playwright browser.
7. Checks that the `winmetta-platform` agent skills are installed: `add-dhamma-post` (part of that repo) and `bash-scripting` (from [`winmetta/agent-skills`](https://github.com/winmetta/agent-skills)). A missing catalog skill is installed with `npx skills`.
8. Installs the shared skills `bash-scripting`, `pr-description`, `skill-maintainer`, `local-change-review`, `local-pr-review`, `colima-macos-arm64`, `burmese-pali-orthography`, `explore-feature-idea`, `github-repo-setup` and `gemini-language-review` for your user (`npx skills ... -g`), so Antigravity, Claude Code, and Codex have them in every repo under the workspace and anywhere else. Skills you already have are skipped. The Colima skill guides container setup and troubleshooting; installing it does not install container tools, start a VM or select a Docker context.

Options: `--skip-tools` (step 4, when the machine is already set up), `--skip-platform` (step 6), `--dry-run` (print what would change and change nothing). If the Command Line Tools installer asks you to finish, do that and rerun the script. Open a new terminal afterwards so mise is active.

```text
<workspace>/
├── .github/                          # this repo
├── .editorconfig -> .github/.editorconfig
├── .markdownlint.json -> .github/.markdownlint.json
├── .vscode -> .github/.vscode-base
├── AGENTS.md -> .github/AGENTS-base.md
├── GEMINI.md -> .github/GEMINI-base.md
├── agent-skills/                     # the shared skill catalog
├── bootstrap-dev-env/                # machine setup
├── winmetta-platform/
├── winmetta-platform-private/        # if you have access
└── <repo-name>/                      # other winmetta repos, cloned as needed
```

#### Open the workspace root in VS Code

Open the workspace root as a folder. There is no `.code-workspace` file to maintain: every repo cloned under the root appears in the Explorer, and Source Control detects new repos by itself.

```bash
code "$WORKSPACE"
```

The root's `.vscode` links to `.github/.vscode-base`, which holds `settings.json` (shared editor settings), `tasks.json` (**Tasks: Run Task** entries for the setup, lint and Markdown scripts, which run from the workspace root) and `extensions.json` (a prompt for the recommended extensions). Edit the files in `.github/.vscode-base/`, never through a copy.

**A `.vscode/` folder inside a repo is not read when you open the workspace root.** VS Code reads settings, tasks and `extensions.json` from the `.vscode` folder of the folder you open. The multi-root documentation describes a `.vscode` folder "in each root folder" and says nothing about nested ones, so a repo's own `.vscode/settings.json` or `extensions.json` is expected to be ignored here. Put a setting every repo needs in `.github/.vscode-base/settings.json`, and open that repo alone as a folder when it needs its own `.vscode`. This is based on the documentation as of 2026-11-29, which does not state it outright. Re-check the current official documentation ([workspaces](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces), [settings](https://code.visualstudio.com/docs/configure/settings)), or test it, before relying on it or after a VS Code upgrade. Don't take an AI agent's memory as the source.

### 3. Clone other repos

The script clones the repos above. For any other org repo, clone from the workspace root, so it lands in `<workspace>/<repo-name>/`:

```bash
cd "$WORKSPACE"
gh repo list winmetta --limit 100          # see what exists
gh repo clone winmetta/<repo-name>         # clone one repo
```

### 4. Agent skills

Skills useful in more than one repo live in [`winmetta/agent-skills`](https://github.com/winmetta/agent-skills). The setup script installs `bash-scripting`, `pr-description`, `skill-maintainer`, `local-change-review`, `local-pr-review`, `colima-macos-arm64`, `burmese-pali-orthography`, `explore-feature-idea`, `github-repo-setup` and `gemini-language-review` from it for your user: the files go in `~/.agents/skills/<name>/` (read by Antigravity and Codex) and `~/.claude/skills/<name>` links to them (read by Claude Code). `winmetta-platform` also ships `bash-scripting` next to its own `add-dhamma-post`, so contributors who skip the script still get it from the repo. Start a new agent session after installing. Update the user-level skills with `npx skills update -g`. To add another catalog skill by hand:

```bash
npx skills@latest add winmetta/agent-skills --skill <name> -a claude-code -a codex -g
```

### 5. Set up the repo

Each repo owns its own setup (language runtime, dependencies, browsers), documented in its `README.md` / `CONTRIBUTING.md` / `AGENTS.md`. These override this file. For example, `winmetta-platform` provides `./scripts/setup-local-dev.sh`.

| Repo                | Start here                                                                                                                                                                                                                                                                                                 |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `winmetta-platform` | [CONTRIBUTING.md](https://github.com/winmetta/winmetta-platform/blob/main/CONTRIBUTING.md), [developer guide](https://github.com/winmetta/winmetta-platform/blob/main/docs/developer-guide.md), [implementation plan](https://github.com/winmetta/winmetta-platform/blob/main/docs/implementation-plan.md) |

## Reference

### Checks, CI and branch rules

The same checks run in two places, so a skipped hook cannot get past them:

- **Locally**, as git hooks ([lefthook.yml](lefthook.yml)); install them once in each clone with `lefthook install`.
- **In GitHub Actions** ([.github/workflows/ci.yml](.github/workflows/ci.yml)), as one job called `checks` on every pull request and push to `main`. It installs the same tools with mise at pinned versions, runs `lefthook run pre-commit --all-files` (shellcheck, shfmt, markdownlint, prettier, actionlint and gitleaks), scans the whole git history with gitleaks, and checks that the PR title and every commit subject follow [Conventional Commits](https://www.conventionalcommits.org/) with [scripts/conventional-commit.sh](scripts/conventional-commit.sh). The PR title is checked because a squash merge turns it into the commit subject. To update a pinned tool, look up the latest version (`mise latest <tool>`) and change it in the workflow.

The default branch follows the same rules as `winmetta-platform`, kept in [rulesets/default.json](rulesets/default.json): no deleting it or force-pushing to it, changes only through a pull request that is squash-merged, stale approvals dismissed when new commits are pushed, all review threads resolved, and the `checks` job passing. The file has an empty bypass list, but the live ruleset lets repository admins bypass it (repository role `5`, mode `always`), as [AGENTS-base.md](AGENTS-base.md) describes, so add that entry when you apply the file. The bypass is for minor changes only; everything else goes through a pull request. The repository settings that go with it are squash merge only, delete the branch after merge, the squash commit taking the PR title and description, and secret scanning with push protection on. A repository admin applies them once:

```bash
gh api -X POST repos/winmetta/.github/rulesets --input rulesets/default.json
gh api -X PATCH repos/winmetta/.github -F allow_merge_commit=false -F allow_rebase_merge=false -F delete_branch_on_merge=true -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=PR_BODY
gh api -X PATCH repos/winmetta/.github -f 'security_and_analysis[secret_scanning][status]=enabled' -f 'security_and_analysis[secret_scanning_push_protection][status]=enabled'
```

### Example: `winmetta-platform`

`winmetta-platform` is an [Astro](https://astro.build/) static site with React islands, Tailwind CSS and shadcn/ui, in an npm-workspaces monorepo run with Turborepo. Its own `./scripts/setup-local-dev.sh` installs Node 24 and npm 11 (from `.nvmrc` and `packageManager`), locked dependencies and the Playwright browser. Tooling: ESLint, Prettier, TypeScript, Vitest for unit tests and Playwright for browser smoke tests. No Docker, database or env file is needed for local work. Terraform and Azure tooling arrive with Phase 2 deployment and are not installed yet.

## Editing AGENTS-base.md

Edit `.github/AGENTS-base.md` (the workspace-root `AGENTS.md` is just a symlink to it; `.github/AGENTS.md` is only for this repo), then commit and push from inside `.github/`. Other developers get the update with `git -C .github pull`.
