# Elementalist (Godot 4.7 GDScript game in `elementalist/`)

General rules (plan gate, git, vault) are in `~/.claude/CLAUDE.md`. Project rules live in the vault at `Projects/Elementalist/Rules.md`; read it first.

The game is being restarted from zero. Only the ideas about elements carry over (`docs/ELEMENTS.md`). The first version is at commit `56bbecc`.

## Build
- Godot exe `C:\App\Godot_v4.7.2-stable_win64.exe`, command line only. The user's editor stays open and untouched. No godot-ai MCP.
- `.gd` indentation is tabs.
- New `.gd` needs a `.gd.uid`; new `.wav`/`.png` need `.import` (`godot --headless --path elementalist --import`).
- After editing a `\n` inside a GDScript string, grep that no line ends inside an open string.
- Leave `form.html` alone.
