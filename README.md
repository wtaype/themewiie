# 🌊 ThemeWii

> **Ultra-lightweight Ocean Dark themes for VS Code & Antigravity.**  
> Pure JSON — zero RAM overhead, zero background processes.

[![Version](https://img.shields.io/visual-studio-marketplace/v/wtaype.themewii?style=flat-square&color=5FB3B3)](https://marketplace.visualstudio.com/items?itemName=wtaype.themewii)
[![Downloads](https://img.shields.io/visual-studio-marketplace/d/wtaype.themewii?style=flat-square&color=99C794)](https://marketplace.visualstudio.com/items?itemName=wtaype.themewii)
[![Rating](https://img.shields.io/visual-studio-marketplace/r/wtaype.themewii?style=flat-square&color=FAC863)](https://marketplace.visualstudio.com/items?itemName=wtaype.themewii)

---

## 🎨 Themes Included

### 🌑 DarkWii
Deep navy blue. Maximum contrast. For those who want the darkest possible workspace while keeping colors vibrant and readable.

- Background: `#0D1117` — deep space navy
- Accent: teal `#5FB3B3` — crisp and calm

### 🌊 OceanWii
Classic Oceanic Next inspired. The exact vibe you see in CodePen's editor. Rich blue-teal backgrounds with a full vibrant color palette.

- Background: `#1B2B34` — ocean depth
- Accent: teal `#5FB3B3` — ocean breeze

---

## 🎯 Color Palette

Both themes share the same **syntax token colors** — only the UI backgrounds differ.

| Token | Color | Hex |
|---|---|---|
| 🔴 Tags / Selectors / @rules | Red-pink | `#EC5F67` |
| 🟠 Numbers / Attributes / Params | Orange | `#F99157` |
| 🟡 Classes / Types / CSS Values | Gold | `#FAC863` |
| 🟢 Strings / Markdown code | Green | `#99C794` |
| 🩵 CSS Properties / Operators | Teal | `#5FB3B3` |
| 🔵 Functions / Markdown links | Blue | `#6699CC` |
| 🟣 Keywords / Decorators / Imports | Purple | `#C594C5` |
| ⚪ Variables / Text | Light | `#D8DEE9` |
| 🩶 Comments | Gray italic | `#65737E` |

---

## ⚡ Performance

| Metric | Value |
|---|---|
| Extension type | Pure JSON (no JavaScript) |
| Extra RAM usage | **~0 KB** |
| Background processes | **None** |
| Load time | **Instant** |
| Package size | **< 50 KB** |

> **Why?** ThemeWii has no `main` entry point in its `package.json`.  
> It loads once when VS Code starts and never runs any code.  
> This is fundamentally different from heavy extensions like Material Theme.

---

## 🌐 Compatible Editors

| Editor | Support |
|---|---|
| ✅ VS Code | Full support |
| ✅ Google Antigravity | Full support (via Open VSX) |
| ✅ VSCodium | Full support (via Open VSX) |
| ✅ Cursor | Full support |
| ✅ GitHub Codespaces | Full support |

---

## 🔧 Language Support

### Priority (crafted with love)
- **JavaScript / TypeScript** — full JSX/TSX support, decorators, types, interfaces
- **HTML / CSS / SCSS / LESS** — selectors, properties, values, units, @rules
- **Python** — self/cls, decorators, magic methods, builtins
- **Markdown** — headings, bold, italic, code, links, blockquotes, lists
- **TSX / MJS** — treated natively as JS/TS

### Also supported
- JSON / YAML · Regex · Bash · SQL · and more via TextMate grammars

---

## 🖥️ Installation

### Via Marketplace
1. Open VS Code
2. Press `Ctrl+Shift+X` → search `ThemeWii`
3. Click **Install**
4. Press `Ctrl+K Ctrl+T` → choose **DarkWii** or **OceanWii**

### Via Google Antigravity (Open VSX)
1. Open Antigravity
2. Extensions panel → search `ThemeWii`
3. Install → select your theme

---

## 🎛️ Recommended Settings

Add to your `settings.json` for the best experience:

```json
{
  "editor.fontFamily": "Fira Code, Cascadia Code, 'Courier New', monospace",
  "editor.fontLigatures": true,
  "editor.fontSize": 14,
  "editor.lineHeight": 1.6,
  "editor.letterSpacing": 0.3,
  "editor.smoothScrolling": true,
  "editor.cursorBlinking": "smooth",
  "editor.cursorSmoothCaretAnimation": "on",
  "workbench.colorTheme": "DarkWii"
}
```

---

## 📁 Icon

Place your 128×128 PNG icon at:
```
recursos/icono/icon.png
```

---

## 🐛 Issues & Feedback

Found a color that looks off in your language? Open an issue!  
[GitHub Issues →](https://github.com/wtaype/themewiie/issues)

---

## 📜 License

MIT © wtaype
