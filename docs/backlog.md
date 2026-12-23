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

## `setup` ignores `vim.g.tmxr_navigator_no_mappings`

Only `plugin/tmxr-navigator.lua` reads the variable, passing it into its own
`setup` call. A later `setup(opts)` without `no_mappings` starts from `defaults`
in `lua/tmxr-navigator/init.lua` and maps the keys anyway, against the README,
which says the variable leaves the mappings out. Found by reading the code, not
run. Not fixed.

## `C-\` back to tmxr skips `disable_when_zoomed` and `preserve_zoom`

The `dir == "p"` branch of `navigate` runs `select-pane -l` without reading
either option, so it can leave a zoomed window with `disable_when_zoomed` on,
and it sends no `-Z` with `preserve_zoom` on. vim-tmux-navigator
(`s:TmuxAwareNavigate`) applies both to "previous" too. One path for leaving
nvim would fix it. Found by reading the code, not run. Not fixed.

## `setup({ no_mappings = true })` deletes mappings without checking them

`setup` calls `vim.keymap.del` on every key in `M.keys` once it has mapped them.
A key the user has since remapped loses the user's mapping. A key the user has
since deleted makes `setup` raise "E31: No such mapping" (that `vim.keymap.del`
does so was checked in nvim; the plugin path was not run). The likeliest case is
a mapping made before the plugin loaded: the `setup` call in `plugin/`
overwrites it, and a later `setup({ no_mappings = true })` deletes the key.
Checking who owns the mapping at delete time would not catch that, since by then
it is the plugin's. Not fixed.

## A failed write is silent under `save_on_switch`

`save` wraps `:update` and `:wall` in `pcall` and drops every error, so a
read-only or unwritable file is left unsaved with no message while the focus
moves to tmxr. vim-tmux-navigator catches only E32 (`update`) and E141 (`wall`),
the "no file name" errors, and stays in the editor on any other error. Whether
to do the same is to be decided. Found by reading the code, not run. Not fixed.

## `C-\` still goes to tmxr after a window change made without the plugin

Outside tests, only `navigate` clears `tmxr_was_last`. After coming back from a
tmxr pane and changing nvim windows with `C-w` or the mouse, `C-\` goes to tmxr
rather than to nvim's previous window. vim-tmux-navigator clears its flag on
`WinEnter`. Found by reading the code, not run. Not fixed.

## Settled

- No refactor plan (2026-12-23): `lua/`, `plugin/` and `tests/` have one
  responsibility per file, no long function, and names that follow Neovim,
  vim-tmux-navigator or "Naming" in [AGENTS.md](../AGENTS.md).
