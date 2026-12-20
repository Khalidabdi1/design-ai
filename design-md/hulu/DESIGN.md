# Hulu Design System
> Streaming entertainment platform with a bold, dark aesthetic — deep surfaces, iconic green brand, and content-grid-first UI.

---

## 1. Visual Theme & Atmosphere
Hulu is a leading streaming service offering live TV, on-demand movies, and original content. The interface is bold and content-forward — dark charcoal surfaces let vibrant hero artwork shine, while the signature green accent adds energy and signals interactivity. The UI density is medium: hero banners dominate the top, with horizontal scroll carousels below. Navigation is minimal and unobtrusive. The overall tone is premium, modern, and entertainment-first.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#1CE783` | Brand green, CTAs, active nav, focus |
| `--color-primary-dark` | `#15C06A` | Hover/active button |
| `--color-primary-dim` | `rgba(28,231,131,0.12)` | Soft green tint |
| `--color-bg-base` | `#1A1A1A` | App background |
| `--color-bg-nav` | `#000000` | Top navigation bar |
| `--color-bg-card` | `#282828` | Content cards |
| `--color-bg-elevated` | `#333333` | Hover card state, modals |
| `--color-bg-sheet` | `#141414` | Detail panels |
| `--color-border` | `#3A3A3A` | Subtle card borders |
| `--color-text-primary` | `#FFFFFF` | Titles, primary text |
| `--color-text-secondary` | `#B3B3B3` | Metadata, descriptions |
| `--color-text-muted` | `#777777` | Timestamps, secondary meta |
| `--color-live` | `#FF4040` | Live TV indicator |
| `--color-new` | `#1CE783` | New episode badge |
| `--color-rating` | `#FBBF24` | Star rating |
| `--color-success` | `#1CE783` | Watchlist added |

## 3. Typography Rules
```css
--font-sans: 'Graphik', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
--font-size-xs: 10px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 20px;
--font-size-xl: 28px;
--font-size-hero: 44px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--font-weight-black: 900;
--line-height-tight: 1.2;
--line-height-base: 1.5;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Hero Title | 44px | 900 | 1.1 |
| Section Header | 20px | 700 | 1.3 |
| Card Title | 14px | 600 | 1.35 |
| Card Meta | 12px | 400 | 1.4 |
| Nav Item | 14px | 500 | 1 |
| Badge | 10px | 700 | 1 |

## 4. Component Stylings
```css
/* CTA Button — Watch Now */
.button-watch {
  background: #1CE783;
  color: #000000;
  border: none;
  border-radius: 4px;
  padding: 12px 28px;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  letter-spacing: 0.02em;
  transition: background 0.15s;
}
.button-watch:hover { background: #15C06A; }

/* Secondary Button */
.button-secondary {
  background: rgba(255,255,255,0.15);
  color: #FFFFFF;
  border: none;
  border-radius: 4px;
  padding: 12px 28px;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  backdrop-filter: blur(4px);
  transition: background 0.15s;
}
.button-secondary:hover { background: rgba(255,255,255,0.25); }

/* Content Card */
.content-card {
  position: relative;
  border-radius: 6px;
  overflow: hidden;
  cursor: pointer;
  flex-shrink: 0;
  transition: transform 0.2s, box-shadow 0.2s;
}
.content-card:hover {
  transform: scale(1.04);
  z-index: 2;
  box-shadow: 0 12px 32px rgba(0,0,0,0.6);
}
.content-card__thumbnail {
  width: 100%;
  display: block;
  aspect-ratio: 16/9;
  object-fit: cover;
  background: #282828;
}
.content-card__overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(to top, rgba(0,0,0,0.9) 0%, transparent 100%);
  padding: 24px 10px 10px;
  opacity: 0;
  transition: opacity 0.2s;
}
.content-card:hover .content-card__overlay { opacity: 1; }
.content-card__title {
  font-size: 13px;
  font-weight: 600;
  color: #FFFFFF;
  margin-bottom: 2px;
}
.content-card__meta { font-size: 11px; color: #B3B3B3; }

/* Live Badge */
.badge-live {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 7px;
  background: #FF4040;
  border-radius: 3px;
  font-size: 10px;
  font-weight: 700;
  color: #FFFFFF;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}
.live-dot {
  width: 5px; height: 5px;
  border-radius: 50%;
  background: #FFFFFF;
  animation: pulse 1.4s infinite;
}
@keyframes pulse { 0%,100% { opacity:1; } 50% { opacity:0.3; } }

/* Nav Bar */
.nav-bar {
  position: fixed;
  top: 0;
  left: 0; right: 0;
  height: 64px;
  background: linear-gradient(to bottom, rgba(0,0,0,0.9), transparent);
  display: flex;
  align-items: center;
  padding: 0 40px;
  gap: 32px;
  z-index: 100;
}
.nav-link {
  font-size: 14px;
  font-weight: 500;
  color: #B3B3B3;
  text-decoration: none;
  transition: color 0.1s;
}
.nav-link:hover { color: #FFFFFF; }
.nav-link--active { color: #FFFFFF; font-weight: 600; }

/* Progress Bar (episode) */
.progress-bar {
  height: 3px;
  background: rgba(255,255,255,0.2);
  border-radius: 2px;
  margin-top: 4px;
}
.progress-fill {
  height: 100%;
  background: #1CE783;
  border-radius: 2px;
  transition: width 0.3s;
}
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Badge gaps |
| `--spacing-sm` | `8px` | Card meta spacing |
| `--spacing-md` | `16px` | Row gaps |
| `--spacing-lg` | `24px` | Section spacing |
| `--spacing-xl` | `40px` | Page gutter |
| `--hero-height` | `56vw` | Hero banner |
| `--card-min-width` | `180px` | Carousel card |
| `--radius-sm` | `3px` | Badges |
| `--radius-md` | `6px` | Cards |

## 6. Depth & Elevation
```css
.shadow-card-hover { box-shadow: 0 12px 32px rgba(0,0,0,0.6); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.8); }
/* Nav uses gradient fade, not box-shadow */
```

## 7. Do's and Don'ts
**Do:**
- Use black (#000000) text on the green button — high contrast and brand-correct
- Cards scale up slightly on hover (1.04×) with a dark shadow to simulate Z-lift
- Live badges pulse their dot to signal real-time content
- Progress bars use green (#1CE783) on a white-tinted track

**Don't:**
- Don't use white backgrounds — Hulu is fully dark-mode
- Don't use the green brand color for error states; keep it only for positive actions
- Don't clip hero artwork — always use aspect-ratio 16:9 or 2:3 for posters

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | 2-column grid; hero full-width |
| Tablet | 768px | 3-column carousels |
| Desktop | 1024px | 4–5 column carousels |
| Wide | 1440px | 5–6 columns; wider gutter |

## 9. Agent Prompt Guide
```
You are designing for Hulu — streaming entertainment platform.
Use a dark charcoal background (#1A1A1A) with black nav (#000000) and card surfaces (#282828).
Signature green (#1CE783) is the brand color — CTA "Watch Now" button (black text on green), active nav items, progress bars.
Content cards scale 1.04× on hover with a dark gradient overlay revealing title and metadata.
Live TV badges are red pill with a pulsing white dot; episode progress uses a green fill on a muted track.
The nav gradient fades from black at top to transparent — no hard border.
Tone is streaming-dark, content-first, entertainment-premium, and bold.
```
