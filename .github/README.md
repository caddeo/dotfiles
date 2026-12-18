# My dotfiles

My collection of dotfiles i use both at work and at home.

The dotfiles are managed using `yadm`

## Setup

Home setup is a CachycOS desktop, its used mainly for gaming, but programming at
times
The home setup includes a small media laptop running on CachycOS

Work setup is a Mac laptop

### Programs

Terminal: Ghostty
Shell: fish
Editor: Neovim
Multiplexer: tmux

Dotfiles are optimized for my work environment

### Tools

> long list of tools i use across cachy and mac here...

## Keyboard layout

I got two split keyboard i use. I got a ZSA Moonlander and a ZSA Voyager Wireless
They both use a Miryoku layout but adapted to qwerty (considering learning
Colemak or Miryoku in the future... Maybe)

[Miryoku qwerty Oryx (Moonlander)](https://configure.zsa.io/moonlander/layouts/pxG4R/latest/0)

[Miryoku QWERTY (shifted up) - Voyager Wireless](https://configure.zsa.io/wireless-voyager/layouts/a0NyD/latest/0)

## Installation

Dotfiles has only been tested on CachyOS hyprland and Mac
This also installs [yadm](https://yadm.io/)

> Back up any existing Neovim config first:
>
> ```sh
> mv ~/.config/nvim{,.bak} && mv ~/.local/share/nvim{,.bak}
> ```

### Mac

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install yadm
yadm clone git@github.com:caddeo/dotfiles.git
yadm bootstrap
```

### CachyOS

```sh
sudo pacman -S yadm
yadm clone git@github.com:caddeo/dotfiles.git
yadm bootstrap
```

## `yadm` commands

`yadm` uses symlink for profiles. They're applied by suffixing conditions at
the end of files

I use the following `##condition`

| Suffix | Applies on |
| --- | --- |
| `##os.Darwin` | macOS |
| `##os.Linux` | Linux |
| `##distro.Arch` | Arch Linux |

### Adding files

```sh
# All machines
yadm add ~/.config/somefile

# Arch-only
mv ~/.config/somefile "~/.config/somefile##distro.Arch"
yadm add "~/.config/somefile##distro.Arch"
```

Run `yadm alt` after pulling to regenerate symlinks.

## Usage

Some helpful tips for using the dotfiles

Fuzzy finding in the terminal via `tv` (television):

| Shortcut | Action |
| --- | --- |
| `ctrl+T` | smart autocomplete |
| `ctrl+R` | search history |
| `tv git-log` | search git log |

## Improvements

List of improvements.. a lot to come
