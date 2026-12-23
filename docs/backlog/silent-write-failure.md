# A failed write is silent under `save_on_switch`

2026-12-23

`save` in `lua/tmxr-navigator/init.lua` wraps `:update` and `:wall` in `pcall`
and drops every error, so a read-only or unwritable file is left unsaved with no
message while the focus moves to tmxr. vim-tmux-navigator catches only E32
(`update`) and E141 (`wall`), the "no file name" errors, and stays in the editor
on any other error. Found by reading the code, not run.

Options: do as vim-tmux-navigator does; move to tmxr but show the error; or keep
moving and dropping it.
