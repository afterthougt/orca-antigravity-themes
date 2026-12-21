# Antigravity Themes for Orca

Clean, high-contrast **Antigravity Light** and **Antigravity Dark** themes for [Orca](https://onorca.dev), faithfully adapted from Antigravity's default Appearance palette—complete with chat surfaces, sidebar elevation, syntax highlighting, and matching terminal palettes.

## Included Themes

| Theme | Mode | Background | Sidebar | Foreground | Accent |
| --- | --- | --- | --- | --- | --- |
| **Antigravity Dark** | Dark | `#070708` | `#15141A` | `#FFFFFF` | `#2F71E3` |
| **Antigravity Light** | Light | `#FFFFFF` | `#F5F5F7` | `#0A0A0C` | `#2F75C3` |

Each theme ships with:
- Full Orca UI & chat surface tokens (`--background`, `--sidebar`, `--worktree-sidebar`, `--chat-user-message`, `--chat-code-block`, `--tab-bar`, diff & Git decorations)
- Matching code editor syntax colors (`tokenColors`)
- Matching ANSI terminal palette (`terminalThemes`)

## Installation

### Via Orca CLI

```bash
orca plugin install afterthougt/orca-antigravity-themes
```

### Via Orca Community Marketplace

1. Open **Orca → Settings → Plugins**.
2. Search for **Antigravity Themes** (or add the community marketplace `https://github.com/stablyai/orca-community-plugins.git` if not already enabled).
3. Click **Install**, then choose **Antigravity Light** and **Antigravity Dark** in **Settings → Appearance** (and optionally in **Terminal Theme**).

## Accessibility & Contrast

Every UI surface/text pair meets WCAG AA (4.5:1+), and all Git decoration and syntax tokens meet Orca's contrast requirements so no tokens are silently dropped.

## License

MIT
