# Backlog

## Scope PR CI runs to the jobs a change needs (asked by the owner, 2026-11-28)

A pull request runs every CI job, whatever files it touches. Run only the jobs
whose inputs changed, judged from the PR's changed files. Not started.

- **What exists:** pull requests run `ci.yml` in full; no workflow filters by
  path.
- **How, without a new dependency:** a first job lists the PR's changed files
  against its base (`git diff --name-only`) and maps them to the jobs that need
  them, and the other jobs read its outputs in their `if:`. Changes to
  `.github/`, the lockfile or the toolchain pin select everything; in a Cargo
  workspace a changed crate selects its reverse dependencies too. A path-filter
  action such as `dorny/paths-filter` would be a new dependency, which is the
  owner's call.
- **Keep:** pushes to the default branch, tags and scheduled runs still run
  everything. A skipped job says why in the run summary rather than passing
  silently, and since a job skipped by `if:` reports as skipped, required checks
  and any release job's `needs` must tolerate it; one summary job to require is
  the usual answer.

## Write a refactor plan: file sizes, seams and names (asked by the owner, 2026-12-23)

No file is near the limits under "File size" in [AGENTS.md](../AGENTS.md), so no
split is pending. What is left is a check of names and responsibilities against
"Finding a seam" and "Naming" there. Not started.

- **Scope:** `lua/tmxr-navigator/init.lua`, `plugin/tmxr-navigator.lua`,
  `tests/run.lua` and `tests/integration.sh`.
- **Leave alone:** names fixed by Neovim or taken from vim-tmux-navigator.
- **Result:** a plan of the changes worth making, or this entry deleted if there
  are none.

## `setup` ignores `vim.g.tmxr_navigator_no_mappings`

Only `plugin/tmxr-navigator.lua` reads the variable, passing it into its own
`setup` call. A later `setup(opts)` without `no_mappings` starts from `defaults`
in `lua/tmxr-navigator/init.lua` and maps the keys anyway, against the README,
which says the variable leaves the mappings out. Found by reading the code, not
run. Not fixed.
