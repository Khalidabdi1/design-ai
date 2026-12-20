# CodeSandbox Design System
> Browser-based development environment with a dark IDE aesthetic — deep surfaces, blue brand, and code-editor-first UI.

---

## 1. Visual Theme & Atmosphere
CodeSandbox is an online development environment for rapid prototyping and collaboration. The interface is a full browser IDE — dark surfaces mirroring VS Code, with a file explorer on the left, editor in the center, and preview on the right. A distinctive electric blue accent signals interactivity. Sandboxes are the primary unit: templates, forks, and live previews make sharing code instant. The tone is developer-focused, fast, and collaborative.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#0971F1` | Brand blue, CTAs, links |
| `--color-primary-dark` | `#0558C6` | Hover/active |
| `--color-primary-dim` | `rgba(9,113,241,0.12)` | Soft blue tint |
| `--color-bg-base` | `#151515` | App background |
| `--color-bg-panel` | `#1C1C1C` | Sidebar, panels |
| `--color-bg-editor` | `#111111` | Code editor background |
| `--color-bg-card` | `#252525` | Sandbox cards |
| `--color-bg-elevated` | `#2D2D2D` | Modals, dropdowns |
| `--color-bg-preview` | `#FFFFFF` | Live preview pane |
| `--color-border` | `#333333` | Panel borders |
| `--color-border-focus` | `#0971F1` | Focused input border |
| `--color-text-primary` | `#E8E8E8` | Headings, body text |
| `--color-text-secondary` | `#808080` | Labels, meta |
| `--color-text-muted` | `#505050` | Placeholders |
| `--color-syntax-blue` | `#79B8FF` | Keywords, variables |
| `--color-syntax-green` | `#85E89D` | Strings |
| `--color-syntax-orange` | `#FFAB70` | Functions |
| `--color-syntax-purple` | `#B392F0` | Types, decorators |
| `--color-success` | `#22C55E` | Running, connected |
| `--color-error` | `#F87171` | Build error |
| `--color-warning` | `#FBBF24` | Warning |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', 'Cascadia Code', monospace;
--font-size-xs: 11px;
--font-size-sm: 12px;
--font-size-base: 13px;
--font-size-md: 15px;
--font-size-lg: 18px;
--font-size-xl: 24px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.3;
--line-height-base: 1.5;
--line-height-code: 1.65;
```
| Element | Size | Weight | Font |
|---------|------|--------|------|
| Dashboard Title | 24px | 700 | Sans |
| Sandbox Name | 15px | 600 | Sans |
| Panel Label | 12px | 500 | Sans |
| File Name | 12px | 400 | Sans |
| Code | 13px | 400 | Mono |
| Tab | 12px | 500 | Sans |

## 4. Component Stylings
```css
/* CTA Button */
.button-primary {
  background: #0971F1;
  color: #FFFFFF;
  border: none;
  border-radius: 6px;
  padding: 8px 18px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s;
}
.button-primary:hover { background: #0558C6; }

/* Sandbox Card */
.sandbox-card {
  background: #252525;
  border: 1px solid #333333;
  border-radius: 10px;
  overflow: hidden;
  cursor: pointer;
  transition: border-color 0.15s, box-shadow 0.15s;
}
.sandbox-card:hover {
  border-color: #0971F1;
  box-shadow: 0 4px 16px rgba(9,113,241,0.15);
}
.sandbox-card__preview {
  width: 100%;
  aspect-ratio: 16/9;
  background: #1C1C1C;
  overflow: hidden;
  border-bottom: 1px solid #333333;
}
.sandbox-card__body { padding: 12px 14px; }
.sandbox-card__name {
  font-size: 14px;
  font-weight: 600;
  color: #E8E8E8;
  margin-bottom: 4px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.sandbox-card__meta { font-size: 11px; color: #808080; }
.sandbox-card__template {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  margin-top: 8px;
  font-size: 11px;
  color: #808080;
}
.template-icon { width: 14px; height: 14px; border-radius: 3px; }

/* Editor Tab Bar */
.tab-bar {
  background: #1C1C1C;
  border-bottom: 1px solid #333333;
  display: flex;
  align-items: center;
  overflow-x: auto;
  scrollbar-width: none;
}
.tab-bar::-webkit-scrollbar { display: none; }
.editor-tab {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 14px;
  font-size: 12px;
  color: #808080;
  cursor: pointer;
  border-right: 1px solid #333333;
  border-bottom: 2px solid transparent;
  white-space: nowrap;
  transition: color 0.1s;
  flex-shrink: 0;
}
.editor-tab:hover { color: #E8E8E8; background: #252525; }
.editor-tab--active {
  color: #E8E8E8;
  border-bottom-color: #0971F1;
  background: #111111;
}
.tab-close {
  width: 14px; height: 14px;
  opacity: 0;
  border-radius: 3px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 11px;
  transition: opacity 0.1s;
}
.editor-tab:hover .tab-close { opacity: 1; }

/* File Tree Item */
.file-item {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 12px;
  color: #B0B0B0;
  cursor: pointer;
  transition: background 0.08s, color 0.08s;
}
.file-item:hover { background: #2D2D2D; color: #E8E8E8; }
.file-item--active { background: rgba(9,113,241,0.12); color: #79B8FF; }
.file-icon { width: 14px; height: 14px; opacity: 0.7; flex-shrink: 0; }

/* Status Bar */
.status-bar {
  background: #0971F1;
  height: 22px;
  display: flex;
  align-items: center;
  padding: 0 12px;
  gap: 16px;
  font-size: 11px;
  color: rgba(255,255,255,0.9);
}
.status-item { display: flex; align-items: center; gap: 5px; cursor: pointer; }
.status-item:hover { color: #FFFFFF; }

/* Template Tag */
.template-tag {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 8px;
  border-radius: 4px;
  background: #2D2D2D;
  border: 1px solid #3A3A3A;
  font-size: 11px;
  font-weight: 500;
  color: #B0B0B0;
  font-family: var(--font-mono);
}
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | File tree gaps |
| `--spacing-sm` | `8px` | Panel rows |
| `--spacing-md` | `14px` | Card padding |
| `--spacing-lg` | `24px` | Dashboard grid gap |
| `--spacing-xl` | `40px` | Page gutter |
| `--sidebar-width` | `200px` | File tree |
| `--status-height` | `22px` | Bottom status bar |
| `--tab-height` | `36px` | Editor tab bar |
| `--radius-md` | `6px` | Buttons |
| `--radius-lg` | `10px` | Sandbox cards |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 2px 8px rgba(0,0,0,0.5); }
.shadow-hover { box-shadow: 0 4px 16px rgba(9,113,241,0.15); }
.shadow-modal { box-shadow: 0 16px 48px rgba(0,0,0,0.7); }
```

## 7. Do's and Don'ts
**Do:**
- Status bar at the bottom uses brand blue background — it's a VS Code-inspired pattern
- Active editor tabs have a blue bottom border (2px), not a background change
- File tree active item uses a soft blue-tinted background with blue text
- Sandbox cards show a live preview screenshot (16:9) above the name

**Don't:**
- Don't use a light background — CodeSandbox is a dark IDE environment
- Don't use serif fonts — the entire interface is monospace + Inter
- Don't use the brand blue for syntax highlighting; use the VS Code-inspired palette instead

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Dashboard card list; editor hidden |
| Tablet | 768px | Editor only; panels hidden |
| Desktop | 1024px | Explorer + Editor + Preview |
| Wide | 1440px | Full 3-pane IDE layout |

## 9. Agent Prompt Guide
```
You are designing for CodeSandbox — browser-based code editor.
Use a dark background (#151515) with panel surfaces at #1C1C1C and editor at #111111.
Electric blue (#0971F1) is the brand color — CTA buttons, active tab underline, file tree hover, status bar background.
Sandbox cards show a 16:9 dark preview area, with a name (14px bold) and meta (11px muted) below.
Editor tabs have a blue 2px bottom border when active; inactive tabs are muted gray.
The status bar at the bottom is a solid blue (#0971F1) strip with 11px white text.
File tree items are 12px with a type icon; active file uses blue-tinted background and blue text.
Tone is developer-dark, IDE-native, collaborative, and code-first.
```
