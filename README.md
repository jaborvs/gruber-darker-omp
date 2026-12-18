# Gruber Darker for omp

A [Gruber Darker](https://github.com/blazkowolf/gruber-darker.nvim) theme for [omp](https://github.com/can1357/oh-my-pi), the terminal coding agent. It uses the same palette as the Neovim colorscheme.

- Background `#181818`, with `#282828` behind your messages and `#453d41` on the selected row.
- Yellow accent (`#ffdd33`) for links, headings and the active border.
- A 16-colour `terminal.ansi` palette, so coloured Markdown uses Gruber hues.
- Nerd Font symbols in the status line. You need a [Nerd Font](https://www.nerdfonts.com/) in your terminal.

## Install

```sh
mkdir -p ~/.omp/agent/themes
curl -fsSL https://raw.githubusercontent.com/jaborvs/gruber-darker-omp/main/gruber-darker.json \
  -o ~/.omp/agent/themes/gruber-darker.json
```

Then select it as the theme for dark terminals:

```sh
omp config set theme.dark gruber-darker
```

omp reloads custom themes when the file changes.

## Related

- [gruber-darker-foot](https://github.com/jaborvs/gruber-darker-foot): the same palette for the foot terminal. With it, the terminal background matches the omp theme.
- [gruber-minimal-obsidian](https://github.com/jaborvs/gruber-minimal-obsidian): a minimal Obsidian theme on the same palette.
- [gruber-darker-sway](https://github.com/jaborvs/gruber-darker-sway): the same palette for sway window borders and the swaybar.
- [gruber-darker-waybar](https://github.com/jaborvs/gruber-darker-waybar): the same palette for Waybar.
- [gruber-darker-mako](https://github.com/jaborvs/gruber-darker-mako): the same palette for mako notifications.
- [gruber-darker-rofi](https://github.com/jaborvs/gruber-darker-rofi): the same palette for the rofi launcher.
- [gruber-darker-swaylock](https://github.com/jaborvs/gruber-darker-swaylock): the same palette for the swaylock-effects lock screen.
- [gruber-darker-minimal](https://github.com/jaborvs/gruber-darker-minimal): the same palette for the minimal zsh prompt.

## Credits

The palette comes from [blazkowolf/gruber-darker.nvim](https://github.com/blazkowolf/gruber-darker.nvim), based on the Emacs theme by Jason Blevins and its update by rexim. MIT licence.
