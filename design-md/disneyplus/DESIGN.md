# Disney+ Design System
> Premium streaming platform with an immersive, cinematic aesthetic — deep midnight blue surfaces, iconic brand gradient, and content-first UI.

---

## 1. Visual Theme & Atmosphere
Disney+ is Disney's flagship streaming service carrying Disney, Pixar, Marvel, Star Wars, and National Geographic content. The interface is cinematic and premium — deep midnight blue backgrounds evoke a theater environment, while bold hero artwork and franchise logos dominate. The brand gradient moves from blue to purple to signal magic and wonder. Horizontal carousels organized by franchise create a familiar, browseable experience. The tone is family-friendly, premium, and brand-rich.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-brand-blue` | `#113CCA` | Disney+ primary blue |
| `--color-brand-gradient` | `linear-gradient(135deg, #113CCA, #4A1FCC)` | Brand gradient |
| `--color-bg-base` | `#040714` | App background |
| `--color-bg-nav` | `#040714` | Top navigation |
| `--color-bg-card` | `#101728` | Content card hover bg |
| `--color-bg-panel` | `#0C1526` | Sidebar, panels |
| `--color-bg-elevated` | `#1A2744` | Modals, dropdowns |
| `--color-border` | `#1E2F50` | Panel dividers |
| `--color-text-primary` | `#FFFFFF` | Titles, primary text |
| `--color-text-secondary` | `#9EA6B4` | Metadata, descriptions |
| `--color-text-muted` | `#5A6478` | Timestamps, secondary |
| `--color-disney` | `#113CCA` | Disney brand blue |
| `--color-marvel` | `#EC1D24` | Marvel red |
| `--color-starwars` | `#FFE81F` | Star Wars yellow |
| `--color-pixar` | `#00A8E0` | Pixar cyan |
| `--color-natgeo` | `#F7C948` | Nat Geo yellow |
| `--color-new` | `#113CCA` | New episode badge |
| `--color-success` | `#30D158` | Downloaded, watchlist added |

## 3. Typography Rules
```css
--font-sans: 'Avenir Next', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
--font-size-xs: 10px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 22px;
--font-size-xl: 32px;
--font-size-hero: 56px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--font-weight-black: 900;
--line-height-tight: 1.15;
--line-height-base: 1.5;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Hero Title | 56px | 900 | 1.1 |
| Section Header | 22px | 700 | 1.3 |
| Card Title | 13px | 600 | 1.35 |
| Card Meta | 11px | 400 | 1.4 |
| Nav Item | 14px | 500 | 1 |
| Badge | 10px | 700 | 1 |

## 4. Component Stylings
```css
/* Play Button */
.button-play {
  background: #FFFFFF;
  color: #040714;
  border: none;
  border-radius: 4px;
  padding: 12px 32px;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: background 0.15s;
}
.button-play:hover { background: rgba(255,255,255,0.85); }

/* Watchlist Button */
.button-watchlist {
  background: rgba(255,255,255,0.15);
  color: #FFFFFF;
  border: 2px solid rgba(255,255,255,0.4);
  border-radius: 4px;
  padding: 10px 24px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  backdrop-filter: blur(4px);
  transition: background 0.15s;
}
.button-watchlist:hover { background: rgba(255,255,255,0.25); }

/* Content Card */
.content-card {
  position: relative;
  border-radius: 8px;
  overflow: hidden;
  cursor: pointer;
  flex-shrink: 0;
  transition: transform 0.2s, box-shadow 0.2s;
}
.content-card:hover {
  transform: scale(1.05);
  z-index: 2;
  box-shadow: 0 16px 40px rgba(0,0,0,0.7);
}
.content-card__thumbnail {
  width: 100%;
  display: block;
  aspect-ratio: 16/9;
  object-fit: cover;
  background: #101728;
}
.content-card--poster .content-card__thumbnail { aspect-ratio: 2/3; }
.content-card__overlay {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  background: linear-gradient(to top, rgba(4,7,20,0.95) 0%, transparent 100%);
  padding: 28px 10px 10px;
  opacity: 0;
  transition: opacity 0.2s;
}
.content-card:hover .content-card__overlay { opacity: 1; }
.content-card__title {
  font-size: 12px;
  font-weight: 600;
  color: #FFFFFF;
  margin-bottom: 2px;
}
.content-card__meta { font-size: 10px; color: #9EA6B4; }

/* Franchise Badge */
.franchise-badge {
  display: inline-flex;
  align-items: center;
  padding: 2px 8px;
  border-radius: 3px;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}
.franchise-badge--disney { background: #113CCA; color: #FFFFFF; }
.franchise-badge--marvel { background: #EC1D24; color: #FFFFFF; }
.franchise-badge--starwars { background: #FFE81F; color: #000000; }
.franchise-badge--pixar { background: #00A8E0; color: #FFFFFF; }
.franchise-badge--natgeo { background: #F7C948; color: #000000; }

/* Nav Bar */
.nav-bar {
  position: fixed;
  top: 0; left: 0; right: 0;
  height: 68px;
  background: linear-gradient(to bottom, rgba(4,7,20,0.98) 0%, transparent 100%);
  display: flex;
  align-items: center;
  padding: 0 48px;
  gap: 36px;
  z-index: 100;
}
.nav-logo {
  height: 28px;
  flex-shrink: 0;
}
.nav-link {
  font-size: 14px;
  font-weight: 500;
  color: #9EA6B4;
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
  background: #113CCA;
  border-radius: 2px;
}
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Badge gaps |
| `--spacing-sm` | `8px` | Card meta |
| `--spacing-md` | `16px` | Row gaps |
| `--spacing-lg` | `24px` | Section spacing |
| `--spacing-xl` | `48px` | Page gutter |
| `--hero-height` | `60vw` | Hero banner max |
| `--card-min-width` | `200px` | Carousel card min |
| `--radius-sm` | `3px` | Badges |
| `--radius-md` | `8px` | Cards |

## 6. Depth & Elevation
```css
.shadow-card-hover { box-shadow: 0 16px 40px rgba(0,0,0,0.7); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.9); }
```

## 7. Do's and Don'ts
**Do:**
- Franchise badges color-code by brand: Disney (blue), Marvel (red), Star Wars (yellow/black), Pixar (cyan), Nat Geo (yellow/black)
- Play button is white with dark text — high contrast, movie-ticket feel
- Cards scale 1.05× on hover with a heavy shadow
- Episode progress bars use brand blue on a white-tinted dark track

**Don't:**
- Don't use a light background — Disney+ is fully dark cinematic
- Don't mix franchise brand colors across badges
- Don't clip hero artwork — always use full-bleed images with a gradient overlay

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | 2-column grid; hero full-width |
| Tablet | 768px | 3-column carousels |
| Desktop | 1024px | 4–5 column carousels |
| Wide | 1440px | 5–6 columns; wider gutter |

## 9. Agent Prompt Guide
```
You are designing for Disney+ — premium streaming platform.
Use a deep midnight blue background (#040714) with card hover surfaces at #101728.
Brand gradient is blue (#113CCA) → purple (#4A1FCC); use it for the logo and brand moments.
Play button is solid white with black text; Watchlist is a glass-border button.
Content cards are 16:9 (shows) or 2:3 (posters), scaling 1.05× on hover with a heavy shadow.
Franchise badges: Disney=blue, Marvel=red, Star Wars=yellow/black, Pixar=cyan, Nat Geo=yellow/black.
Nav bar gradient fades from near-black at top to transparent; franchise section headers use their brand color.
Tone is cinematic-premium, family-brand-rich, immersive-dark, and content-first.
```
