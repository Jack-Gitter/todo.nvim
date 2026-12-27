# todo.nvim

A small Neovim plugin that toggles a floating window containing your todo file.

## Installation

With [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
  "Jack-Gitter/todo.nvim",
  config = function()
    require("todo").setup()
  end,
}
```

## Usage

Press `<leader>td` in normal mode to open or close the todo window.

Save with `:w` before closing. Closing the window may discard unsaved changes.

## Configuration

Pass any of these to `setup()` to override the defaults:

```lua
require("todo").setup({
  fullpath = vim.fn.expand("~/todo.md"), -- default: $XDG_CONFIG_HOME/todo.md
  keymap = "<leader>td",
  win_opts = { -- passed to nvim_open_win
    width = 80,
    height = 20,
    border = "single",
    title = "TODO",
  },
})
```

The window position is calculated from the default 80x20 size. If you change `width` or `height`, set `col` and `row` too to keep it centered.

## Requirements

- Neovim 0.9 or later
- The `XDG_CONFIG_HOME` environment variable must be set, even if you override `fullpath`
- Optional: a Markdown plugin for richer rendering of the todo file
