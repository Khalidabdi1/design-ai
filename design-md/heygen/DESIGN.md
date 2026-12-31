# HeyGen Design System
> AI video generation platform with a clean, modern aesthetic — white surfaces, blue-purple gradient brand, and AI-avatar-creation-first UI.

---

## 1. Visual Theme & Atmosphere
HeyGen is a leading AI video generation platform that creates professional-quality talking-head videos from text — using AI avatars and voice cloning. The interface is clean and modern, targeting marketers, content creators, and enterprises. White backgrounds with a blue-to-purple gradient brand signal creativity and AI innovation. The core UX revolves around a video studio — avatar selection, script input, voice selector, and a video preview canvas. The tone is creative-professional, AI-forward, and enterprise-approachable.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-brand-start` | `#4F6EF7` | Gradient start (blue) |
| `--color-brand-end` | `#8B46F5` | Gradient end (purple) |
| `--color-brand-gradient` | `linear-gradient(135deg, #4F6EF7, #8B46F5)` | Brand gradient |
| `--color-primary` | `#4F6EF7` | Primary blue, links, active |
| `--color-primary-dark` | `#3B5AE0` | Hover/active |
| `--color-primary-light` | `#EEF2FF` | Blue tint backgrounds |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F8F8FC` | Sidebars, panels |
| `--color-bg-hover` | `#F0F0F8` | Hovered items |
| `--color-bg-canvas` | `#1A1A2E` | Video preview canvas |
| `--color-border` | `#E5E7EB` | Default borders |
| `--color-border-focus` | `#4F6EF7` | Focused input borders |
| `--color-text-primary` | `#111827` | Headings, body |
| `--color-text-secondary` | `#6B7280` | Meta, descriptions |
| `--color-text-muted` | `#9CA3AF` | Placeholders |
| `--color-avatar-active` | `#4F6EF7` | Selected avatar ring |
| `--color-pro` | `#8B46F5` | Pro/Enterprise badge |
| `--color-success` | `#10B981` | Rendered, completed |
| `--color-warning` | `#F59E0B` | Rendering... |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 13px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 20px;
--font-size-xl: 28px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.3;
--line-height-base: 1.5;
--line-height-script: 1.65;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Studio Title | 28px | 700 | 1.25 |
| Panel Header | 16px | 600 | 1.3 |
| Avatar Name | 13px | 500 | 1.3 |
| Script Input | 14px | 400 | 1.65 |
| Property Label | 12px | 600 | 1.3 |
| Tab Label | 13px | 500 | 1 |

## 4. Component Stylings
```css
/* Generate Video Button */
.button-generate {
  background: linear-gradient(135deg, #4F6EF7, #8B46F5);
  color: #FFFFFF;
  border: none;
  border-radius: 8px;
  padding: 12px 28px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: opacity 0.15s;
}
.button-generate:hover { opacity: 0.9; }
.button-generate:disabled { opacity: 0.4; cursor: not-allowed; }

/* Avatar Card */
.avatar-card {
  position: relative;
  border-radius: 10px;
  overflow: hidden;
  cursor: pointer;
  border: 2px solid transparent;
  transition: border-color 0.15s, transform 0.15s;
}
.avatar-card:hover { transform: scale(1.03); }
.avatar-card--selected { border-color: #4F6EF7; }
.avatar-card__image {
  width: 100%;
  aspect-ratio: 9/16;
  object-fit: cover;
  display: block;
  background: #E8EAEE;
}
.avatar-card__name {
  font-size: 12px;
  font-weight: 500;
  color: #374151;
  padding: 6px 8px;
  text-align: center;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.avatar-card__selected-ring {
  position: absolute;
  inset: 0;
  border-radius: 10px;
  box-shadow: inset 0 0 0 2px #4F6EF7;
  pointer-events: none;
}
.avatar-card__check {
  position: absolute;
  top: 6px; right: 6px;
  width: 20px; height: 20px;
  border-radius: 50%;
  background: #4F6EF7;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Script Textarea */
.script-input {
  background: #FFFFFF;
  border: 1px solid #E5E7EB;
  border-radius: 8px;
  padding: 14px 16px;
  font-size: 14px;
  font-family: var(--font-sans);
  color: #111827;
  line-height: 1.65;
  resize: vertical;
  min-height: 120px;
  width: 100%;
  box-sizing: border-box;
  transition: border-color 0.15s;
}
.script-input::placeholder { color: #9CA3AF; }
.script-input:focus {
  outline: none;
  border-color: #4F6EF7;
  box-shadow: 0 0 0 3px rgba(79,110,247,0.12);
}

/* Video Canvas */
.video-canvas {
  background: #1A1A2E;
  border-radius: 12px;
  overflow: hidden;
  position: relative;
  aspect-ratio: 16/9;
  display: flex;
  align-items: center;
  justify-content: center;
}
.video-canvas--portrait { aspect-ratio: 9/16; }
.video-canvas--square { aspect-ratio: 1; }
.video-canvas__preview {
  width: 100%;
  height: 100%;
  object-fit: contain;
}
.video-canvas__avatar-preview {
  position: absolute;
  bottom: 0;
  height: 85%;
  object-fit: contain;
}

/* Video Card (library) */
.video-card {
  background: #FFFFFF;
  border: 1px solid #E5E7EB;
  border-radius: 10px;
  overflow: hidden;
  cursor: pointer;
  transition: box-shadow 0.15s;
}
.video-card:hover { box-shadow: 0 6px 20px rgba(0,0,0,0.08); }
.video-card__thumbnail {
  width: 100%;
  aspect-ratio: 16/9;
  object-fit: cover;
  display: block;
  background: #1A1A2E;
}
.video-card__body { padding: 10px 12px; }
.video-card__title {
  font-size: 14px;
  font-weight: 600;
  color: #111827;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.video-card__meta { font-size: 12px; color: #6B7280; margin-top: 3px; }

/* Status Badge */
.status-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 10px;
  border-radius: 100px;
  font-size: 11px;
  font-weight: 600;
}
.status-badge--done { background: #D1FAE5; color: #065F46; }
.status-badge--rendering { background: #FEF3C7; color: #92400E; }
.status-badge--failed { background: #FEE2E2; color: #991B1B; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Tag gaps |
| `--spacing-sm` | `8px` | Avatar grid |
| `--spacing-md` | `16px` | Panel padding |
| `--spacing-lg` | `24px` | Section gaps |
| `--spacing-xl` | `40px` | Page gutter |
| `--sidebar-width` | `280px` | Studio left panel |
| `--radius-md` | `8px` | Buttons, inputs |
| `--radius-lg` | `12px` | Video canvas, cards |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 1px 4px rgba(0,0,0,0.06); }
.shadow-hover { box-shadow: 0 6px 20px rgba(0,0,0,0.08); }
.shadow-modal { box-shadow: 0 16px 48px rgba(0,0,0,0.12); }
```

## 7. Do's and Don'ts
**Do:**
- Avatar cards are 9:16 portrait with a blue border ring on selection and a checkmark badge
- The video canvas is always dark (#1A1A2E) to preview avatar placement
- Generate button uses the brand gradient — it's the primary action on every page
- Status badges are small color-coded pills: green (done), amber (rendering), red (failed)

**Don't:**
- Don't use a dark background for the studio panels — only the canvas is dark
- Don't apply the gradient to anything other than the generate button
- Don't omit the aspect ratio selector — HeyGen supports landscape, portrait, and square

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Stacked panels; canvas above |
| Tablet | 768px | 2-panel studio layout |
| Desktop | 1024px | 3-panel: avatars + script + canvas |
| Wide | 1440px | Full 3-panel with wider canvas |

## 9. Agent Prompt Guide
```
You are designing for HeyGen — AI video generation platform.
Use a white background (#FFFFFF) with light surface panels (#F8F8FC).
Brand gradient is blue (#4F6EF7) → purple (#8B46F5); use it exclusively on the generate video button.
Avatar cards are 9:16 portrait images in a scrollable grid; selected state = blue border + checkmark badge (top-right).
Script textarea: 14px with 1.65 line height, blue border and glow on focus.
Video preview canvas is always dark (#1A1A2E), showing avatar placement; supports 16:9, 9:16, and 1:1 ratios.
Video library cards: 16:9 thumbnail, title, and status badge (green/done, amber/rendering, red/failed).
Tone is creative-professional, AI-video-first, enterprise-approachable, clean-modern, and studio-structured.
```
