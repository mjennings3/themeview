# themeview

Preview a zsh prompt theme without installing it. Point it at a
`.zsh-theme` file and it renders the prompt under several simulated
conditions — git repo or not, exit ok or failed, slow command, over SSH —
so you can see what the theme looks like before editing `~/.zshrc` and
opening a new shell.

## Install

It's a single zsh script. Drop it anywhere on your `$PATH`:

```sh
curl -fsSL https://raw.githubusercontent.com/mjennings3/themeview/main/themeview \
  -o /usr/local/bin/themeview
chmod +x /usr/local/bin/themeview
```

Or clone and symlink:

```sh
git clone https://github.com/mjennings3/themeview ~/.themeview
ln -s ~/.themeview/themeview /usr/local/bin/themeview
```

Requires `zsh` and `git`.

## Use

```sh
themeview path/to/your.zsh-theme
```

Output (colors render in a real terminal):

```
theme: /path/to/meadow.zsh-theme

── local · home · last command ok ──
~
❯

── local · git repo · last command ok ──
~/.themeview-RGeusl on main
❯

── local · git repo · last command failed ──
~/.themeview-RGeusl on main
❯

── local · last command took ~1.2s ──
~/.themeview-RGeusl on main                                          1.2s
❯

── ssh · git repo · last command ok ──
you@host · ~/.themeview-RGeusl on main
❯
```

## What it does

For each scenario, themeview sources the theme into an isolated zsh
context, sets the relevant state (`PWD`, `$?`, `SSH_TTY`, preexec/precmd
hooks), and prints `PROMPT` and `RPROMPT` via `print -P` so all `%F{...}`,
`%(?...)`, command substitution, and so on evaluate the same way they
would in a live shell.

The scenarios:

| # | Scenario                                          | Exercises          |
|---|---------------------------------------------------|--------------------|
| 1 | Local, home directory, last command ok            | plain cwd          |
| 2 | Local, inside a throwaway git repo, ok            | git / branch logic |
| 3 | Local, inside the repo, last command failed       | `%(?..)` branch    |
| 4 | Local, after a ~1.2s command                      | exec-time hooks    |
| 5 | Over SSH (`SSH_TTY` set), inside the git repo, ok | SSH-only segments  |

The throwaway repo is created under `$HOME` (so themes that collapse
`$HOME` to `~` display cleanly) and removed on exit.

## Oh My Zsh themes

If `~/.oh-my-zsh` (or `$ZSH`) is present, themeview sources OMZ's
`lib/git.zsh` so themes that call `git_prompt_info`,
`parse_git_dirty`, or read `$ZSH_THEME_GIT_PROMPT_*` work without
needing the full OMZ runtime. `autoload -U colors && colors` also runs
unconditionally, so `$fg[red]` / `$fg_bold[white]` / `$reset_color` are
populated. Most stock OMZ themes (`fox`, `robbyrussell`, `agnoster`,
etc.) render correctly.

Themes that pull in OMZ plugins beyond `git`, or require the full
framework boot, will source but leave those segments empty.

## Other limitations

- **Right-prompt alignment is approximate.** themeview measures visible
  width by stripping CSI escapes, which handles `%F{...}/%f` and standard
  ANSI but not zero-width grapheme tricks or terminal-specific sequences.
- **`vcs_info`-based themes** rely on `precmd` populating
  `${vcs_info_msg_0_}`. themeview runs all `precmd_functions` before each
  render, so this usually works — but unusual configurations may not.
- **24-bit color (`%F{#RRGGBB}`)** requires a truecolor terminal
  (`$COLORTERM=truecolor` and a modern emulator like Ghostty, iTerm2,
  Alacritty, or Kitty). Terminals stuck at 256-color will downsample or
  drop hex colors entirely.

## License

MIT.
