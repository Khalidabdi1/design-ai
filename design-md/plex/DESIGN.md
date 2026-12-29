# Plex Design System
> Personal media server and streaming platform with a dark, cinema-inspired aesthetic — deep charcoal surfaces, warm orange brand, and media-library-first UI.

---

## 1. Visual Theme & Atmosphere
Plex is a personal media server and streaming platform that organizes your own video, music, and photo libraries and streams them to any device — alongside free ad-supported content. The interface is dark and content-forward — deep charcoal backgrounds make artwork pop, while a warm orange accent adds energy. Plex bridges personal media hoarding with a polished streaming experience, so the UI is familiar (Netflix-like carousels) but library-metadata-rich. The tone is enthusiast-focused, warm, and media-obsessive.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#E5A00D` | Brand orange/amber, CTAs, active |
| `--color-primary-dark` | `#C48900` | Hover/active |
| `--color-primary-dim` | `rgba(229,160,13,0.15)` | Orange tint backgrounds |
| `--color-bg-base` | `#1F2326` | App background |
| `--color-bg-nav` | `#17191C` | Sidebar navigation |
| `--color-bg-card` | `#2A2F33` | Content cards |
| `--color-bg-elevated` | `#363C41` | Hover, modals |
| `--color-bg-panel` | `#232529` | Detail panels |
| `--color-border` | `#3A4045` | Default borders |
| `--color-text-primary` | `#FFFFFF` | Titles, primary text |
| `--color-text-secondary` | `#9EA8AD` | Metadata, descriptions |
| `--color-text-muted` | `#5A6468` | Ratings, timestamps |
| `--color-rating-gold` | `#E5A00D` | Star ratings |
| `--color-unwatched` | `#E5A00D` | Unwatched dot indicator |
| `--color-success` | `#30D158` | Playing, downloaded |
| `--color-error` | `#F87171` | Transcoding error |

## 3. Typography Rules
```css
--font-sans: 'Open Sans', -apple-system, BlinkMacSystemFont, sans-serif;
--font-size-xs: 10px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 20px;
--font-size-xl: 28px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.25;
--line-height-base: 1.5;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Library Title | 28px | 700 | 1.25 |
| Section Header | 16px | 600 | 1.3 |
| Card Title | 13px | 600 | 1.35 |
| Card Meta | 11px | 400 | 1.4 |
| Sidebar Item | 13px | 400 | 1.4 |
| Rating / Badge | 11px | 600 | 1 |

## 4. Component Stylings
```css
/* Play Button */
.button-play {
  background: #E5A00D;
  color: #000000;
  border: none;
  border-radius: 4px;
  padding: 10px 24px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 7px;
  transition: background 0.15s;
}
.button-play:hover { background: #C48900; }

/* Poster Card */
.poster-card {
  position: relative;
  border-radius: 6px;
  overflow: hidden;
  cursor: pointer;
  flex-shrink: 0;
  transition: transform 0.18s, box-shadow 0.18s;
}
.poster-card:hover {
  transform: scale(1.04);
  z-index: 2;
  box-shadow: 0 12px 32px rgba(0,0,0,0.6);
}
.poster-card__image {
  width: 100%;
  display: block;
  aspect-ratio: 2/3;
  object-fit: cover;
  background: #2A2F33;
}
.poster-card--wide .poster-card__image { aspect-ratio: 16/9; }
.poster-card__unwatched {
  position: absolute;
  top: 6px; right: 6px;
  width: 10px; height: 10px;
  border-radius: 50%;
  background: #E5A00D;
}
.poster-card__progress {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  height: 3px;
  background: rgba(255,255,255,0.15);
}
.poster-card__progress-fill {
  height: 100%;
  background: #E5A00D;
}
.poster-card__info {
  padding: 8px 4px;
}
.poster-card__title {
  font-size: 12px;
  font-weight: 600;
  color: #FFFFFF;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.poster-card__meta { font-size: 10px; color: #9EA8AD; margin-top: 1px; }

/* Sidebar Nav */
.sidebar {
  width: 220px;
  background: #17191C;
  border-right: 1px solid #3A4045;
  height: 100vh;
  overflow-y: auto;
  flex-shrink: 0;
}
.sidebar-section-header {
  padding: 16px 16px 6px;
  font-size: 10px;
  font-weight: 700;
  color: #5A6468;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}
.sidebar-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 16px;
  font-size: 13px;
  color: #9EA8AD;
  text-decoration: none;
  cursor: pointer;
  border-radius: 0;
  transition: background 0.08s, color 0.08s;
}
.sidebar-item:hover { background: #2A2F33; color: #FFFFFF; }
.sidebar-item--active {
  color: #E5A00D;
  background: rgba(229,160,13,0.08);
  border-left: 3px solid #E5A00D;
  padding-left: 13px;
}
.sidebar-icon { width: 18px; height: 18px; opacity: 0.7; flex-shrink: 0; }

/* Rating Badge */
.rating-badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 11px;
  font-weight: 600;
  color: #E5A00D;
}
.star-icon { font-size: 10px; }

/* Quality Badge */
.quality-badge {
  display: inline-block;
  padding: 1px 5px;
  border-radius: 3px;
  border: 1px solid #5A6468;
  font-size: 9px;
  font-weight: 700;
  color: #9EA8AD;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}
.quality-badge--4k { border-color: #E5A00D; color: #E5A00D; }

/* Player Controls */
.player-controls {
  background: linear-gradient(to top, rgba(31,35,38,0.98), transparent);
  padding: 24px 48px 20px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.player-scrubber {
  height: 4px;
  background: rgba(255,255,255,0.25);
  border-radius: 2px;
  cursor: pointer;
  position: relative;
}
.player-scrubber-fill {
  height: 100%;
  background: #E5A00D;
  border-radius: 2px;
}
.player-scrubber-thumb {
  width: 14px; height: 14px;
  border-radius: 50%;
  background: #E5A00D;
  position: absolute;
  top: 50%; transform: translateY(-50%);
}
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Dot, badge gaps |
| `--spacing-sm` | `8px` | Card meta |
| `--spacing-md` | `16px` | Row gaps |
| `--spacing-lg` | `24px` | Section spacing |
| `--spacing-xl` | `40px` | Page gutter |
| `--sidebar-width` | `220px` | Left navigation |
| `--radius-sm` | `3px` | Quality badges |
| `--radius-md` | `6px` | Poster cards |

## 6. Depth & Elevation
```css
.shadow-card-hover { box-shadow: 0 12px 32px rgba(0,0,0,0.6); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.85); }
```

## 7. Do's and Don'ts
**Do:**
- Unwatched indicator is a small orange dot in the top-right corner of the poster
- In-progress items show an orange progress bar at the bottom of the poster
- Active sidebar items have a 3px orange left border and a soft orange tint background
- Quality badges (4K, HDR) use an orange border/text; others use muted gray

**Don't:**
- Don't use a light background — Plex is a full dark-mode media app
- Don't use the orange brand color for error states; it's reserved for positive/active
- Don't remove the sidebar — it's essential for library navigation

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | 2-column posters; sidebar hidden |
| Tablet | 768px | 3–4 columns; sidebar collapsible |
| Desktop | 1024px | Sidebar + 4–5 column carousels |
| Wide | 1440px | Full sidebar + 5–6 columns |

## 9. Agent Prompt Guide
```
You are designing for Plex — personal media server and streaming platform.
Use a dark charcoal background (#1F2326) with sidebar at #17191C and card surfaces at #2A2F33.
Warm orange (#E5A00D) is the brand color — play button (black text on orange), active sidebar item (3px left border + tint), unwatched dot, progress bar fill, star ratings, and 4K badges.
Poster cards are 2:3 aspect ratio with an orange unwatched dot (top-right) and an orange progress bar (bottom edge) for in-progress content.
Sidebar section headers are 10px uppercase muted; active items have an orange left border.
Quality badges (1080p, 4K, HDR) are small border-outlined chips; 4K chips use orange.
Tone is enthusiast-dark, media-library-rich, cinema-warm, and streaming-familiar.
```
