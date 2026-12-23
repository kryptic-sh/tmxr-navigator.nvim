# `setup` gets the mappings and the call order wrong

2026-12-23

All in `setup` (`lua/tmxr-navigator/init.lua`) and its call in
`plugin/tmxr-navigator.lua`.

- **`vim.g.tmxr_navigator_no_mappings` is ignored by a later `setup`.** Only
  `plugin/` reads the variable, passing it into its own call. A later
  `setup(opts)` without `no_mappings` starts from `defaults` and maps the keys
  anyway, against the README, which says the variable leaves the mappings out.
  Found by reading the code, not run.
- **A `setup` call made before `plugin/` runs is undone.** `plugin/` calls
  `setup` with `no_mappings` alone, so every option the user set goes back to
  its default, and `no_mappings` to what the variable says. It happens with
  Neovim packages or `vim.pack.add` and a `setup` call in `init.lua`, not with
  lazy.nvim, which sources `plugin/` before calling `setup`. A fix has `plugin/`
  keep the options already set. Found by reading the code, not run.
- **`setup({ no_mappings = true })` deletes mappings without checking them.** It
  calls `vim.keymap.del` on every key in `M.keys` once it has mapped them. A key
  the user has since remapped loses the user's mapping. A key the user has since
  deleted makes `setup` raise "E31: No such mapping" (that `vim.keymap.del` does
  so was checked in nvim; the plugin path was not run). The likeliest case is a
  mapping made before the plugin loaded: the `setup` call in `plugin/`
  overwrites it, and a later `setup({ no_mappings = true })` deletes the key.
  Checking who owns the mapping at delete time would not catch that, since by
  then it is the plugin's.
