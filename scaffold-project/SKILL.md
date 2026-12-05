---
name: scaffold-project
description: Set up a new repository in a configured starting state — git, the GitHub repo and its settings, CLAUDE.md, README, .gitignore, editor and line-ending config, toolchain pin, and CI — from a table of house defaults the user reviews and changes before anything is created. Also fills the same gaps in an existing repository that lacks them. Use when the user wants to scaffold, bootstrap, initialise or set up a new repo or project, says "create the repo", "start a new project from my defaults", or when plan-project needs a repository for a greenfield project that does not have one yet.
---

# Scaffold a project repository

Take a project from nothing to a repository in the user's house starting
state: created, configured, committed, pushed, and ready for `plan-project` to
write `PRODUCT.md` and file the work breakdown into. The user sees every
default before anything is created and can change any of them.

The defaults live in `~/.claude/skills/docs/scaffold-defaults.md` (repo path:
`docs/scaffold-defaults.md`), with the reason for each. Read it at the start of
every run. Don't work from memory of it or from this skill: the user changes
their defaults by editing that file.

## When to use

- The user wants a new repository set up: "scaffold a project", "create the
  repo for X", "bootstrap a new app with my usual setup".
- `plan-project` is planning a greenfield project with no repository yet. It
  needs one before it can write `PRODUCT.md` or file tickets.
- An existing repository is missing the baseline (no CI, no `CLAUDE.md`,
  merged branches never deleted) and the user wants it brought up to standard.
- The stack was undecided at scaffold time and has now been chosen. Run again
  to add the stack layer.

Do not use this to decide what the project is, its stack, or its milestones.
That is `plan-project`. Don't use it to write application code or the walking
skeleton either: that is the first work item, planned with `plan-work`.

## Instructions

### 1. Find out what already exists

Before asking anything, look:

- **Is there a plan?** Check for `docs/projects/*.md`, `PRODUCT.md`, or a plan
  from this conversation. If `plan-project` has run, the name, description and
  stack are probably already decided. Take them from the plan, don't ask again.
- **Does the target folder exist, and is it a repo?** If it is, this is a
  **gap-fill run**: list which defaults it already meets (`git remote -v`,
  `gh repo view --json visibility,deleteBranchOnMerge,hasWikiEnabled,hasProjectsEnabled`,
  and the files present). Never overwrite an existing file. Offer to add what
  is missing, and treat anything that differs from the defaults as a decision
  someone made, not as a mistake.
- **Where do the user's other projects live?** Look at the parent folder of
  known repos. That folder is the location default.
- **Is `gh` authenticated?** Run `gh auth status`. If it isn't, ask the user to
  run `! gh auth login` before going further, rather than finding out at the
  push.

### 2. Ask what has no default

Ask only for what the defaults doc lists as **asked every time** and step 1
couldn't answer: name, one-line description, stack. Ask them together, in one
message.

For the stack, accept **undecided**. This is the normal answer before
`plan-project` has run, and the scaffold is still useful without one. Don't
push the user to pick a stack here. Choosing one belongs to `plan-project`.

### 3. Show the defaults, and take changes

Present the defaults doc's tables as **one** table, resolved for this project:
the actual path, the actual visibility, the actual `.gitignore` template name,
and whether CI and LFS apply. Each row gets a short **Why**, so dropping a
default is an informed choice. Mark which rows are outward-facing (creating the
GitHub repo, pushing).

Then ask: **"Any changes before I create it?"** Apply what the user changes,
show only the rows that changed, and ask again until the user approves.
Recommend against a change only when it removes something the Why column says
has already cost real work, and accept the user's answer either way.

Approving the table approves the outward-facing steps it lists. If something
outward-facing changes later (the name is taken, visibility changes), stop and
confirm again.

**If the repository will be public, confirm that on its own line before
creating it.** That is the one choice here that can't be taken back.

### 4. Build it locally

For a new repository, in the target folder, on `main`:

```bash
git init -b main
```

**On a gap-fill run, work in a worktree on a new branch, never in the user's
working copy**, which may hold uncommitted work the scaffold must not touch:

```bash
git -C "<repo>" fetch origin
git -C "<repo>" worktree add -b chore/repository-baseline "<scratch path>" "origin/<default>"
```

1. **The stack layer first, if there is a stack.** Use the ecosystem's own
   generator (`npm create …`, `cargo new`, `uv init`, Godot's project manager,
   `mvn archetype:generate`) rather than writing its files by hand. It knows the
   current layout better than memory does. Then pin the toolchain in the file
   the ecosystem reads. Generators often write their own `.gitignore` and
   `README.md`. Merge the house versions into them rather than overwriting
   them.
2. **The house files**, from the templates in the defaults doc: `README.md`,
   `CLAUDE.md`, `.gitignore` (the stack template from
   `gh api "gitignore/templates/<Name>" -q .source`, then the house block),
   `.editorconfig`, `.gitattributes`, and CI if the stack is decided. Fill each
   one with what is true now. Omit a section that has nothing true to say yet
   instead of writing a placeholder.
3. **LFS, if chosen:** `git lfs install --local` and the `track` patterns in
   `.gitattributes` *before* the first commit that adds a binary file. Files
   committed before tracking stay in plain git history.
4. **If the repo will be public**, add `docs/projects/` to `.gitignore`, since
   `plan-project` writes plans there.

### 5. Verify before committing

Each of these is a gate. Run each one on its own and report its result.

- **The stack's check and test commands run locally and pass**, the same ones
  CI runs. A workflow whose command has never been run is a guess about it.
  Run it once more against something deliberately broken, such as a failing
  assertion or a syntax error, to confirm it can actually go red. Then revert.
  If the tests need a service such as a database, start a throwaway one
  configured the way CI configures it, not the user's development instance
  and its data.
- **Nothing ignored was staged, and nothing secret.** Check `git status
  --short` against the files you meant to create, and `git check-ignore -v
  .env` (if one exists) to confirm the ignore rule actually matches it.
- **CI YAML parses.** If `actionlint` is installed, run it.

### 6. Commit, create the remote, and push

One commit on `main`. An empty repository has no base to open a pull request
against, so this is the one commit that doesn't go through one:

```bash
git add -A
git commit -m "Chore - Scaffold the repository"
gh repo create "<name>" --private --source . --push --description "<description>"
```

Use `--public` only if step 3 confirmed it. If `gh repo create` fails because
the name is taken, stop and ask. Don't invent a variant name.

**On a gap-fill run, commit on the worktree's branch and open a pull request
with `create-pr`**, even if the project commits straight to its default branch:
the user should review the files together. If `.gitattributes` changed, stage
with `git add --renormalize .` and check that only the intended files are
staged, since a new line-ending rule can rewrite every file it matches.

### 7. Configure the settings, then read them back

```bash
gh repo edit --delete-branch-on-merge --enable-wiki=false --enable-projects=false \
  --enable-squash-merge --squash-merge-commit-message pr-title-commits \
  --enable-merge-commit=false --enable-rebase-merge=false
gh repo view --json name,visibility,defaultBranchRef,deleteBranchOnMerge,hasWikiEnabled,hasProjectsEnabled,hasIssuesEnabled,squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed
gh api "repos/{owner}/{repo}" -q '"\(.squash_merge_commit_title) \(.squash_merge_commit_message)"'
```

Pass only the flags for settings the user kept. `pr-title-commits` reads back
from the API as `PR_TITLE COMMIT_MESSAGES`. Compare everything against the
approved table and report any mismatch: a setting sent but not applied looks
applied until something depends on it.

### 8. Wait for CI's first run

**The scaffold isn't finished until the first CI run has passed.** A green
local run can rest on what the machine already has (a cached build tool, an
installed SDK) that a fresh runner lacks. On `readlater`, CI failed downloading
Maven, which the local wrapper had cached and never fetched.

```bash
gh pr checks <number> --watch        # gap-fill run, on its pull request
gh run watch "$(gh run list --limit 1 --json databaseId -q '.[0].databaseId')" --exit-status
```

If it fails, read `gh run view <id> --log-failed` or use `triage-ci`. Rerun
**once**, only for something visibly transient, such as a download whose URL
you have confirmed resolves, and report both runs. Fix any other failure.

### 9. Hand over

On a gap-fill run, first `git worktree remove` it, and check that `git status`
in the user's working copy matches what step 1 saw.

Report, briefly:

- the local path and the GitHub URL;
- the files created, and the settings confirmed in step 7;
- each gate from step 5 and its result;
- the first CI run's result, and any rerun with the reason for it;
- what was deliberately not created (key documents, CI if there is no stack),
  and what will create it.

Then name the next step. Usually that is `plan-project`, which will write
`PRODUCT.md`, the plan, and the tickets into this repository. If `plan-project`
called this skill, return to its step 4. If the stack was undecided, say that
running this skill again once it is chosen adds the stack layer and CI.

## Guidelines

- **Never overwrite an existing file.** On a gap-fill run, show in the table
  what each change adds to it, and let the user decide.
- **Every default can be changed. None can be skipped silently.** A default the
  user didn't see is a decision made for them.
- Ask only what the defaults doc, the plan, or the folder can't answer.
- Don't create key documents as empty stubs. A `FEATURES.md` that says nothing
  is a key document that is wrong from its first commit, and CLAUDE.md's
  keep-it-current rule then applies to a fiction.
- If the user changes the same default on two projects in a row, offer to
  change it in the defaults doc rather than asking a third time.
- Keep generated files short and true. Every line in a scaffolded `CLAUDE.md`
  is read by every future session.
