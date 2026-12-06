# Dotfiles

Personal WSL dotfiles managed with GNU Stow. The [main branch](https://github.com/abdn-hyd/dotfiles/tree/main) contains the macOS configuration.

## WSL Configs

- `tmux` — terminal multiplexer configuration
- `lazyvim` — Neovim configuration based on LazyVim

## Usage

From `~/dotfiles` on the `wsl` branch, run

```sh
stow tmux lazyvim
```

To remove a package's symlinks, run

```sh
stow -D <package>
```
