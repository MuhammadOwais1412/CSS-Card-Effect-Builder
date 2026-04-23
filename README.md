# GlassForge — CSS Card Effect Builder

A browser-based visual builder for **Glassmorphism** and **Neumorphism** card effects. Adjust live controls and copy production-ready CSS instantly. No frameworks, no dependencies, no install.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![No Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen?style=flat)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat)

---

## Preview

> Open `index.html` in any modern browser — no build step required.

---

## Features

- **Two effect engines** — Glassmorphism and Neumorphism, switchable from the header
- **Real-time preview** — every control updates the card and CSS output simultaneously
- **6 theme presets** — Aurora, Ocean, Ember, Violet, Monochrome, Forest
- **4 glass sub-styles** — Glass, Frosted, Tinted, Dark
- **Custom colour picker** — hex swatches + color input
- **Geometry controls** — border radius and padding sliders
- **Extras** — hover lift animation, box shadow, inner glow toggle
- **Two export modes** — Copy All (full CSS class) and Copy Inline (style attribute string)
- **Syntax-highlighted CSS panel** — live output with colour-coded properties and values
- **Dark mode UI** — respects `prefers-color-scheme` automatically
- **Mobile responsive** — works on phones, tablets, and desktops

---

## Getting Started

```bash

# Open in browser
cd glassforge
open index.html
```

No npm. No build step. Just open the file.

---

## Usage

1. Choose an effect mode — **Glassmorphism** or **Neumorphism** — from the top toggle
2. Pick a theme preset or set a custom background colour
3. Adjust the sliders to dial in your exact look
4. Toggle extras (hover lift, inner glow, box shadow) as needed
5. Click **Copy All** to copy the full CSS class, or **Copy Inline** for a style attribute string
6. Paste directly into your project stylesheet

---

## CSS Output Example

**Glassmorphism**
```css
.glass-card {
  background: rgba(255, 255, 255, 0.12);
  backdrop-filter: blur(14px) saturate(180%);
  -webkit-backdrop-filter: blur(14px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 20px;
  padding: 32px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}
```

**Neumorphism**
```css
.neu-card {
  background: #e0e5ec;
  border-radius: 20px;
  padding: 32px;
  box-shadow:  10px 10px 40px rgba(0, 0, 0, 0.20),
              -10px -10px 40px rgba(255, 255, 255, 0.80);
  transition: box-shadow 0.25s ease;
}
```

---

## Browser Support

| Browser | Version | Status |
|---|---|---|
| Chrome | 90+ | ✅ Fully supported |
| Firefox | 88+ | ✅ Fully supported |
| Edge | 90+ | ✅ Fully supported |
| Safari | 14+ | ✅ Fully supported (webkit prefix included) |
| Opera | 76+ | ✅ Fully supported |
| Internet Explorer | Any | ❌ Not supported |

> **Note:** `backdrop-filter` requires content behind the card to produce a visible blur effect. It will not appear over a plain solid background.

---

## Customization

All colours are CSS custom properties at the top of the `<style>` block:

```css
:root {
  --accent:  #c8a96e;  /* Primary accent — change to your brand colour */
  --accent2: #7e6bff;  /* Secondary accent */
}
```

Theme presets and slider defaults are plain JavaScript objects — easy to extend without touching any UI code.

---

## License

MIT — free to use in personal and commercial projects.

---

*Built with pure HTML, CSS, and vanilla JavaScript. No frameworks were harmed in the making of this tool.*
