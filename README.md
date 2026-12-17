# Vibe Buddy setup

Vibe Buddy is a small desk robot that shows your Claude Code usage limits and
changes its face when Claude is working, needs you, or is done. This page sets
up the companion app it needs on your computer. It takes about two minutes and
happens once.

## You need

- **Claude Code** on this computer, signed in with your own Claude Pro or Max
  account. The robot shows *your* usage. Any of these counts: the `claude`
  command in a terminal, the VS Code or JetBrains extension, or the Code tab of
  the Claude desktop app.
- The robot plugged in with a USB-C **data** cable. Many cables only charge: if
  the robot never stops showing the setup screen, try another cable.

## Install

**Mac:** open the Terminal app (press Cmd+Space, type Terminal, press Enter),
paste this line and press Enter:

```sh
curl -fsSL https://github.com/Abdul-Rehman-dev80/vibe-buddy-setup/releases/latest/download/install.sh | sh
```

When macOS asks whether `security` may use the **"Claude Code-credentials"**
Keychain item, click **Always Allow**. That's how the robot reads your usage
limits.

**Windows:** open PowerShell (Start menu, type PowerShell, press Enter), paste
this line and press Enter:

```powershell
irm https://github.com/Abdul-Rehman-dev80/vibe-buddy-setup/releases/latest/download/install.ps1 | iex
```

**Linux:** the same line as the Mac, in a terminal.

At the end you'll see a checklist where every line should start with `ok`, and
the robot switches from the setup screen to its face. You're done: the
companion starts by itself at every login and finds the robot whenever it's
plugged in.

Rather not paste a command? Download `vibe-buddy-X.Y.Z.zip` from the
[latest release](https://github.com/Abdul-Rehman-dev80/vibe-buddy-setup/releases/latest),
unzip it and double-click `install.command` (Mac) or `install.cmd` (Windows).
If macOS says it can't be opened, type `sh ` (with a space) in Terminal, drag
`install.command` into the window and press Enter.

## What the faces mean

| Face | Means |
| --- | --- |
| QR code and "set me up!" | No companion is talking to it: install it (above), or the cable only charges |
| Blinking eyes | Nothing running |
| Eyes moving side to side, dots | Claude is working |
| Big eyes, "!" and a project name | Claude needs you: approve something or pick an option |
| Happy ^ ^ eyes | Claude finished |
| X eyes | You hit a usage limit |
| zZ | The computer stopped talking to it (asleep, or the companion stopped) |

The two bars are your 5-hour and 7-day limits, with the time until they reset.
Only Claude Code sessions on this computer show up, not ones in the cloud.

## If something's wrong

Run `~/.local/bin/vibe-buddy doctor` in Terminal (Mac and Linux) or
`& "$env:USERPROFILE\.local\bin\vibe-buddy.exe" doctor` in PowerShell
(Windows). It says what isn't working and how to fix it.

## Privacy

Only percentages, reset times, a task count, the face and the waiting
project's folder name go to the robot. Your prompts, code and Claude login never
leave your computer, except that the login is sent to Anthropic
(api.anthropic.com) to read your usage, the same way Claude Code's `/usage`
does. Nothing is sent anywhere else.

## Remove it

```sh
~/.local/bin/vibe-buddy uninstall --purge
~/.local/bin/uv tool uninstall vibe-buddy
```

On Windows, in PowerShell:

```powershell
& "$env:USERPROFILE\.local\bin\vibe-buddy.exe" uninstall --purge
& "$env:USERPROFILE\.local\bin\uv.exe" tool uninstall vibe-buddy
```

This removes the Claude Code hooks, the login item, the companion's settings
and the companion itself.
