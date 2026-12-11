# Dotfiles

Personal configuration files for Neovim, Tmux, ZSH, and other CLI utilities.

## Overview

| Component | Description |
| --- | --- |
| [Neovim](#neovim) | Editor configuration and plugins |
| [tmux](#tmux) | Terminal multiplexer configuration and plugins |
| [Zsh](#zsh) | Shell configuration and prompt customization |

> ⚠️ **Warning:** Back up any existing Neovim, tmux, Zsh, or other system configurations before installation to avoid overwriting or losing your current setup.

GNU Stow creates symbolic links to the configuration files in this repository. Keep this repository in place while using the linked files.

## Requirements

### GNU Stow

**Debian / Ubuntu**

```bash
sudo apt install stow -y
```

**Fedora / RHEL**

```bash
sudo dnf install stow -y
```

**Arch / Manjaro**

```bash
sudo pacman -S stow -y
```

## Neovim

### Requirements

- python3-pip
- npm
- make
- gcc

Install the Neovim configuration:

```bash
stow nvim
```

This installs the configuration in `~/.config/nvim`.

For a walkthrough of key bindings and the setup, watch the [Neovim configuration video](https://youtu.be/6pAG3BHurdM).

![Neovim Preview](./src/nvim_preview.png)

## Tmux

### Install TPM

Install the Tmux Plugin Manager (TPM):

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

Install the tmux configuration:

```bash
stow tmux
```

This installs the configuration in `~/.config/tmux` and the user-level `~/.tmux.conf`.

To avoid duplicate tmux configuration files, remove the appropriate file for your distribution:

- Arch-based distributions: `rm ~/.tmux.conf`
- Ubuntu, Fedora, and other distributions: `rm -f ~/.config/tmux`

Start tmux:

```bash
tmux
```

Install themes and plugins by pressing `[CTRL + a] + I`.

For an introduction to tmux key bindings, watch the [tmux configuration video](https://youtu.be/U-omALWIBos).

![Tmux Preview](./src/tmux_preview.png)

## ZSH

### Requirements

- [powerlevel10k](https://github.com/romkatv/powerlevel10k)
- zsh-autosuggestions
- zsh-syntax-highlighting
- fzf
- zoxide
- eza
- bat
- [Meslo Nerd Font](https://www.nerdfonts.com/font-downloads)

On Ubuntu, download the latest releases from the GitHub repositories for these tools.

The Zsh configuration is optimized for Fedora. Aliases may need to be adjusted for other distributions.

Install the Zsh configuration:

```bash
stow zsh
```

![Zsh Preview](./src/zsh_preview.png)
