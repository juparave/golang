---
title: "Neovim LSP"
parent: "Editor & Tooling"
nav_order: 2
redirect_from:
  - /lsp.html
---

# Neovim LSP

Enable the Language Server Protocol for Go with
[`gopls`](https://pkg.go.dev/golang.org/x/tools/gopls).

## Install gopls

    $ go install golang.org/x/tools/gopls@latest

Or install servers from inside Neovim with
[mason.nvim](https://github.com/mason-org/mason.nvim) (the successor of the
archived `nvim-lsp-installer`).

## Configure (Neovim 0.11+)

```lua
vim.lsp.config("gopls", {
  settings = {
    gopls = {
      gofumpt = true,
      staticcheck = true,
      analyses = { unusedparams = true },
    },
  },
})
vim.lsp.enable("gopls")
```

On older Neovim versions use
[nvim-lspconfig](https://github.com/neovim/nvim-lspconfig):
`require("lspconfig").gopls.setup({})`.

## Format on save

`vim.lsp.buf.formatting_sync()` was removed; use `vim.lsp.buf.format()`:

```lua
vim.api.nvim_create_autocmd("BufWritePre", {
  pattern = "*.go",
  callback = function()
    vim.lsp.buf.format({ async = false })
  end,
})
```

To also organize imports, run the `source.organizeImports` code action first:

```lua
vim.lsp.buf.code_action({
  context = { only = { "source.organizeImports" } },
  apply = true,
})
```
