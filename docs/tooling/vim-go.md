---
title: "Vim for Go"
parent: "Editor & Tooling"
nav_order: 1
redirect_from:
  - /vimgo.html
---

# Vim for Go

## Installing on macOS

The preferred way to install is with `brew`:

    $ brew install vim

Plugin: [fatih/vim-go](https://github.com/fatih/vim-go)

After installing run `:GoInstallBinaries`

Or use [vim-bootstrap](https://vim-bootstrap.com/) to generate a starting `.vimrc`.

{: .tip }
On Neovim, see [Neovim LSP](neovim-lsp.md) for a native `gopls` setup instead of Coc.

## Coc for Go

Add Coc plugin

```
" Use release branch (recommend)
Plug 'neoclide/coc.nvim', {'branch': 'release'}
```

Install extensions
```
:CocInstall coc-json coc-tsserver coc-go coc-python
```

See [coc-go](https://github.com/josa42/coc-go).

## entr: run commands on file change

A utility for running arbitrary commands when files change. Uses kqueue(2) or inotify(7) to avoid polling. entr was written to make rapid feedback and automated testing natural and completely ordinary.

ref: [https://github.com/eradman/entr](https://github.com/eradman/entr)

Command to work with go:

    $ <<< 'dumbooctopus.go' entr -cc go run main.go dumbooctopus.go

* `dumbooctopus.go`: is the file being watched for changes
* `entr`: the command
* `-cc`: to clear the screen
* `go run main.go dumbooctopus.go`: the program to run when the file changes


## More tips

* [For go dev](https://dev.to/jogendra/using-vim-for-go-development-5hc6)
* [Vim cheatsheet](https://vim.rtorr.com/)

## iTerm

[iTerm shortcuts cheatsheet](https://gist.github.com/nobitagit/729fc16b8c16edb9a2fe390d6f312c66)
