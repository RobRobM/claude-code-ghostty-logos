# Claude Code project logos for Ghostty

I run a lot of Claude Code sessions at once, and they all looked the same. Now each one opens in its own [Ghostty](https://ghostty.org) window with the project's logo dimmed in the corner, so I see which project I'm in at a glance.

![Four Claude Code sessions, each with its own project logo](screenshots/four-sessions.png)

## Install as a Claude Code plugin

```
/plugin marketplace add RobRobM/claude-code-ghostty-logos
/plugin install ghostty-project-logos@ghostty-project-logos
```

Then ask Claude: *"Set up Ghostty project logos for me."* The skill checks the requirements, installs the `ccs` launcher and helps you add logos.

## Or use the script directly

Requirements: Ghostty 1.2 or newer, ImageMagick 7 and Claude Code, on Linux or macOS.

```bash
curl -fsSLo ~/.local/bin/ccs https://raw.githubusercontent.com/RobRobM/claude-code-ghostty-logos/main/plugins/ghostty-project-logos/skills/ghostty-project-logos/scripts/ccs
chmod +x ~/.local/bin/ccs

ccs --logo omen ~/Pictures/omen.svg   # optional: give a project a logo
ccs ~/projects/omen                   # open Claude Code with that logo
```

## How it works

- The folder name is the project name: `~/projects/omen` becomes `omen`.
- `ccs` looks for `~/.local/share/claude-logos/omen.png`. Without one, it makes a wordmark from the folder name.
- ImageMagick dims the logo to 22% and adds empty space below it, so it sits above Claude's input box.
- Ghostty opens in that folder with the logo as background image, and Claude Code gets the folder name as its session name.

Settings: `CCS_DIM` (logo visibility 0-1, default 0.22) and `CCS_BOTTOM` (empty pixels below the logo, default 190).

The logo belongs to the window, so start a new window for each project. The screenshots are real sessions with demo prompts; the brand logos in them belong to their owners.

## License

MIT
