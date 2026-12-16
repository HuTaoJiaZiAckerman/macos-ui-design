# macOS UI Design System

## Color Tokens

### Dark Theme (Catppuccin Mocha)

```css
:root, [data-theme="dark"] {
  /* Backgrounds */
  --bg: #1e1e2e;              /* Main background */
  --sidebar-bg: #181825;      /* Sidebar, titlebar */
  --titlebar-bg: #181825;     /* Title bar */
  --editor-bg: #1e1e2e;       /* Editor/content area */
  --tab-bg: #181825;          /* Tab bar */
  
  /* Borders & Surfaces */
  --border: #313244;          /* All borders */
  --hover: #2a2b3d;           /* Hover states */
  --active: #313244;          /* Active/selected */
  --surface0: #313244;        /* Surface level 0 */
  --surface1: #45475a;        /* Surface level 1 */
  --surface2: #585b70;        /* Surface level 2 */
  
  /* Text */
  --text: #cdd6f4;            /* Primary text */
  --text-secondary: #6c7086;  /* Muted text */
  
  /* Accent & Status */
  --accent: #89b4fa;          /* Primary accent (blue) */
  --accent-hover: #a4c4fb;    /* Accent hover */
  --green: #a6e3a1;           /* Success */
  --red: #f38ba8;             /* Error */
  --yellow: #f9e2af;          /* Warning */
  --peach: #fab387;           /* Info */
  --mauve: #cba6f7;           /* Special */
  
  /* Effects */
  --shadow: rgba(0, 0, 0, 0.15);
  --input-bg: #1e1e2e;
}
```

### Light Theme (Apple System Colors)

```css
[data-theme="light"] {
  /* Backgrounds */
  --bg: #ffffff;
  --sidebar-bg: #f5f5f7;      /* Apple SF gray */
  --titlebar-bg: #f5f5f7;
  --editor-bg: #ffffff;
  --tab-bg: #e8e8ed;
  
  /* Borders & Surfaces */
  --border: #d1d1d6;
  --hover: #e8e8ed;
  --active: #d1d1d6;
  --surface0: #e8e8ed;
  --surface1: #d1d1d6;
  --surface2: #86868b;
  
  /* Text */
  --text: #1d1d1f;            /* Apple near-black */
  --text-secondary: #86868b;  /* Apple secondary gray */
  
  /* Accent & Status */
  --accent: #007aff;          /* Apple system blue */
  --accent-hover: #0056b3;
  --green: #34c759;
  --red: #ff3b30;
  --yellow: #ff9500;
  --peach: #ff6b35;
  --mauve: #af52de;
  
  /* Effects */
  --shadow: rgba(0, 0, 0, 0.08);
  --input-bg: #ffffff;
}
```

## Spacing & Radius Tokens

```css
:root {
  --radius-sm: 6px;   /* Small buttons, inputs, tree items */
  --radius-md: 8px;   /* Medium buttons, tabs, cards */
  --radius-lg: 12px;  /* Large cards, modals */
}
```

## Typography

### Font Stack

```css
font-family: 'Inter', 'Noto Sans SC', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
```

### Font Smoothing (macOS Retina)

```css
-webkit-font-smoothing: antialiased;
-moz-osx-font-smoothing: grayscale;
```

### Type Scale

| Size | Weight | Usage |
|------|--------|-------|
| 11px | 600 | Section headers (UPPERCASE) |
| 12px | 500 | Status bar, tabs, badges |
| 13px | 400-500 | Body text, inputs, tree items |
| 14px | 400 | Base body text |
| 14px | 600 | Titles, headings |

### Monospace Font

```css
font-family: 'JetBrains Mono', 'Fira Code', 'Cascadia Code', 'Consolas', monospace;
```

## Component Patterns

### Title Bar (44px height)

```css
.titlebar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 44px;
  padding: 0 16px;
  background: var(--titlebar-bg);
  border-bottom: 1px solid var(--border);
  user-select: none;
}

.titlebar-title {
  font-size: 13px;
  font-weight: 600;
  color: var(--text);
  letter-spacing: 0.3px;
}
```

### Traffic Light Buttons (macOS Window Controls)

```css
.traffic-lights {
  display: flex;
  gap: 8px;
}

.traffic-light {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  border: none;
  cursor: pointer;
}

.traffic-light.red { background: #ff5f57; }
.traffic-light.yellow { background: #febc2e; }
.traffic-light.green { background: #28c840; }
```

### Toolbar Buttons (34x34px)

```css
.toolbar-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border: none;
  border-radius: var(--radius-md);
  background: transparent;
  color: var(--text-secondary);
  cursor: pointer;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.toolbar-btn:hover {
  background: var(--hover);
  color: var(--text);
  transform: translateY(-1px);
}

.toolbar-btn.active {
  background: var(--accent);
  color: white;
  box-shadow: 0 2px 8px var(--shadow);
}
```

### Primary Action Button

```css
.btn-primary {
  background: var(--accent);
  color: white;
  padding: 8px 16px;
  border: none;
  border-radius: var(--radius-md);
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 2px 8px rgba(137, 180, 250, 0.3);
}

.btn-primary:hover {
  background: var(--accent-hover);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(137, 180, 250, 0.4);
}
```

### Panel Header (Sidebar Section)

```css
.panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 14px;
  background: var(--tab-bg);
  border-bottom: 1px solid var(--border);
  min-height: 36px;
}

.panel-label {
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--text-secondary);
}
```

### Status Bar (26px height, accent background)

```css
.statusbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 26px;
  padding: 0 14px;
  background: var(--accent);
  color: white;
  font-size: 12px;
  font-weight: 500;
  user-select: none;
}
```

### Split Bar (Draggable Divider)

```css
.split-bar {
  width: 6px;
  background: var(--border);
  cursor: col-resize;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}

.split-bar:hover,
.split-bar.dragging {
  background: var(--accent);
}
```

### Input Fields

```css
.input {
  background: var(--input-bg);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 8px 12px;
  color: var(--text);
  font-size: 13px;
  transition: all 0.2s;
}

.input:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(137, 180, 250, 0.15);
  outline: none;
}
```

### Scrollbars (macOS Overlay Style)

```css
::-webkit-scrollbar {
  width: 10px;
  height: 10px;
}

::-webkit-scrollbar-track {
  background: transparent;
}

::-webkit-scrollbar-thumb {
  background: var(--border);
  border-radius: 5px;
  border: 2px solid transparent;
  background-clip: padding-box;
}

::-webkit-scrollbar-thumb:hover {
  background: var(--text-secondary);
  border: 2px solid transparent;
  background-clip: padding-box;
}
```

## Animation Patterns

### Standard Easing

```css
transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
```

### Hover Lift Effect

```css
.btn:hover {
  transform: translateY(-1px);
}
```

### Scale on Hover (Small Icons)

```css
.icon-btn:hover {
  transform: scale(1.05);
}
```

### Menu Entrance

```css
@keyframes menuIn {
  from {
    opacity: 0;
    transform: translateY(-4px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.menu {
  animation: menuIn 0.15s ease;
}
```

## Layout Structure

```
.app (flex column, 100vh)
  .titlebar (44px)
  .toolbar (40px, optional)
  .app-main (flex row, flex: 1)
    .sidebar (260px, sidebar-bg)
    .split-bar (6px, draggable)
    .content (flex: 1)
  .statusbar (26px, accent bg)
```

## Theme Toggle Implementation

```javascript
// Initialize theme
let currentTheme = localStorage.getItem('theme') || 'dark';
document.documentElement.setAttribute('data-theme', currentTheme);

// Toggle function
function toggleTheme() {
  currentTheme = currentTheme === 'dark' ? 'light' : 'dark';
  document.documentElement.setAttribute('data-theme', currentTheme);
  localStorage.setItem('theme', currentTheme);
}
```

## Best Practices

1. **Use CSS custom properties** for all colors and spacing
2. **Apply theme transitions** with `transition: background 0.3s, color 0.3s`
3. **Use semantic color names** (--accent, --green) not literal (--blue, --success)
4. **Maintain contrast ratios** for accessibility
5. **Test both themes** during development
6. **Use system fonts** for native feel
7. **Apply subtle shadows** for depth (rgba with low opacity)
8. **Animate with cubic-bezier(0.4, 0, 0.2, 1)** for macOS-like motion
