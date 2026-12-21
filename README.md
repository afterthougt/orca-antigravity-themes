# Antigravity Themes for Orca

Unofficial, high-contrast **Antigravity Light** and **Antigravity Dark** themes for [Orca](https://onorca.dev), inspired by Antigravity's default Appearance palette—complete with chat surfaces, sidebar elevation, syntax highlighting, matching terminal palettes, and bundled **Google Sans** & **Google Sans Code** fonts.

> **Disclaimer:** This is an unofficial community theme plugin and is not affiliated with, endorsed by, or sponsored by Google. "Google" and "Antigravity" are trademarks of Google LLC.

## Included Themes

| Theme | Mode | Background | Sidebar | Foreground | Accent |
| --- | --- | --- | --- | --- | --- |
| **Antigravity Dark** | Dark | `#070708` | `#15141A` | `#FFFFFF` | `#2F71E3` |
| **Antigravity Light** | Light | `#FFFFFF` | `#F5F5F7` | `#0A0A0C` | `#2F75C3` |

## Included Fonts

| Font Family | Role | Weights | Styles |
| --- | --- | --- | --- |
| **Google Sans** | Interface & Chat UI | `400–700` (Variable) | Normal, Italic |
| **Google Sans Code** | Code Editor & Terminal | `400–700` (Variable) | Normal, Italic |

Each theme ships with:
- Full Orca UI & chat surface tokens (`--background`, `--sidebar`, `--worktree-sidebar`, `--chat-user-message`, `--chat-code-block`, `--tab-bar`, diff & Git decorations)
- Matching code editor syntax colors (`tokenColors`)
- Matching ANSI terminal palette (`terminalThemes`)
- Bundled WOFF2 variable fonts (`Google Sans` and `Google Sans Code`) ready to pick in Orca Settings without separate system font installation

## Recommended Orca Appearance Setup

1. Open **Orca → Settings → Appearance**.
2. **Light Theme**: `Antigravity Light` / **Dark Theme**: `Antigravity Dark`
3. **Interface Font**: `Google Sans` (`14px`)
4. **Editor Font** & **Terminal Font**: `Google Sans Code`
5. **Terminal Theme**: `Antigravity Light` / `Antigravity Dark`

## Installation

### Via Orca CLI

```bash
orca plugin install afterthougt/orca-antigravity-themes
```

### Via Orca Community Marketplace

1. Open **Orca → Settings → Plugins**.
2. Search for **Antigravity Themes** (or add the community marketplace `https://github.com/stablyai/orca-community-plugins.git` if not already enabled).
3. Click **Install**, then pick the themes and fonts in **Settings → Appearance**.

## Accessibility & Contrast

Every UI surface/text pair meets WCAG AA (4.5:1+), and all Git decoration and syntax tokens meet Orca's contrast requirements so no tokens are silently dropped.

## Licenses

- Plugin code, theme tokens, and artwork: **MIT** ([LICENSE](LICENSE))
- Bundled `Google Sans` and `Google Sans Code` fonts: **SIL Open Font License 1.1** ([fonts/OFL.txt](fonts/OFL.txt))
