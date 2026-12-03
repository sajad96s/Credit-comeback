# Credit Comeback: design guidelines

From the current `index.html`. Keep this look unless the owner asks for changes.

## Branding

- Name: **Credit Comeback**. Logo and icons are embedded data URIs (`LOGO`, apple-touch-icon, favicon).
- Calm, trustworthy, green-accented look. Light by default with an automatic dark mode.

## Colours (`:root`, with a `prefers-color-scheme: dark` override)

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#f5f7f6` | `#0b1220` | page |
| `--card` | `#ffffff` | `#131c2e` | cards |
| `--ink` / `--soft` | `#0f172a` / `#64748b` | `#eef2f7` / `#94a3b8` | text / secondary |
| `--line` | `#e6ebe8` | `#22304a` | borders |
| `--g` / `--g2` / `--g-soft` | `#16a34a` / `#15803d` / `#e8f7ee` | `#22c55e` / `#16a34a` / `#10301f` | primary green |
| `--warn` / `--amber` / `--bad` / `--info` | `#c2410c` / `#b45309` / `#dc2626` / `#2563eb` | lighter equivalents | statuses |
| `--shadow` | soft two-layer shadow | none | cards |

## Type

System stack: `-apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", Roboto, sans-serif`, 16px, line-height 1.45.

## Layout and components

- Single column, bottom tab bar (Home, Report, Letters, Cards, Learn) with line icons.
- Cards, list rows (`.li`, tappable `.tap`), pills, progress bars with tone classes, alerts (`.alert`), small buttons (`.btn-sm`), empty states, a disclaimer line (`.disclaimer`).
- Letters have a print layout (`printCover` option).

## Copy

Plain, encouraging, second person, short sentences; explains why each letter is used; always includes the "isn't legal advice" disclaimer on letter screens.
