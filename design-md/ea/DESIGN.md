# EA (Electronic Arts) Design System
> Global gaming publisher with a bold, dark aesthetic — near-black surfaces, vivid orange brand, and game-catalog-first UI.

---

## 1. Visual Theme & Atmosphere
Electronic Arts (EA) is one of the world's largest video game publishers, home to franchises like FIFA/EA Sports FC, Battlefield, The Sims, Apex Legends, Madden, and Need for Speed. The digital interface — EA.com, EA App, and EA Play — is bold and dark, with near-black backgrounds that make vivid game artwork and orange brand accents pop. The UI is game-catalog-first: large hero banners for featured titles, horizontal carousels of game covers, and subscription-focused calls to action for EA Play. The tone is energetic, gaming-culture-aware, and franchise-proud.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#F4731F` | Brand orange, CTAs, active |
| `--color-primary-dark` | `#D95F0A` | Hover/active |
| `--color-primary-light` | `rgba(244,115,31,0.12)` | Orange tint backgrounds |
| `--color-bg-base` | `#060608` | App background |
| `--color-bg-nav` | `#101014` | Top navigation |
| `--color-bg-card` | `#131318` | Game cards |
| `--color-bg-elevated` | `#1E1E26` | Hover, modals |
| `--color-bg-panel` | `#0C0C10` | Sidebar, panels |
| `--color-border` | `#242430` | Panel borders |
| `--color-text-primary` | `#FFFFFF` | Titles, primary |
| `--color-text-secondary` | `#9494A8` | Meta, descriptions |
| `--color-text-muted` | `#505060` | Timestamps, placeholders |
| `--color-ea-play` | `#F4731F` | EA Play subscription |
| `--color-ea-sports` | `#00AEEF` | EA Sports cyan |
| `--color-new` | `#F4731F` | New release badge |
| `--color-free-trial` | `#22C55E` | Free trial label |
| `--color-rating-esrb` | `#FFFFFF` | ESRB rating badge |

## 3. Typography Rules
```css
--font-sans: 'Inter', 'EA Font', -apple-system, sans-serif;
--font-size-xs: 10px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 22px;
--font-size-xl: 36px;
--font-size-hero: 64px;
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
| Hero Title | 64px | 900 | 1.1 |
| Section Header | 22px | 700 | 1.3 |
| Game Card Title | 14px | 600 | 1.35 |
| Game Card Meta | 11px | 400 | 1.4 |
| Nav Item | 14px | 500 | 1 |
| Badge / Label | 10px | 700 | 1 |

## 4. Component Stylings
```css
/* Primary CTA Button */
.button-primary {
  background: #F4731F;
  color: #FFFFFF;
  border: none;
  border-radius: 4px;
  padding: 12px 28px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}
.button-primary:hover { background: #D95F0A; }

/* EA Play Subscribe Button */
.button-ea-play {
  background: #F4731F;
  color: #FFFFFF;
  border: none;
  border-radius: 4px;
  padding: 12px 24px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

/* Secondary Button */
.button-secondary {
  background: transparent;
  color: #FFFFFF;
  border: 2px solid rgba(255,255,255,0.3);
  border-radius: 4px;
  padding: 10px 24px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  transition: border-color 0.15s, background 0.15s;
}
.button-secondary:hover {
  border-color: rgba(255,255,255,0.6);
  background: rgba(255,255,255,0.05);
}

/* Game Card */
.game-card {
  position: relative;
  border-radius: 6px;
  overflow: hidden;
  cursor: pointer;
  flex-shrink: 0;
  transition: transform 0.18s, box-shadow 0.18s;
}
.game-card:hover {
  transform: scale(1.04);
  z-index: 2;
  box-shadow: 0 12px 36px rgba(0,0,0,0.65);
}
.game-card__cover {
  width: 100%;
  display: block;
  aspect-ratio: 3/4;
  object-fit: cover;
  background: #131318;
}
.game-card--wide .game-card__cover { aspect-ratio: 16/9; }
.game-card__overlay {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  background: linear-gradient(to top, rgba(6,6,8,0.95), transparent);
  padding: 30px 10px 10px;
  opacity: 0;
  transition: opacity 0.2s;
}
.game-card:hover .game-card__overlay { opacity: 1; }
.game-card__title {
  font-size: 13px;
  font-weight: 600;
  color: #FFFFFF;
  margin-bottom: 2px;
}
.game-card__meta { font-size: 10px; color: #9494A8; }

/* Included in EA Play Badge */
.badge-ea-play {
  position: absolute;
  top: 8px; left: 8px;
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 3px 8px;
  border-radius: 3px;
  background: #F4731F;
  font-size: 9px;
  font-weight: 700;
  color: #FFFFFF;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

/* ESRB Rating Badge */
.badge-esrb {
  display: inline-block;
  width: 28px; height: 28px;
  border: 2px solid #FFFFFF;
  border-radius: 3px;
  font-size: 9px;
  font-weight: 900;
  color: #FFFFFF;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

/* Nav Bar */
.nav-bar {
  position: fixed;
  top: 0; left: 0; right: 0;
  height: 60px;
  background: #101014;
  border-bottom: 1px solid #242430;
  display: flex;
  align-items: center;
  padding: 0 40px;
  gap: 28px;
  z-index: 100;
}
.nav-logo { height: 32px; flex-shrink: 0; }
.nav-link {
  font-size: 14px;
  font-weight: 500;
  color: #9494A8;
  text-decoration: none;
  transition: color 0.1s;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}
.nav-link:hover { color: #FFFFFF; }
.nav-link--active { color: #F4731F; }

/* EA Play Card */
.ea-play-card {
  background: linear-gradient(135deg, #1E1218, #0E0A14);
  border: 1px solid #3A2030;
  border-radius: 10px;
  padding: 24px;
  position: relative;
  overflow: hidden;
}
.ea-play-card::before {
  content: '';
  position: absolute;
  top: -40px; right: -40px;
  width: 180px; height: 180px;
  border-radius: 50%;
  background: rgba(244,115,31,0.08);
}
.ea-play-logo { font-size: 20px; font-weight: 900; color: #F4731F; margin-bottom: 8px; }
.ea-play-price { font-size: 32px; font-weight: 900; color: #FFFFFF; }
.ea-play-period { font-size: 14px; color: #9494A8; margin-bottom: 16px; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Badge gaps |
| `--spacing-sm` | `8px` | Card meta |
| `--spacing-md` | `16px` | Row gaps |
| `--spacing-lg` | `24px` | Section spacing |
| `--spacing-xl` | `48px` | Page gutter |
| `--radius-sm` | `3px` | Badges |
| `--radius-md` | `6px` | Game cards |
| `--radius-lg` | `10px` | Feature cards |

## 6. Depth & Elevation
```css
.shadow-card-hover { box-shadow: 0 12px 36px rgba(0,0,0,0.65); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.9); }
```

## 7. Do's and Don'ts
**Do:**
- Game cards are 3:4 (tall poster) for catalog; 16:9 for featured/hero rows
- "EA Play Included" badge appears top-left of the card in orange
- Nav links use uppercase text with letter-spacing — it's part of EA's gaming-culture voice
- ESRB rating badge is a small white-bordered square with the rating letter

**Don't:**
- Don't use a light background — EA's digital platform is entirely dark
- Don't use orange for error or warning states — it's the primary brand/positive color
- Don't skip the uppercase text-transform on buttons — it's part of EA's design language

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | 2-column game grid; hero full-width |
| Tablet | 768px | 3-column carousels |
| Desktop | 1024px | 4–5 column carousels |
| Wide | 1440px | 5–6 columns; wider hero |

## 9. Agent Prompt Guide
```
You are designing for EA (Electronic Arts) — global gaming publisher.
Use a near-black background (#060608) with card surfaces at #131318 and navigation at #101014.
Brand orange (#F4731F) is the primary CTA color — primary buttons, active nav links, EA Play badge, EA Play subscription highlights.
Game cards are 3:4 portrait covers with an "EA Play" orange badge (top-left) for included titles; they scale 1.04× on hover with heavy shadow.
Nav links and buttons use uppercase text with slight letter-spacing — EA's gaming-culture tone.
Hero sections use full-bleed game artwork with a bottom gradient overlay and large white title text.
ESRB badges are small white-bordered squares with rating letters (E, T, M, etc.).
Tone is bold-gaming, franchise-proud, dark-energetic, subscription-focused, and game-catalog-first.
```
