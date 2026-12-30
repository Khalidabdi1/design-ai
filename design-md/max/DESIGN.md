# Max (HBO Max) Design System
> Premium streaming platform with a cinematic dark aesthetic — deep indigo-black surfaces, purple-blue gradient brand, and prestige-content-first UI.

---

## 1. Visual Theme & Atmosphere
Max (formerly HBO Max) is Warner Bros. Discovery's flagship streaming platform, home to HBO originals, DC films, Warner Bros. movies, CNN, and more. The interface is dark and cinematic, reflecting the prestige quality of HBO content. Deep indigo-black backgrounds with a purple-to-blue gradient brand signal premium entertainment. Horizontal carousels of hero artwork dominate the visual language, organized by content type and franchise. The Max redesign modernized HBO Max's look with a bolder gradient identity and cleaner card patterns. The tone is prestige, cinematic, and content-rich.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-brand-start` | `#5B2BEE` | Gradient start (deep violet) |
| `--color-brand-end` | `#0067FF` | Gradient end (vivid blue) |
| `--color-brand-gradient` | `linear-gradient(135deg, #5B2BEE, #0067FF)` | Brand gradient |
| `--color-bg-base` | `#040208` | App background |
| `--color-bg-nav` | `#040208` | Top navigation |
| `--color-bg-card` | `#0E0C1A` | Content card surfaces |
| `--color-bg-elevated` | `#1A1628` | Modals, dropdowns |
| `--color-bg-panel` | `#0A0814` | Sidebar panels |
| `--color-border` | `#1E1A30` | Panel borders |
| `--color-text-primary` | `#FFFFFF` | Titles, primary text |
| `--color-text-secondary` | `#9B99B2` | Metadata, descriptions |
| `--color-text-muted` | `#5A5870` | Timestamps, placeholders |
| `--color-hbo` | `#FFFFFF` | HBO logo on dark |
| `--color-dc` | `#0067FF` | DC brand blue |
| `--color-new` | `#5B2BEE` | New episode badge |
| `--color-rating` | `#F59E0B` | Star/rating |
| `--color-success` | `#22C55E` | Watchlist added |
| `--color-error` | `#EF4444` | Playback error |

## 3. Typography Rules
```css
--font-sans: 'Inter', 'HBO Sans', -apple-system, sans-serif;
--font-size-xs: 10px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 22px;
--font-size-xl: 36px;
--font-size-hero: 60px;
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
| Hero Title | 60px | 900 | 1.1 |
| Section Header | 22px | 700 | 1.3 |
| Card Title | 13px | 600 | 1.35 |
| Card Meta | 11px | 400 | 1.4 |
| Nav Item | 14px | 500 | 1 |
| Badge | 10px | 700 | 1 |

## 4. Component Stylings
```css
/* Play Button */
.button-play {
  background: linear-gradient(135deg, #5B2BEE, #0067FF);
  color: #FFFFFF;
  border: none;
  border-radius: 6px;
  padding: 12px 32px;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: opacity 0.15s;
}
.button-play:hover { opacity: 0.9; }

/* Add to Watchlist */
.button-watchlist {
  background: rgba(255,255,255,0.1);
  color: #FFFFFF;
  border: 2px solid rgba(255,255,255,0.3);
  border-radius: 6px;
  padding: 10px 24px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  backdrop-filter: blur(4px);
  transition: background 0.15s;
}
.button-watchlist:hover { background: rgba(255,255,255,0.2); }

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
  box-shadow: 0 16px 40px rgba(0,0,0,0.75);
}
.content-card__thumbnail {
  width: 100%;
  display: block;
  aspect-ratio: 16/9;
  object-fit: cover;
  background: #0E0C1A;
}
.content-card--poster .content-card__thumbnail { aspect-ratio: 2/3; }
.content-card__overlay {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  background: linear-gradient(to top, rgba(4,2,8,0.95), transparent);
  padding: 30px 10px 10px;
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
.content-card__meta { font-size: 10px; color: #9B99B2; }

/* New Badge */
.badge-new {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 3px;
  background: linear-gradient(135deg, #5B2BEE, #0067FF);
  font-size: 10px;
  font-weight: 700;
  color: #FFFFFF;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

/* Nav Bar */
.nav-bar {
  position: fixed;
  top: 0; left: 0; right: 0;
  height: 64px;
  background: linear-gradient(to bottom, rgba(4,2,8,0.98), transparent);
  display: flex;
  align-items: center;
  padding: 0 48px;
  gap: 32px;
  z-index: 100;
}
.nav-logo {
  height: 30px;
  flex-shrink: 0;
}
.nav-link {
  font-size: 14px;
  font-weight: 500;
  color: #9B99B2;
  text-decoration: none;
  transition: color 0.1s;
}
.nav-link:hover { color: #FFFFFF; }
.nav-link--active { color: #FFFFFF; font-weight: 600; }

/* Hero Section */
.hero-section {
  position: relative;
  height: 56vw;
  max-height: 700px;
  overflow: hidden;
}
.hero-bg {
  position: absolute;
  inset: 0;
  object-fit: cover;
  width: 100%;
  height: 100%;
}
.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to right, rgba(4,2,8,0.9) 40%, transparent 80%),
              linear-gradient(to top, rgba(4,2,8,0.95) 0%, transparent 50%);
}
.hero-content {
  position: absolute;
  bottom: 80px;
  left: 48px;
  max-width: 540px;
}
.hero-title {
  font-size: 60px;
  font-weight: 900;
  color: #FFFFFF;
  line-height: 1.1;
  margin-bottom: 16px;
}
.hero-meta {
  font-size: 13px;
  color: #9B99B2;
  margin-bottom: 20px;
  display: flex;
  gap: 10px;
  align-items: center;
}
.hero-actions { display: flex; gap: 12px; }

/* Progress Bar */
.progress-bar {
  height: 3px;
  background: rgba(255,255,255,0.15);
  border-radius: 2px;
  margin-top: 4px;
}
.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #5B2BEE, #0067FF);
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
| `--hero-height` | `56vw` | Hero banner |
| `--card-min-width` | `200px` | Carousel card min |
| `--radius-sm` | `3px` | Badges |
| `--radius-md` | `8px` | Cards |

## 6. Depth & Elevation
```css
.shadow-card-hover { box-shadow: 0 16px 40px rgba(0,0,0,0.75); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.9); }
```

## 7. Do's and Don'ts
**Do:**
- Use the violet→blue gradient on the primary play button and progress bars — it's Max's signature
- "New" episode badges use the brand gradient as background
- Hero title uses black (900) weight at large scale — cinematic and bold
- Nav bar gradient fades from near-black at top to transparent

**Don't:**
- Don't use a light background — Max is a fully dark cinematic platform
- Don't apply the brand gradient to anything other than primary CTAs, badges, and progress
- Don't clip hero artwork — always use full-bleed images with layered gradient overlays

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | 2-column grid; hero full-width with stacked buttons |
| Tablet | 768px | 3-column carousels |
| Desktop | 1024px | 4–5 column carousels |
| Wide | 1440px | 5–6 columns; wider hero text |

## 9. Agent Prompt Guide
```
You are designing for Max (HBO Max) — premium streaming platform.
Use a near-black background (#040208) with card surfaces at #0E0C1A.
Brand gradient is deep violet (#5B2BEE) → vivid blue (#0067FF); use it on the play button, "New" badges, and progress bar fills.
Play button uses the full gradient; Watchlist button is a glass-border style with blur.
Content cards are 16:9 (shows/movies) or 2:3 (posters), scale 1.05× on hover with heavy shadow.
Hero section: full-bleed background image with two gradient overlays (right-to-transparent, bottom-to-near-black). Hero title is 60px black-weight white text.
Nav bar gradient fades from #040208 at top to transparent; episode progress bars use the brand gradient.
Tone is prestige-cinematic, HBO-premium, content-first, and immersive-dark.
```
