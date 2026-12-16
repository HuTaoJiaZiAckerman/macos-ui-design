---
name: macos-ui-design
description: Build web interfaces with macOS-style UI design system featuring Catppuccin Mocha dark theme and Apple system colors light theme. Use when creating desktop-like web applications, editors, dashboards, or any UI that needs native macOS aesthetics with traffic light buttons, frosted sidebar materials, and system-style components. Includes complete design tokens, typography, spacing, animations, and component patterns.
---

# macOS UI Design System

## Overview

Create web interfaces with authentic macOS aesthetics using a complete design system based on Catppuccin Mocha (dark) and Apple system colors (light). Provides native-like window chrome, toolbar buttons, status bars, and smooth theme transitions.

## When to Use

- Desktop-style web applications (editors, IDEs, dashboards)
- UIs requiring macOS window chrome (traffic lights, title bars)
- Projects needing both dark and light themes with system colors
- Applications with sidebars, toolbars, and status bars
- Any interface targeting a native macOS feel

## Quick Start

### 1. Apply Base Styles

```css
:root, [data-theme="dark"] {
  --bg: #1e1e2e;
  --sidebar-bg: #181825;
  --titlebar-bg: #181825;
  --border: #313244;
  --text: #cdd6f4;
  --text-secondary: #6c7086;
  --hover: #2a2b3d;
  --accent: #89b4fa;
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
}

[data-theme="light"] {
  --bg: #ffffff;
  --sidebar-bg: #f5f5f7;
  --titlebar-bg: #f5f5f7;
  --border: #d1d1d6;
  --text: #1d1d1f;
  --text-secondary: #86868b;
  --hover: #e8e8ed;
  --accent: #007aff;
}

body {
  font-family: 'Inter', 'Noto Sans SC', -apple-system, BlinkMacSystemFont, sans-serif;
  background: var(--bg);
  color: var(--text);
  -webkit-font-smoothing: antialiased;
  transition: background 0.3s, color 0.3s;
}
```

### 2. Create Title Bar

```html
<div class="titlebar">
  <div class="traffic-lights">
    <button class="traffic-light red"></button>
    <button class="traffic-light yellow"></button>
    <button class="traffic-light green"></button>
  </div>
  <span class="titlebar-title">App Title</span>
</div>
```

### 3. Implement Theme Toggle

```javascript
let theme = localStorage.getItem('theme') || 'dark';
document.documentElement.setAttribute('data-theme', theme);

function toggleTheme() {
  theme = theme === 'dark' ? 'light' : 'dark';
  document.documentElement.setAttribute('data-theme', theme);
  localStorage.setItem('theme', theme);
}
```

## Key Components

### Traffic Light Buttons
macOS window controls (close, minimize, fullscreen) with hover icons.

### Toolbar Buttons
34x34px transparent buttons with hover lift effect (`translateY(-1px)`).

### Status Bar
26px height with accent background, matching VS Code / Xcode style.

### Split Bars
6px draggable dividers with dot handles, turn accent on hover.

### Panel Headers
11px uppercase labels with 0.5px letter-spacing (Finder/Xcode style).

## Design Tokens Reference

Load `references/design-tokens.md` for:
- Complete color token definitions (dark/light themes)
- Typography scale and font stacks
- Component CSS patterns (title bar, buttons, inputs, scrollbars)
- Animation patterns and easing functions
- Layout structure guidelines

## Animation Standards

Use `cubic-bezier(0.4, 0, 0.2, 1)` for all transitions (macOS motion curve).

```css
/* Standard transition */
transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);

/* Hover lift */
.btn:hover { transform: translateY(-1px); }

/* Theme transition */
body { transition: background 0.3s, color 0.3s; }
```

## Best Practices

1. **Always use CSS custom properties** for colors and spacing
2. **Apply theme transitions** on body and major containers
3. **Use semantic names** (--accent, --green) not literal colors
4. **Test both themes** during development
5. **Maintain 44px title bar** and **26px status bar** heights
6. **Apply retina font smoothing** for native text rendering
7. **Use system font stack** starting with Inter
8. **Keep shadows subtle** with low-opacity rgba values

## Example Layout

```
┌─────────────────────────────────────┐
│ Title Bar (44px)                    │
├──────────┬──────────────────────────┤
│ Sidebar  │ Content Area             │
│ (260px)  │ (flex: 1)                │
│          │                          │
├──────────┴──────────────────────────┤
│ Status Bar (26px, accent bg)        │
└─────────────────────────────────────┘
```

## Resources

- `references/design-tokens.md` - Complete design system reference with all tokens and component patterns
