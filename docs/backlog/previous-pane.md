# `C-\` ("previous") strays from vim-tmux-navigator

2026-12-23

Both are in `lua/tmxr-navigator/init.lua`, found by reading the code, not run.

- **Going back to tmxr skips the zoom options.** The `dir == "p"` branch of
  `navigate` runs `select-pane -l` without reading `disable_when_zoomed` or
  `preserve_zoom`, so it can leave a zoomed window with the first on, and it
  sends no `-Z` with the second on. vim-tmux-navigator (`s:TmuxAwareNavigate`)
  applies both to "previous" too. One path for leaving nvim would fix it.
- **It still goes to tmxr after a window change made without the plugin.**
  Outside tests, only `navigate` clears `tmxr_was_last`. After coming back from
  a tmxr pane and changing nvim windows with `C-w` or the mouse, `C-\` goes to
  tmxr rather than to nvim's previous window. vim-tmux-navigator clears its flag
  on `WinEnter`.
