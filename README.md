# cc-themes

Custom [Claude Code](https://claude.ai/code) themes.

## Usage

Clone into your CC themes directory:

```bash
git clone git@github.com:arch-err/cc-themes.git ~/.claude/themes
```

Then select a theme inside Claude Code:

```
/theme
```

## Themes

### arch-err

Dark ANSI-based theme. Uses your terminal's color palette for inline code and markdown rendering, with targeted RGB overrides for borders, diffs, and accents.

- **Base:** `dark-ansi` — colors follow your terminal theme
- **Accent:** teal (`#2dd4bf`)
- **Borders:** dark gray prompt, red bash
- **Diffs:** near-black backgrounds, green/red word highlights
- **Inline code:** inherits terminal ANSI blue (not hardcoded RGB)

Built for dark terminals with a muted palette.

## Adding a theme

Drop a `<name>.json` file in this directory:

```json
{
  "name": "your-theme",
  "base": "dark-ansi",
  "overrides": {
    "claude": "#2dd4bf"
  }
}
```

Base options: `dark`, `light`, `dark-ansi`, `light-ansi`, `dark-daltonized`, `light-daltonized`.

## Syncing

This repo is designed to be cloned directly into `~/.claude/themes/` and kept in sync via [autogitter](https://github.com/arch-err/autogitter) or a simple `git pull`.
