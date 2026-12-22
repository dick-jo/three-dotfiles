# three-dotfiles

Window management, terminal, and nvim configs for macOS. Works with HHKB, MacBook keyboard, or HHKB connected to MacBook.

## What's Included

| Config | Purpose |
|--------|---------|
| `skhd/` | Hotkey daemon - window management keybindings |
| `yabai/` | Tiling window manager config |
| `karabiner/` | Keyboard remapping (hyper key, caps→cmd, terminal ctrl/cmd swap, tap left/right cmd for English/Japanese input — live experiment since 2026-12-22, see below) |
| `ghostty/` | Terminal emulator config (primary terminal — opacity, blur, font, padding) |
| `alacritty/` | Terminal emulator config (fallback — opacity, font, padding) |
| `nvim/` | Neovim config (nvchad-based, custom plugins, LSPs) |

## Keybinding Reference

Hyper key = `right_command` (right side of spacebar)

| Action | Keys |
|--------|------|
| Focus window | `hyper + h/j/k/l` |
| Focus display | `hyper + [` / `]` |
| Focus space 1–6 | `hyper + 1`…`6` |
| Focus recent space | `hyper + tab` |
| Focus prev/next space | `hyper + ←` / `→` |
| Swap mode | `hyper + s` → then `h/j/k/l` |
| ↳ move window to display | in swap mode: `[` / `]` |
| ↳ move window to space 1–6 | in swap mode: `1`…`6` |
| Warp mode | `hyper + w` → then `h/j/k/l` |
| Exit mode | `escape` |
| Rotate layout | `hyper + r` |
| Toggle float | `hyper + n` |
| Fullscreen | `hyper + m` |
| Rebalance | `hyper + e` |

> Space focus/move bindings require yabai's scripting addition to be loaded.

---

## Claude Code Instructions

### Fresh Install (New Machine)

```
git clone https://github.com/dick-jo/three-dotfiles.git ~/three-dotfiles
cd ~/three-dotfiles && ./install.sh
```

### Pull Latest and Apply

```
cd ~/three-dotfiles && git pull
./install.sh
```

### Push Local Changes

```
cd ~/three-dotfiles && git add -A && git commit -m "Update configs" && git push
```

Note: All configs in ~/.config/* are symlinked to ~/three-dotfiles/*, so edits anywhere automatically edit the repo.

---

## Prerequisites

Install via Homebrew:

```bash
brew install koekeishiya/formulae/yabai
brew install koekeishiya/formulae/skhd
brew install --cask karabiner-elements
brew install --cask alacritty
brew install neovim
brew install ripgrep fd node
```

Start services:

```bash
yabai --start-service
skhd --start-service
```

Note: yabai requires accessibility permissions and may need SIP partially disabled for full functionality. See [yabai wiki](https://github.com/koekeishiya/yabai/wiki).

## Live experiments

### Tap ⌘ to switch input (since 2026-12-22)

Tap left ⌘ (or Caps) = English, tap right ⌘ = Japanese. Holds and chords are unchanged (right ⌘ is still hyper). Tap window is 300ms.

- Rules: the `[EXPERIMENT …]` descriptions in `karabiner/karabiner.json`, plus `to_if_alone` on the terminal cmd/ctrl swap.
- Watching for: kana appearing after an aborted hyper chord or a ⌘-click.
- Fallback if it misfires: hyper + key chords instead of taps.
- Revert: `git revert bb0530b ce52c52` and this commit.
- Karabiner does not always notice edits through the symlink: `touch -h ~/.config/karabiner/karabiner.json`.
