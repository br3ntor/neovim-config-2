# Neovim Configuration

A modern Neovim setup with automated plugin management, LSP, formatting, and linting.

## System Dependencies

These must be installed before first use:

> **Requires Neovim ≥ 0.12** (uses `vim.lsp.config`/`vim.lsp.enable`, and nvim-treesitter `main` branch).

| Dependency | Purpose |
|------------|---------|
| `gcc` | Compiler for Treesitter C parsers |
| `tree-sitter` CLI (≥0.26) | Parser builds for nvim-treesitter `main` branch (Neovim 0.12+) |
| `curl` | Used by `setup.sh` to install the tree-sitter CLI |
| `ripgrep` | Telescope live_grep backend |
| `fd` | Telescope find_files backend |
| `node` + `npm` | LSP servers (ts_ls, etc.) |
| `python3` + `venv` | pyright, ruff, etc. |
| `make` | telescope-fzf-native build |
| `go` (≥1.22) | Required for `gopls` LSP (Mason uses `go install` to set up `gopls`) |

> **Note:** Go 1.22+ is required. Older distribution packages (e.g., Ubuntu 22.04, Debian 12) may not meet this requirement. Install via your preferred method:
> - [Official binary](https://go.dev/doc/install) (recommended for latest version)
> - Distribution package manager (if version ≥1.22)
> - Version manager (e.g., `mise`)

## Quick Setup

Run the setup script to install all system dependencies:

```bash
bash setup.sh
```

### Manual Installation

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install -y gcc curl ripgrep fd-find nodejs npm python3 python3-venv make
# Ubuntu installs fd as fdfind, add symlink if needed:
sudo ln -sf $(which fdfind) /usr/local/bin/fd 2>/dev/null || true
# Install tree-sitter CLI (parser builds for nvim-treesitter main branch):
# See https://github.com/tree-sitter/tree-sitter/releases (or run setup.sh)
```

**Arch Linux:**
```bash
sudo pacman -Syu gcc curl ripgrep fd nodejs npm python python-virtualenv make tree-sitter
```

> The **tree-sitter** CLI is best installed via `setup.sh` (handles the official binary for you).

## Automated Features

Everything below is **automatically installed/managed** on first run:

### Plugin Manager (lazy.nvim)
- Auto-bootstraps on first Neovim start
- Plugins defined in `lua/br3ntor/plugins/`
- Run `:Lazy update` to update plugins

### LSP Servers (via Mason)
Auto-installed: ts_ls, lua_ls, html, cssls, tailwindcss, svelte, graphql, emmet_ls, prismals, pyright, jsonls, clangd, bashls, eslint, gopls, sqls, yamlls
- All are installed via Mason; you enable the ones you need (see `lua/br3ntor/plugins/lsp/lspconfig.lua`)

### Formatters (via Mason + conform.nvim)
Auto-installed: prettier, stylua, black, isort, ruff, shellcheck, sql-formatter, clang-format, yamllint
- `conform.nvim` handles prettier/stylua/black+isort/sql-formatter/clang-format (format-on-save with `lsp_fallback = true`)
- `nvim-lint` handles ruff (Python), shellcheck (Bash), and yamllint (YAML)

### Treesitter Parsers
Auto-installed: c, json, javascript, typescript, tsx, yaml, html, css, prisma, markdown, markdown_inline, svelte, graphql, bash, lua, vim, vimdoc, dockerfile, query, python, go
- Parsers are installed on load via an explicit list in `treesitter.lua` (no `auto_install`)

## First Run

1. Start Neovim: `nvim`
2. lazy.nvim will auto-bootstrap
3. All plugins will be cloned and installed
4. Mason will install LSP servers, formatters, and linters
5. Treesitter parsers install on first use

## Key Conventions

- Leader key: `<Space>`
- TS/JS files: 2-space indent
- Other files: 4-space indent
- File explorer: nvim-tree (`<leader>e`)
- netrw disabled

## Structure

- `init.lua` — entrypoint
- `lua/br3ntor/core/` — keymaps and options
- `lua/br3ntor/lazy.lua` — plugin manager bootstrap
- `lua/br3ntor/plugins/` — one file per plugin
- `lua/br3ntor/plugins/lsp/` — LSP configuration
