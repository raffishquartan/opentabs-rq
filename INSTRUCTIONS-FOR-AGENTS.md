# Instructions for agents: using this fork to get the improved and fixed OpenTabs

This repository (`raffishquartan/opentabs-rq`) is a fork of `opentabs-dev/opentabs`. It carries
fixes and improvements that upstream has not (yet) released. An agent that clones it on a new
machine, or that is asked to bring it up to date, follows this file.

`CLAUDE.fork.md` holds the rationale and the current list of `f/*` branches. This file is the
operating procedure. If the two disagree, `CLAUDE.fork.md` is the source of truth for the branch
design, and this file should be corrected.

## 0. The one rule that makes everything else work: keep `main` clean

**`main` must stay exactly equal to an upstream release tag. Never commit, merge, cherry-pick,
rebase fork work onto it, or edit any file on it. No exceptions, including docs, tooling, config,
this file and "tiny" fixes.**

This is the whole reason updating the fork is cheap. Because `main` has no fork commits, moving to a
new upstream release is `git reset --hard <tag>` plus a rebuild of the branches on top, with no merge
archaeology and no conflicts between fork work and upstream history. A single fork commit on `main`
breaks that: every later upgrade then needs a rebase or merge of diverged histories, and the fork
silently stops matching upstream. If a change seems to belong on `main`, it belongs on an `f/*`
branch (or the foundations branch) instead. If `main` has ever drifted, verify with
`git diff <tag> main` (must be empty) and reset it to the tag before doing anything else.

## 1. The model in one paragraph

`main` is a byte-identical copy of an upstream release tag. It never carries fork commits. Every
fork change lives on its own branch, and the runnable result is `exec-branch`, which is `main` plus
a `--no-ff` merge of the foundations branch and every `f/*` branch. `exec-branch` is always rebuilt
from the tag, never carried forward. **The branch to check out, build and run is `exec-branch`.**

| Branch | Role |
|---|---|
| `main` | Upstream release tag, unmodified. Rebase base for everything else. |
| `chore/extension-common-foundations` | `main` plus the shared tooling branches (Biome and git ignore `.worktrees/`, OpenSpec scaffold, fork docs, secret-scan hook, this file). Merged into every `f/*` branch. |
| `f/<feature>` | One logical change each, independently submittable upstream. |
| `exec-branch` | `main` + foundations + all `f/*`. This is what runs. |

## 2. First use on a new machine

1. Clone and add the upstream remote:

   ```bash
   git clone https://github.com/raffishquartan/opentabs-rq.git
   cd opentabs-rq
   git remote add upstream https://github.com/opentabs-dev/opentabs.git
   git fetch upstream --tags
   ```

2. Check out the runnable branch: `git checkout exec-branch`.
3. Install and build from the repository root: `npm install` then `npm run build`. Do not build a
   single package on its own, because that skips the extension bundle and hash recomputation.
4. Load or reload the extension (see "Reloading the Extension After Code Changes" in `CLAUDE.md`),
   then start the server: `node platform/cli/dist/cli.js start`. Set `OPENTABS_TELEMETRY_DISABLED=1`
   to keep telemetry off.
5. Smoke test: `node platform/cli/dist/cli.js status`, then call a benign tool such as
   `browser_list_tabs`.

Never do work on `main` (section 0), and never push to `upstream`. Only `origin` is pushed to.

## 3. Rule for new work

- Create each new `f/<feature>` branch from the tag that `main` is at.
- Immediately merge the foundations into it: `git merge --no-ff chore/extension-common-foundations`.
  Without the Biome part, a worktree under `<repo>/.worktrees/` makes `biome lint .` fail in the
  primary checkout with a nested-root-configuration error, which blocks pushes.
- Branch names must pass the branch-name policy hook, which is why the foundations branch uses the
  `chore/` prefix.
- One logical change per branch. Each OpenSpec change gets its own `f/<change>` branch whose first
  commit adds that change's folder under `openspec/changes/`.
- Never delete the foundations branches while the fork uses a `.worktrees/` layout.
- When upstream accepts a feature, drop it from the `exec-branch` rebuild and delete the branch.

## 4. Updating when upstream publishes a new release tag

1. Working tree clean (`git status`). Stash or commit first. Never discard unstaged changes without
   asking the user.
2. Find the newest tag, semver-sorted (never lexically):

   ```bash
   git fetch upstream --tags --prune --prune-tags
   git -c versionsort.suffix=- ls-remote --tags --refs --sort=-v:refname upstream 'v*' | head -n1
   ```

   Tags are global after fetch: use `vX.Y.Z`, not `upstream/vX.Y.Z`.
3. Back up first with local tags, for example `git tag backup-<yyyymmdd>-<branch> <branch>` for
   `main`, the foundations branch, `exec-branch` and each `f/*` branch. **Backup tags are local only
   and are never pushed.**
4. Reset `main` to the tag: `git checkout main && git reset --hard <tag>`, then
   `git push --force-with-lease origin main`.
5. Rebuild `chore/extension-common-foundations` on the new `main`: rebase or recreate its component
   branches (`f/biome-ignore-worktrees`, `f/openspec`, `f/gitignore-superpowers`,
   `f/fork-strategy-doc`, `f/fork-readme`, and the secret-scan hook branch) on `main`, then
   re-merge them with `--no-ff`.
6. Rebase each `f/<feature>` branch on the new `main` and merge the foundations into it. Before
   rebasing, check whether upstream now covers the change (`git cherry`, or read the release's
   commits). If it does, drop the branch instead.
7. Build a fresh `exec-branch` from the tag: `git checkout -B exec-branch <tag>`, merge the
   foundations, then merge every remaining `f/*` branch with `--no-ff`. Resolve conflicts in
   generated files (`dist/`, bundles, `tsbuildinfo`) by taking upstream's version and rebuilding.
8. Verify before it replaces the running server. All six must exit 0:
   `npm run build`, `npm run type-check`, `npm run lint`, `npm run knip`, `npm run test`,
   `npm run test:e2e`. Then reload the extension, restart the server and smoke test as in section 2.
9. Push with `--force-with-lease` per branch (`exec-branch`, the foundations, each rebased `f/*`).
   The pre-push hook runs the full build and tests; set `CI=true`.

Steps 8 to 10 of `README-HOWTO-UPDATEFORK-TO-MYSTREAM.md` (rebuild, restart, smoke test) and its
troubleshooting section are still valid. Its rebase-`main`-onto-the-tag steps are superseded by this
section, because `main` is reset to the tag rather than carrying fork commits.

## 5. If a clone has diverged after a history rewrite

The fork's published branches have been force-pushed before (a personal-detail scrub). A clone made
earlier keeps the old commits. After `git fetch origin`, reset each fork branch you use to its
`origin/` counterpart (`git reset --hard origin/<branch>`) only once the working tree is clean.

## 6. Hygiene for anything committed here

- Commit only with the configured fork git identity; check `git config user.name` first.
- Never put personal information in commits, branch names, PR descriptions, fixtures or docs: real
  names, email addresses, phone numbers, postal addresses, home-directory paths, or paths that
  reveal the local machine layout. Use placeholders such as `<primary-checkout>`.
- Do not edit `main` (section 0). Do not add fork-only files (this file, `CLAUDE.fork.md`, local config) to a
  branch that is going upstream as a PR; strip them from the PR diff.
- Comments describe current behaviour only. No TODO/FIXME markers.
