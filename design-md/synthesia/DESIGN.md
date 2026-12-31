# Synthesia Design System
> Enterprise AI video creation platform with a clean, professional aesthetic — white surfaces, teal-green brand, and AI-presenter-first UI.

---

## 1. Visual Theme & Atmosphere
Synthesia is an enterprise-grade AI video creation platform that generates professional training, marketing, and communications videos using AI-powered presenters (avatars) in 140+ languages. The interface is polished and business-focused — clean white surfaces, a confident teal-green brand, and a full video studio with scene management. The experience feels like PowerPoint meets video production: slide-based scenes on the left, an editing canvas in the center, and properties on the right. The tone is enterprise-professional, HR-and-L&D-focused, and productivity-first.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#00C4A0` | Brand teal-green, CTAs, active |
| `--color-primary-dark` | `#009E82` | Hover/active |
| `--color-primary-light` | `#E6F9F6` | Teal tint backgrounds |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F4F5F7` | Sidebar, properties panel |
| `--color-bg-canvas` | `#1E1E2E` | Video editing canvas |
| `--color-bg-scene` | `#2A2A3E` | Scene thumbnail |
| `--color-border` | `#E1E4E8` | Default borders |
| `--color-border-focus` | `#00C4A0` | Focused inputs |
| `--color-text-primary` | `#1A1D23` | Headings, body |
| `--color-text-secondary` | `#5A6478` | Labels, meta |
| `--color-text-muted` | `#9EA8B3` | Placeholders |
| `--color-scene-active` | `#00C4A0` | Active scene border |
| `--color-enterprise` | `#1A1D23` | Enterprise badge |
| `--color-success` | `#10B981` | Published, done |
| `--color-warning` | `#F59E0B` | Processing |
| `--color-error` | `#EF4444` | Failed |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 20px;
--font-size-xl: 26px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.3;
--line-height-base: 1.5;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Project Title | 26px | 700 | 1.3 |
| Panel Section | 13px | 600 | 1.3 |
| Scene Title | 12px | 500 | 1.3 |
| Script Line | 14px | 400 | 1.65 |
| Property Label | 12px | 600 | 1.3 |
| Button Text | 14px | 600 | 1 |

## 4. Component Stylings
```css
/* Export / Generate Button */
.button-primary {
  background: #00C4A0;
  color: #FFFFFF;
  border: none;
  border-radius: 8px;
  padding: 10px 24px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 7px;
  transition: background 0.15s;
}
.button-primary:hover { background: #009E82; }

/* Scene Thumbnail Card */
.scene-card {
  position: relative;
  border-radius: 8px;
  overflow: hidden;
  cursor: pointer;
  border: 2px solid transparent;
  background: #2A2A3E;
  transition: border-color 0.15s;
}
.scene-card--active { border-color: #00C4A0; }
.scene-card__preview {
  width: 100%;
  aspect-ratio: 16/9;
  object-fit: cover;
  display: block;
  background: #1E1E2E;
}
.scene-card__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 6px 8px;
  background: #1A1A2A;
}
.scene-card__number { font-size: 11px; color: #9EA8B3; font-weight: 500; }
.scene-card__duration { font-size: 11px; color: #9EA8B3; }

/* Avatar Selector */
.avatar-select-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 12px;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.08s;
}
.avatar-select-item:hover { background: #F4F5F7; }
.avatar-select-item--active { background: #E6F9F6; }
.avatar-portrait {
  width: 44px; height: 44px;
  border-radius: 8px;
  object-fit: cover;
  flex-shrink: 0;
  background: #E1E4E8;
}
.avatar-name { font-size: 13px; font-weight: 500; color: #1A1D23; }
.avatar-language { font-size: 11px; color: #5A6478; }

/* Properties Panel Input */
.properties-input {
  background: #FFFFFF;
  border: 1px solid #E1E4E8;
  border-radius: 6px;
  padding: 8px 12px;
  font-size: 13px;
  color: #1A1D23;
  font-family: var(--font-sans);
  width: 100%;
  box-sizing: border-box;
  transition: border-color 0.15s;
}
.properties-input:focus {
  outline: none;
  border-color: #00C4A0;
  box-shadow: 0 0 0 3px rgba(0,196,160,0.12);
}

/* Script Editor */
.script-editor {
  background: #FFFFFF;
  border: 1px solid #E1E4E8;
  border-radius: 8px;
  padding: 14px;
  font-size: 14px;
  font-family: var(--font-sans);
  color: #1A1D23;
  line-height: 1.65;
  min-height: 100px;
  resize: vertical;
  width: 100%;
  box-sizing: border-box;
  transition: border-color 0.15s;
}
.script-editor:focus {
  outline: none;
  border-color: #00C4A0;
  box-shadow: 0 0 0 3px rgba(0,196,160,0.12);
}

/* Video Project Card */
.project-card {
  background: #FFFFFF;
  border: 1px solid #E1E4E8;
  border-radius: 10px;
  overflow: hidden;
  cursor: pointer;
  transition: box-shadow 0.15s;
}
.project-card:hover { box-shadow: 0 6px 20px rgba(0,0,0,0.08); }
.project-card__thumbnail {
  width: 100%;
  aspect-ratio: 16/9;
  object-fit: cover;
  background: #1E1E2E;
}
.project-card__body { padding: 12px 14px; }
.project-card__title {
  font-size: 14px;
  font-weight: 600;
  color: #1A1D23;
  margin-bottom: 4px;
}
.project-card__meta { font-size: 12px; color: #5A6478; }

/* Status Chip */
.status-chip {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 2px 10px;
  border-radius: 100px;
  font-size: 11px;
  font-weight: 600;
}
.status-chip--done { background: #D1FAE5; color: #065F46; }
.status-chip--processing { background: #FEF3C7; color: #92400E; }
.status-chip--failed { background: #FEE2E2; color: #991B1B; }
.status-chip--draft { background: #F4F5F7; color: #5A6478; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Icon gaps |
| `--spacing-sm` | `8px` | Scene panel items |
| `--spacing-md` | `14px` | Panel padding |
| `--spacing-lg` | `20px` | Section gaps |
| `--spacing-xl` | `32px` | Page gutter |
| `--scenes-panel-width` | `200px` | Left scene list |
| `--properties-panel-width` | `280px` | Right properties |
| `--radius-md` | `8px` | Buttons, scene cards |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 1px 3px rgba(0,0,0,0.06); }
.shadow-hover { box-shadow: 0 6px 20px rgba(0,0,0,0.08); }
.shadow-modal { box-shadow: 0 16px 40px rgba(0,0,0,0.12); }
```

## 7. Do's and Don'ts
**Do:**
- Scene panel thumbnails are always dark (#2A2A3E); active scene has teal border
- Avatar portraits in selector panels are 44px rounded squares (not circles)
- Primary button is solid teal; it's always "Export" or the main action of the page
- Script editor line height is 1.65 — text is meant to be read aloud, not scanned

**Don't:**
- Don't use a dark background outside the canvas and scene thumbnails
- Don't use the teal for error/warning states — it's the brand's positive action color
- Don't use circular avatar portraits — Synthesia uses rounded rectangles (8px radius)

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column; studio hidden |
| Tablet | 768px | 2-panel studio |
| Desktop | 1024px | Full 3-panel studio |
| Wide | 1440px | Wider canvas + expanded panels |

## 9. Agent Prompt Guide
```
You are designing for Synthesia — enterprise AI video creation platform.
Use a white background (#FFFFFF) with light gray surface panels (#F4F5F7).
Brand teal-green (#00C4A0) is the primary color — CTA buttons, active scene border, focus states.
Studio layout is 3 panels: scenes list (left, 200px, dark thumbnails), video canvas (center, dark #1E1E2E), properties (right, 280px, white).
Scene cards show 16:9 dark thumbnails with teal border when active and scene number + duration in the footer.
Avatar selector items are row-based: 44px rounded-square portrait, name, and language. Active = teal tint background.
Script editor has 1.65 line height for readability.
Status chips: green (done), amber (processing), red (failed), gray (draft) — small pill-shaped.
Tone is enterprise-professional, HR-L&D-focused, PowerPoint-meets-video, clean-structured, and AI-presenter-first.
```
