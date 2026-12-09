# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-09

First tagged release.

### Added
- **`:Tweaker [group…]`**: opens an editable floating window with live preview
  - With no arguments, lists the highlight groups under the cursor (treesitter, LSP semantic tokens, `:syntax`, extmarks), the group that paints the cell first, with a leader line to the cursor and the cursor location marked
  - With group names (completes highlight groups), edits those groups instead
  - Columns `SOURCE · GROUP · FG · BG · PRIORITY`; only FG and BG are editable. Values are `#rrggbb` or `NONE`, applied live with `nvim_set_hl` as you type
  - `<Tab>`/`<S-Tab>` move between cells, `<M-Up>`/`<M-Down>` step the R/G/B component under the cursor, `q`/`<C-c>` close
- **Linked groups**: explicit links and treesitter captures inherited through the `@`-hierarchy show as `group → target`
  - Typing a color unlinks the group live (shown as `✗` with the target struck through); deleting the value restores the link
  - `<C-t>` switches the row to editing the link target itself
- **Per-colorscheme overrides**: stored as JSON and re-applied on startup and on every `ColorScheme` event
  - `:TweakerSave` writes them to disk, `:TweakerLoad` discards unsaved edits and reloads from disk, `:TweakerToggle` turns all overrides off/on for comparison, `:TweakerOpenOverrides` opens the JSON file
- **`:TweakerBake[!] [name]`**: writes the current highlights (base colorscheme + tweaks) to a standalone `stdpath("config")/colors/<name>.lua` and switches to it
  - Defaults to `<active>-tweaked`; on a scheme tweaker baked, re-bakes it in place. The bang is needed to overwrite a different existing file
  - Every color is hoisted into a named palette variable (`red_1`, `light_blue_2`, …) named in OKLCh and laid out as a gradient, each annotated with the groups that use it
- **Baked-file preview**: opening a baked colorscheme file renders group and link names in their own highlight, with a swatch after each hex and `p.<var>` reference; `:TweakerToggleSwatches` toggles the swatches
- **Options** (`setup()` / lazy.nvim `opts`): `auto_save` (default `false`), `path` (default `stdpath("data")/tweaker/overrides.json`), `colors` (extra/override palette naming anchors, `{ name = "#hex" }`), `preview` (default `true`), `bake_ignore` (extra Lua patterns of groups to skip when baking)
- **Highlight groups** for the window, all overridable: `TweakerNormal`, `TweakerBorder`, `TweakerConnector`, `TweakerCursor`, `TweakerHeader`, `TweakerSource`, `TweakerPriority`, `TweakerEmpty`
- **Lua API**: `require("tweaker").setup(opts)` and `require("tweaker").edit(names)`
- **`:checkhealth tweaker`**, `:help tweaker`, and an opt-in debug log (`vim.g.tweaker_debug = true`)

### Behavior worth knowing
- Requires **Neovim 0.10+** and `termguicolors` for the hex colors to render
- Commands exist only after `setup()` is called (lazy.nvim does this when `opts` is set). Load it at startup (`lazy = false`) so saved overrides are applied to your colorscheme
- With the default `auto_save = false`, edits are **live but not saved** until `:TweakerSave`
- Overrides set only fg/bg, and overriding a linked group **breaks its link** until the override is cleared
- `:TweakerToggle` and `:TweakerLoad` re-run `:colorscheme` for the active scheme to reset highlights
- `:TweakerBake` writes into your **config directory** (`stdpath("config")/colors/`) and changes the active colorscheme. It never touches your overrides
