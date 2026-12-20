---
name: ghostty-project-logos
description: Set up project logos in Ghostty for Claude Code sessions, so each project opens in its own window with its logo in the background. Use when the user wants to tell Claude Code sessions or terminals apart, give a project window a logo, or install the ccs launcher.
---

# Ghostty project logos

Each Claude Code session opens in its own Ghostty window, with the project's logo dimmed in the bottom right corner. The project name is the folder name, so `~/projects/omen` uses the logo `omen.png`. Without a logo, the launcher makes a wordmark from the folder name.

The launcher is `scripts/ccs` in this skill's folder.

## Install

1. Check the requirements and report what is missing, with the install command for the user's system:
   - `ghostty +version`: needs 1.2 or newer (background images). Linux and macOS.
   - `magick -version`: ImageMagick 7.
   - `claude --version`.
2. Copy `scripts/ccs` to `~/.local/bin/ccs` and make it executable. If a different `ccs` already exists there, ask before overwriting it. Check that `~/.local/bin` is on the `PATH`; if not, tell the user which line to add to their shell profile.
3. Test without opening a window: `ccs --dry-run <a project folder>`.

## Set a logo

- The user has an image (png, jpg or svg): `ccs --logo <project-name> <image>`. The name must match the project folder name exactly.
- The user has no image: offer the automatic wordmark, or ask for a file. Only download a logo when the user names the source, and mention that brand logos are trademarks of their owners.
- Logos are stored in `~/.local/share/claude-logos/`. A changed logo is picked up the next time a window opens.

## Use

- `ccs <folder>` opens a new Ghostty window with Claude Code in that folder. Arguments after `--` go to `claude`, for example `ccs ~/projects/omen -- --model sonnet`.
- The background belongs to the window, so a running window keeps its logo. Start a new window per project.
- If the logo is too strong or sits behind the input box: set `CCS_DIM` (0-1, default 0.22) or `CCS_BOTTOM` (pixels, default 190) in the shell profile, then remove the old files in `~/.cache/claude-logos/` once.

## Rules

- Do not change the user's Ghostty config; the launcher only passes options to the new window.
- Do not run `ccs` without `--dry-run` unless the user asks to open a window.
