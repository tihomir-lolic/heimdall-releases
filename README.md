# Heimdall

**The session manager for coding agents, on Mac and Linux.** Heimdall shows every agent session
running on your computer, grouped by project, and what each one is doing. When one needs you, a small
capsule says so over whatever you are working in, and one click takes you to it.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://heimdallagents.com/screens/deck-light.png">
  <img src="https://heimdallagents.com/screens/deck-dark.png" alt="Heimdall's deck: two projects side by side, and a session marked Needs you">
</picture>

## Download

**[heimdallagents.com/download](https://heimdallagents.com/download)**, or straight from here:

| Computer | File |
|---|---|
| Mac, Apple silicon | [Heimdall-Apple-Silicon.dmg](https://github.com/tihomir-lolic/heimdall-releases/releases/latest/download/Heimdall-Apple-Silicon.dmg) |
| Mac, Intel | [Heimdall-Intel.dmg](https://github.com/tihomir-lolic/heimdall-releases/releases/latest/download/Heimdall-Intel.dmg) |
| Linux, x64 | [.deb](https://github.com/tihomir-lolic/heimdall-releases/releases/latest/download/Heimdall-Linux-x64.deb) or [AppImage](https://github.com/tihomir-lolic/heimdall-releases/releases/latest/download/Heimdall-Linux-x64.AppImage) |
| Linux, arm64 | [.deb](https://github.com/tihomir-lolic/heimdall-releases/releases/latest/download/Heimdall-Linux-arm64.deb) or [AppImage](https://github.com/tihomir-lolic/heimdall-releases/releases/latest/download/Heimdall-Linux-arm64.AppImage) |

Heimdall is a beta, and new on Linux. You sign in with Google or Apple when it first opens.

**Price:** plans have not begun yet. Until they do, Heimdall is free in full. After that it is 7 days
free, then $12 a month or $96 a year, and one project on each computer stays free.
[Pricing](https://heimdallagents.com/pricing)

## What it works with

- **Agents:** Claude Code, Codex, OpenCode, Grok Build (formerly Cursor), the Code tab of the Claude
  desktop app, and T3 Code's Claude threads.
- **Jump on a Mac:** iTerm2, Terminal, Ghostty, cmux, WezTerm, Warp, kitty, tmux, Cursor and VS Code.
- **Jump on Linux:** tmux, Cursor and VS Code.

What each one can and cannot do: [Integrations](https://heimdallagents.com/integrations)

## What leaves your computer

Heimdall runs on your computer, and we never receive your sessions. Five things do go out:

1. **Your sign-in:** your name and email address, to our sign-in service.
2. **Your plan:** our site is asked which plan you have, and told your computer's model and a random id.
3. **A session's short description:** parts of the session go to a small Claude or OpenAI model, through
   your own Claude Code or Codex. You can switch it off.
4. **GitHub:** pull requests and CI runs are read through your own GitHub CLI, and what you post or
   push from Heimdall goes there. A review you ask for sends the changes to Claude or OpenAI, through
   your own Claude Code or Codex.
5. **The check for a new version.** You can switch it off.

The full answer, with the preview, SSH hosts and Codex:
[What leaves my computer?](https://heimdallagents.com/questions#what-leaves-my-computer)

## Found a bug, or missing something?

- **[Open an issue](https://github.com/tihomir-lolic/heimdall-releases/issues/new/choose).** Issues are
  public, so please leave out prompts, code, tokens and company names.
- **Anything private or about your account:** support@heimdallagents.com

This repository holds the installers and the issues. Heimdall's code is not public.

Heimdall is made by LeetSpot d.o.o., Zagreb. [Privacy](https://heimdallagents.com/privacy) ·
[Terms](https://heimdallagents.com/terms)
