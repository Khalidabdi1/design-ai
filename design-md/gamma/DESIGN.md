# Gamma Design System
> AI presentation tool with a modern, editorial aesthetic — dark canvas with gradient brand moments, card-based slides, and content-first UI.

---

## 1. Visual Theme & Atmosphere
Gamma is an AI-powered presentation and document tool that lets teams create beautiful slides, documents, and webpages in minutes. The editor is sleek and modern — a dark canvas hosts card-based slides, while a sidebar panel handles AI and formatting controls. The brand gradient (purple → pink) signals AI creativity. The UI is editorial and clean: minimal chrome, focus on the content, and generous white space within each card. The tone is creative, modern, and effortlessly polished.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-brand-start` | `#7C3AED` | Gradient start (purple) |
| `--color-brand-end` | `#EC4899` | Gradient end (pink) |
| `--color-brand-gradient` | `linear-gradient(135deg, #7C3AED, #EC4899)` | Brand gradient |
| `--color-bg-base` | `#111113` | App background |
| `--color-bg-panel` | `#1A1A1E` | Sidebar/panel |
| `--color-bg-card` | `#FFFFFF` | Slide/card surface |
| `--color-bg-elevated` | `#222226` | Hover dropdowns, tooltips |
| `--color-border` | `#2A2A30` | Panel borders |
| `--color-border-card` | `#E8E8EE` | Card/slide inner borders |
| `--color-text-primary` | `#E8E8EE` | Panel text, labels |
| `--color-text-secondary` | `#8080A0` | Muted panel labels |
| `--color-text-on-card` | `#111113` | Text inside white slides |
| `--color-ai` | `#7C3AED` | AI actions, suggestions |
| `--color-success` | `#22C55E` | Saved, published |
| `--color-warning` | `#FBBF24` | Unsaved changes |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, sans-serif;
--font-display: 'Cal Sans', 'Inter', sans-serif;
--font-mono: 'JetBrains Mono', monospace;
--font-size-xs: 11px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 22px;
--font-size-xl: 32px;
--font-size-slide-h1: 40px;
--font-size-slide-h2: 28px;
--font-size-slide-body: 18px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.2;
--line-height-base: 1.5;
```
| Element | Size | Weight | Context |
|---------|------|--------|---------|
| Slide H1 | 40px | 700 | Inside white card |
| Slide H2 | 28px | 700 | Inside white card |
| Slide Body | 18px | 400 | Inside white card |
| Panel Label | 12px | 500 | Dark sidebar |
| Panel Body | 14px | 400 | Dark sidebar |
| Toolbar Button | 12px | 500 | Floating toolbar |

## 4. Component Stylings
```css
/* AI Generate Button */
.button-ai {
  background: linear-gradient(135deg, #7C3AED, #EC4899);
  color: #FFFFFF;
  border: none;
  border-radius: 8px;
  padding: 10px 20px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 7px;
  transition: opacity 0.15s;
}
.button-ai:hover { opacity: 0.88; }
.button-ai-icon { width: 16px; height: 16px; }

/* Secondary Button */
.button-secondary {
  background: #2A2A30;
  color: #E8E8EE;
  border: 1px solid #3A3A44;
  border-radius: 8px;
  padding: 8px 16px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.1s;
}
.button-secondary:hover { background: #333340; }

/* Slide Card */
.slide-card {
  background: #FFFFFF;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 8px 32px rgba(0,0,0,0.5);
  aspect-ratio: 16/9;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 48px 56px;
  cursor: pointer;
  transition: transform 0.15s;
}
.slide-card:hover { transform: translateY(-2px); }
.slide-card__eyebrow {
  font-size: 12px;
  font-weight: 600;
  color: #7C3AED;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 10px;
}
.slide-card__title {
  font-size: 40px;
  font-weight: 700;
  color: #111113;
  line-height: 1.15;
  margin-bottom: 16px;
}
.slide-card__body {
  font-size: 18px;
  color: #444450;
  line-height: 1.65;
}

/* Slide Thumbnail (sidebar) */
.slide-thumb {
  border-radius: 6px;
  overflow: hidden;
  border: 2px solid transparent;
  cursor: pointer;
  transition: border-color 0.1s;
  aspect-ratio: 16/9;
  background: #FFFFFF;
}
.slide-thumb--active { border-color: #7C3AED; }
.slide-thumb:hover { border-color: #5A28C4; }

/* AI Suggestion Chip */
.ai-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  border-radius: 100px;
  background: rgba(124,58,237,0.12);
  border: 1px solid rgba(124,58,237,0.3);
  font-size: 12px;
  font-weight: 500;
  color: #C4B5FD;
  cursor: pointer;
  transition: background 0.1s;
}
.ai-chip:hover { background: rgba(124,58,237,0.2); }
.ai-sparkle { font-size: 11px; }

/* Toolbar */
.slide-toolbar {
  background: #1A1A1E;
  border: 1px solid #2A2A30;
  border-radius: 10px;
  padding: 6px 8px;
  display: flex;
  align-items: center;
  gap: 2px;
  box-shadow: 0 8px 24px rgba(0,0,0,0.5);
}
.toolbar-btn {
  width: 32px; height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 6px;
  border: none;
  background: transparent;
  color: #8080A0;
  cursor: pointer;
  font-size: 13px;
  transition: background 0.08s, color 0.08s;
}
.toolbar-btn:hover { background: #2A2A30; color: #E8E8EE; }
.toolbar-btn--active { background: rgba(124,58,237,0.2); color: #C4B5FD; }
.toolbar-divider { width: 1px; height: 20px; background: #2A2A30; margin: 0 4px; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Chip gaps |
| `--spacing-sm` | `8px` | Panel rows |
| `--spacing-md` | `16px` | Panel sections |
| `--spacing-lg` | `24px` | Slide spacing |
| `--spacing-xl` | `40px` | Canvas gutter |
| `--sidebar-width` | `280px` | Left slide panel |
| `--panel-right-width` | `320px` | AI/format panel |
| `--radius-md` | `8px` | Buttons, chips |
| `--radius-lg` | `12px` | Slide cards |

## 6. Depth & Elevation
```css
.shadow-slide { box-shadow: 0 8px 32px rgba(0,0,0,0.5); }
.shadow-toolbar { box-shadow: 0 8px 24px rgba(0,0,0,0.5); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.7); }
```

## 7. Do's and Don'ts
**Do:**
- Slide cards are white against a dark canvas background — this contrast is the core visual motif
- The brand gradient (purple → pink) is used exclusively for AI-powered actions and buttons
- AI suggestion chips use a purple-tinted glass background
- The floating toolbar is a dark rounded pill with icon buttons

**Don't:**
- Don't use the brand gradient for non-AI UI elements — it signals AI specifically
- Don't use dark card backgrounds for slides — Gamma slides are always white/light
- Don't add borders to slide cards — they float on the dark canvas by shadow alone

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-panel slide view |
| Tablet | 768px | Slide + compact panel |
| Desktop | 1024px | Thumbnails + canvas + AI panel |
| Wide | 1440px | Full 3-pane editor |

## 9. Agent Prompt Guide
```
You are designing for Gamma — AI presentation and document tool.
Use a very dark background (#111113) with panel surfaces at #1A1A1E.
White slide cards (#FFFFFF) float on the dark canvas with a large box-shadow, 16:9 aspect ratio, 12px radius.
Brand gradient (purple #7C3AED → pink #EC4899) is used ONLY for AI-powered actions.
AI suggestion chips are purple-tinted glass: rgba(124,58,237,0.12) background, purple border, lavender text.
Slide card text: dark (#111113) H1 at 40px bold, H2 at 28px, body at 18px with generous line height.
Floating toolbar is a dark rounded panel (#1A1A1E) with icon buttons that highlight in purple when active.
Tone is AI-creative, editorial-modern, dark-canvas, content-first, and effortlessly polished.
```
