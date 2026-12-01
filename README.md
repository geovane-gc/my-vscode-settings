# my-vscode-settings

My Visual Studio Code user settings, keybindings and extension list, tuned for TypeScript/JavaScript, Go, Prisma and AWS CloudFormation YAML work.

## About

This repo holds the user settings I sync between machines (VS Code and, judging by some keys, Cursor), my
keybindings and the list of installed extensions. It is a backup and a reference, not an installer.

## Status

**Current** — snapshot of 2026-12-01, taken before formatting the machine.

- [x] User `settings.json` (editor, terminal, formatters, icons, Git, spelling, Claude Code, Kotlin)
- [x] Extension list (`extensions.txt`, from `code --list-extensions`)
- [x] Keybindings (`keybindings.json`); there are no user snippets
- [ ] Install/sync script (the [`dotfiles`](https://github.com/geovane-gc/dotfiles) `Brewfile` installs the extensions)
- Some keys are machine-specific: the Fig `FIG_NEW_SESSION` env var and Windows terminal profiles.

## What's inside

`settings.json` sets:

- **Editor:** JetBrains Mono 14px, line height 1.8, rulers at 80 and 120, tab size 4, smooth scrolling and caret,
  bracket pair guides, minimap on, format on save with Prettier as the default formatter and ESLint fix-all on save.
- **Terminal:** FiraCode Nerd Font 14px, `zsh` as the Linux default, Git Bash as the Windows default.
- **Languages:** Prettier for JS/TS/JSX/TSX/CSS, Prisma, Go (`golang.go`), Red Hat YAML for Docker Compose and GitHub
  Actions, CloudFormation custom tags (`!Ref`, `!Sub`, `!GetAtt`, ...) for the YAML extension, file associations for
  `.env.*`, `.prettierrc`, `.stylelintrc`, `.sequelizerc`.
- **Workbench:** Material Icon Theme with the `nest` icon pack and many folder icon associations (clean
  architecture/DDD folder names), compact folders off, wrapped tabs, custom title bar.
- **Git/GitLens:** autofetch, smart commit, no sync confirmation, GitLens code lens off.
- **Spelling:** Code Spell Checker in `en,pt,pt-BR` with a custom word list.
- **AI:** GitHub Copilot on except for plain text, Markdown and commit messages.

Extensions it expects: Prettier (`esbenp.prettier-vscode`), ESLint, Material Icon Theme, GitLens, Code Spell
Checker, Prisma, Go, YAML (`redhat.vscode-yaml`), GitHub Copilot, Live Share, AWS Toolkit, Atlassian (`atlascode`),
Prettier ESLint (`rvest.vs-code-prettier-eslint`).

`keybindings.json` binds `Shift+Cmd+[` to a new integrated terminal.

## Usage

1. In VS Code, open the Command Palette and run **Preferences: Open User Settings (JSON)**.
2. Copy the keys you want from [`settings.json`](settings.json) into it, or replace the file. User settings live in
   `~/Library/Application Support/Code/User/settings.json` (macOS), `~/.config/Code/User/settings.json` (Linux) or
   `%APPDATA%\Code\User\settings.json` (Windows).
3. Copy [`keybindings.json`](keybindings.json) to the same folder.
4. Install the extensions: `xargs -L1 code --install-extension < extensions.txt`.
5. Drop or adjust the machine-specific keys listed in Status, and install the fonts above.
