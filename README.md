# nvimhehehehehe

An earlier personal **Neovim** configuration based on **lazy.nvim** (see `lazy-lock.json`), with LSP servers configured natively and filetype specific settings for web and PHP development.

## Highlights

- lazy.nvim plugin management with a pinned lockfile
- Native LSP configs in `lsp/`: gopls, html, emmet, docker compose, and more
- `after/ftplugin/` overrides for blade, dart, http, javascript, php, typescript
- Custom diagnostics setup in `after/plugin/diagnostic.lua`
- StyLua + `.luarc.json` for Lua development

## Installation

```bash
git clone https://github.com/maybeenang/nvimhehehehehe.git ~/.config/nvim
```

Open Neovim and let lazy.nvim install the plugins on first run.

## Structure

```
├── init.lua                  # requires config
├── lazy-lock.json            # Pinned plugin versions
├── lsp/                      # LSP server configurations
├── after/ftplugin/           # Filetype specific settings
├── after/plugin/             # Diagnostic config
└── (lua/ modules)
```

## Notes

This config has been superseded by the `nvim` repository (migrated to native `vim.pack`), but is kept for reference.

## License

No license declared.
