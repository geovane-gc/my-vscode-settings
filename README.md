# my-vscode-settings

My Visual Studio Code user `settings.json`, tuned for TypeScript/JavaScript, Go, Prisma and AWS CloudFormation YAML work.

## About

This repo holds one file: the user settings I sync between machines (VS Code and, judging by some keys, Cursor). It
is a backup and a reference, not an installer. It does not list extensions; the extensions below are the ones the
settings refer to.

## Status

**Functional but incomplete** — the file is valid and was last updated in October 2025, but it is only the settings.

- [x] User `settings.json` (editor, terminal, formatters, icons, Git, spelling)
- [ ] Extension list (no `extensions.json` or export)
- [ ] Keybindings and snippets
- [ ] Install/sync script
- Some keys are machine- or work-specific: a Linux path in `yaml.schemas`, a Jira JQL filter (`atlascode.jira.jqlList`),
  the Fig `FIG_NEW_SESSION` env var and Windows terminal profiles.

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

## Usage

1. In VS Code, open the Command Palette and run **Preferences: Open User Settings (JSON)**.
2. Copy the keys you want from [`settings.json`](settings.json) into it, or replace the file. User settings live in
   `~/Library/Application Support/Code/User/settings.json` (macOS), `~/.config/Code/User/settings.json` (Linux) or
   `%APPDATA%\Code\User\settings.json` (Windows).
3. Drop or adjust the machine-specific keys listed in Status, and install the fonts and extensions above.
