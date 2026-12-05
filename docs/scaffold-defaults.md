# Scaffold Defaults

What a new repository starts with. Used by the `scaffold-project` skill, which
shows this table to the user, takes their changes, and builds the result.

**Edit this file to change the defaults for every future project.** The skill
reads it each time and holds no defaults of its own, so a change here is the
whole change.

Each default is here because a repository went without it and that cost
something. `readlater` shipped with no CI, no `CLAUDE.md`, and branches that
were never deleted after merging. Worldbuilder, Tidemark and Overburden each
added the same baseline by hand, one at a time. The **Why** column keeps the
reason with the default, so a user deciding whether to drop one can see what
they would give up.

## The defaults

### Asked every time, no default

| Setting | Notes |
| --- | --- |
| Name | The repository name and the folder name. |
| One-line description | Used for the GitHub description, the README's first line and `CLAUDE.md`'s opening line. |
| Stack | Language, framework, engine and version, or **undecided**. If undecided, the stack layer is skipped and added by running the skill again once `plan-project` decides it. |

### Repository

| Setting | Default | Why |
| --- | --- | --- |
| Location | Beside the user's other projects (the parent folder of existing repos, e.g. `~/Desktop/<Name>`) | A project somewhere else gets forgotten, and its sibling skills are not found next to it. |
| Host | GitHub, under the authenticated `gh` user | Every skill in this repo uses `gh` first. |
| Visibility | **Private** | Making a repo public can be done later; making it private again can't undo the exposure. Plans, deadlines and unreleased ideas end up in a repo sooner than expected. |
| Default branch | `main` | The skills assume it; `create-pr` detects the default branch, but people and scripts often don't. |
| Delete branch on merge | **On** | Without it, merged branches pile up forever. One project reached 131. |
| Issues | On | The tracker `plan-project` and `file-issue` file into. |
| Wiki | Off | Documentation lives in the repo, where a change and its docs can land in one pull request. |
| Projects (boards) | Off | Milestones and issue dependencies hold the sequence; a board is a second copy. |
| Merge methods | **Squash only**, commit message set to the PR title plus the list of branch commits (`pr-title-commits`) | One PR becomes one commit on `main`, titled with the PR title, which already follows the house format. It can be undone with one `git revert`, and review-fix commits don't pile up on `main`. `pr-title-commits` uses the PR title even for a one-commit PR, where GitHub's default would use the commit's title. The cost: separate commits on a branch (a `Docs -` commit beside a `Feature -` one) become one commit on `main`, and checking that a PR landed means checking its merge commit, since the branch's own commits never reach `main`. |
| License | None if private; ask if public (recommend MIT) | A private repo without a license is all rights reserved, which is what's wanted. A public one without a license can't legally be reused. |

### Files

| File | Default | Why |
| --- | --- | --- |
| `README.md` | Name, description, and how to run it ("nothing to run yet" until the skeleton exists) | The first thing anyone reads. Starting with what's actually true is easier than auditing it later. |
| `CLAUDE.md` | The template below | Repo-specific practice. The global habits already load from `~/.claude/CLAUDE.md`, so this doesn't repeat them. |
| `.gitignore` | GitHub's template for the stack, plus the house block below | The house block keeps secrets and per-developer settings out of every repo, whatever the stack. |
| `.editorconfig` | UTF-8, LF, final newline, trim trailing whitespace | Stops diffs that are only whitespace. |
| `.gitattributes` | `* text=auto eol=lf` | Line endings stay the same across macOS, Linux and Windows checkouts. |
| Git LFS | Off; **on** for games and anything with art, audio or models | Binary assets in plain git make every clone carry every version of every file. |
| Toolchain pin | On, in the file the ecosystem reads (`.nvmrc`, `.python-version`, `.godot-version`, `rust-toolchain.toml`, `.tool-versions`) | CI and every machine then run the same version, and CI reads it from the same file. |
| `.env.example` | Only if the stack reads environment variables | The example is committed; real values never are. |
| CI (`.github/workflows/ci.yml`) | On push to `main` and on every pull request, running the stack's check and test commands. **Skipped if the stack is undecided** | A workflow with nothing real to run is a green check that means nothing. CI arrives with the stack, or with the walking skeleton. |
| `docs/projects/` | Created for `plan-project`; **ignored in git if the repo is public** | Where the project plan goes. Plans hold what a public repo shouldn't publish. |
| `PRODUCT.md`, `DESIGN.md`, `FEATURES.md`, `DEPLOY.md` | **Not created** | `plan-project` writes `PRODUCT.md` from what scoping actually established. Empty stubs are key documents that are wrong from day one, and nobody notices. |

### Explicitly not included

- **Application code, or a walking skeleton.** That is `plan-project`'s M1, and
  it's a work item with a plan, not scaffolding.
- **Milestones and tickets.** `plan-project` files them.
- **Branch protection.** It's unavailable on private repos on GitHub's free
  plan. The rule against stacked PRs is enforced by a machine-local hook, not
  by the repo.

## Templates

### `CLAUDE.md`

```markdown
# <Name>

<One-line description.> <Who builds it, and the current goal if there is one.>

## How work moves

One item at a time, each step waiting for the one before it:

1. **An issue exists first**, with its milestone and `blocked by` / `blocks`
   edges, or a `bug` / `enhancement` label.
2. **A plan goes on that issue (`plan-work`), and work stops** until the plan is
   approved.
3. **Build it, then open one pull request** (`create-pr`).
4. **Report what CI says. Do not merge.** The developer reviews and merges.
5. **Verify it landed** on `main`, then take the next item.

The skills named here live in a separate repository and install to
`~/.claude/skills`; a fresh clone has these conventions but not the tooling.

## Tech

<!-- One row per decided choice. Change any of these only after asking. -->

| Area | Choice |
| --- | --- |
| <Language / framework / engine> | <name and pinned version, and the file that pins it> |
| Tests | <runner, and the command> |
| CI | GitHub Actions: <what it runs> |

## Running it

<The commands to install, run, check and test. "Nothing to run yet" until there
is something.>
```

Leave out any section with nothing true to say yet, rather than writing a
placeholder in it. A placeholder reads as a fact.

### `.gitignore` house block

Appended after the stack's template:

```gitignore
# OS and editor noise
.DS_Store
Thumbs.db
.idea/
.vscode/*
!.vscode/extensions.json

# Environment: the example is committed, real values never are.
.env
.env.*
!.env.example

# Claude Code's per-developer settings. They hold absolute paths into one home
# directory, so committing them breaks them for everyone else.
.claude/settings.local.json
```

Fetch the stack's template rather than writing it from memory:

```bash
gh api gitignore/templates -q '.[]'                 # the available names
gh api "gitignore/templates/<Name>" -q .source      # e.g. Node, Python, Godot, Rust
```

### `.editorconfig`

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true

[*.md]
trim_trailing_whitespace = false
```

Add an indentation rule for the stack's own convention (2 spaces for JS/TS and
YAML, 4 for Python, tabs for Go and GDScript) rather than imposing one style on
all of them.

### CI shape

```yaml
name: ci

on:
  push:
    branches: [main]
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      # Set up the toolchain from the pin file, not a version written here,
      # so the pin is the only place the version lives.
      - <setup step reading the pin file>
      - <install>
      - <lint / type check>
      - <test>
```

Linux only unless the project ships to more than one OS: test the environment
the thing actually runs in. Add a matrix only for a real platform difference,
like this repo's shell scripts on GNU and BSD userlands.
