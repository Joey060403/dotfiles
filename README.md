# dotfiles

Personal Vim and terminal development environment configuration.

## Contents

- [`.vimrc`](.vimrc) — Self-contained Vim configuration (adapted from `amix/vimrc`), requiring no external plugin manager.

## Highlights

- **Leader key**: `,`
- **Fast save**: `<leader>w` (`:w!`)
- **Sudo save**: `:W` (write read-only files via `sudo tee`)
- **Interface**: `wildmenu`, cursor scroll offset (`so=7`), ruler, and clean statusline
- **File handling**: Auto-reload external file changes (`autoread`) and smart `wildignore` for build artifacts

## Installation

Clone the repository and symlink `.vimrc` to your home directory:

```bash
git clone https://github.com/Joey060403/dotfiles.git ~/dotfiles
ln -sf ~/dotfiles/.vimrc ~/.vimrc
```
