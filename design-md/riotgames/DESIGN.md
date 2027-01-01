# Riot Games Design System
> Competitive gaming publisher with a bold, dark aesthetic — near-black surfaces, vivid red brand, and franchise-identity-first UI.

---

## 1. Visual Theme & Atmosphere
Riot Games is the publisher behind League of Legends, Valorant, Teamfight Tactics, Legends of Runeterra, and more. The digital presence — riotgames.com, game launchers, and esports sites — is bold and cinematic with near-black dark backgrounds, a signature red brand, and dramatic game artwork. Each franchise (LoL, Valorant, TFT) has its own visual identity layer within the Riot system — Valorant is clean/tactical with cyan accents, LoL is gold/fantasy, TFT is playful. The unifying Riot brand uses red on black with confident uppercase typography. The tone is competitive-gaming, esports-culture, cinematic, and franchise-proud.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#D13639` | Riot brand red, CTAs, active |
| `--color-primary-dark` | `#B02E31` | Hover/active red |
| `--color-primary-light` | `rgba(209,54,57,0.12)` | Red tint |
| `--color-bg-base` | `#060608` | App background |
| `--color-bg-surface` | `#0F0F14` | Card surfaces |
| `--color-bg-elevated` | `#1A1A22` | Hover, modals |
| `--color-bg-nav` | `#060608` | Top navigation |
| `--color-border` | `#1E1E28` | Panel borders |
| `--color-text-primary` | `#FFFFFF` | Titles, primary |
| `--color-text-secondary` | `#9A9AB0` | Meta, descriptions |
| `--color-text-muted` | `#505068` | Timestamps, placeholders |
| `--color-valorant-cyan` | `#FF4655` | Valorant red accent |
| `--color-valorant-teal` | `#00D4AA` | Valorant teal |
| `--color-lol-gold` | `#C89B3C` | League of Legends gold |
| `--color-esports-gold` | `#C89B3C` | Esports trophy/win |
| `--color-new` | `#D13639` | New content badge |
| `--color-live` | `#FF2D2D` | Live match indicator |

## 3. Typography Rules
```css
--font-sans: 'Tungsten', 'Arial Black', sans-serif;
--font-body: 'Noto Sans', 'Helvetica Neue', sans-serif;
--font-size-xs: 10px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 22px;
--font-size-xl: 40px;
--font-size-hero: 80px;
--font-weight-regular: 400;
--font-weight-bold: 700;
--font-weight-black: 900;
--line-height-tight: 1.05;
--line-height-base: 1.5;
--letter-spacing-wide: 0.1em;
```
| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Hero Title | 80px | 900 | Uppercase, tight |
| Section Header | 40px | 900 | Uppercase |
| Game Card Title | 18px | 700 | Uppercase |
| Body Copy | 14px | 400 | Body font |
| Nav Item | 14px | 700 | Uppercase, wide |
| Badge | 11px | 700 | Uppercase |

## 4. Component Stylings
```css
/* Play Now Button */
.button-play {
  background: #D13639;
  color: #FFFFFF;
  border: none;
  border-radius: 2px;
  padding: 14px 32px;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  cursor: pointer;
  transition: background 0.15s;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}
.button-play:hover { background: #B02E31; }

/* Outlined Button */
.button-outline {
  background: transparent;
  color: #FFFFFF;
  border: 2px solid rgba(255,255,255,0.4);
  border-radius: 2px;
  padding: 12px 30px;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  cursor: pointer;
  transition: border-color 0.15s;
}
.button-outline:hover { border-color: #FFFFFF; }

/* Game Card */
.game-card {
  position: relative;
  border-radius: 4px;
  overflow: hidden;
  cursor: pointer;
  flex-shrink: 0;
  transition: transform 0.2s;
}
.game-card:hover { transform: scale(1.03); }
.game-card__image {
  width: 100%;
  display: block;
  aspect-ratio: 4/5;
  object-fit: cover;
  background: #0F0F14;
}
.game-card__overlay {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  background: linear-gradient(to top, rgba(6,6,8,0.95) 0%, transparent 70%);
  padding: 36px 16px 16px;
}
.game-card__title {
  font-size: 18px;
  font-weight: 700;
  color: #FFFFFF;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 4px;
}
.game-card__tagline { font-size: 12px; color: #9A9AB0; }
.game-card__badge {
  position: absolute;
  top: 12px; left: 12px;
  padding: 3px 10px;
  background: #D13639;
  font-size: 10px;
  font-weight: 700;
  color: #FFFFFF;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  border-radius: 2px;
}

/* Nav */
.nav-bar {
  position: fixed;
  top: 0; left: 0; right: 0;
  height: 64px;
  background: rgba(6,6,8,0.95);
  border-bottom: 1px solid #1E1E28;
  display: flex;
  align-items: center;
  padding: 0 40px;
  gap: 28px;
  z-index: 100;
  backdrop-filter: blur(10px);
}
.nav-logo {
  font-size: 22px;
  font-weight: 900;
  color: #D13639;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  flex-shrink: 0;
}
.nav-link {
  font-size: 13px;
  font-weight: 700;
  color: #9A9AB0;
  text-decoration: none;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  transition: color 0.1s;
}
.nav-link:hover { color: #FFFFFF; }
.nav-link--active { color: #D13639; }

/* Hero Section */
.hero-section {
  position: relative;
  height: 90vh;
  overflow: hidden;
  display: flex;
  align-items: flex-end;
}
.hero-bg {
  position: absolute;
  inset: 0;
  width: 100%; height: 100%;
  object-fit: cover;
}
.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(6,6,8,0.95) 0%, rgba(6,6,8,0.3) 60%, transparent 100%);
}
.hero-content {
  position: relative;
  padding: 0 80px 80px;
  max-width: 700px;
}
.hero-game-label {
  font-size: 12px;
  font-weight: 700;
  color: #D13639;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  margin-bottom: 12px;
}
.hero-title {
  font-size: 80px;
  font-weight: 900;
  color: #FFFFFF;
  text-transform: uppercase;
  line-height: 1.0;
  letter-spacing: -0.01em;
  margin-bottom: 20px;
}
.hero-actions { display: flex; gap: 14px; }

/* Live Badge */
.live-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  background: #FF2D2D;
  border-radius: 2px;
  font-size: 11px;
  font-weight: 700;
  color: #FFFFFF;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}
.live-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: #FFFFFF;
  animation: blink 1s ease-in-out infinite;
}
@keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0.3; } }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Badge gaps |
| `--spacing-sm` | `12px` | Card meta |
| `--spacing-md` | `20px` | Section padding |
| `--spacing-lg` | `40px` | Section gaps |
| `--spacing-xl` | `80px` | Hero gutter |
| `--radius-sm` | `2px` | Buttons, badges (very tight) |
| `--radius-md` | `4px` | Cards |

## 6. Depth & Elevation
```css
.shadow-card-hover { box-shadow: 0 12px 36px rgba(0,0,0,0.6); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.85); }
```

## 7. Do's and Don'ts
**Do:**
- Use very tight border-radius (2–4px) — Riot's aesthetic is sharp and tactical, not soft
- All nav links, badges, and headings use uppercase with letter-spacing
- Game cards show the title in the bottom overlay gradient — not below the card
- Live match badges pulse with a blinking dot

**Don't:**
- Don't use a light background — Riot's digital presence is fully dark/cinematic
- Don't use rounded pill buttons — they conflict with the tactical/sharp brand aesthetic
- Don't mix franchise color systems (LoL gold, Valorant cyan) with main Riot red unless designing for that franchise specifically

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | 1-column game list; hero image cropped |
| Tablet | 768px | 2-column game grid |
| Desktop | 1024px | 3–4 column grid; full hero |
| Wide | 1440px | Wide hero + 4 column grid |

## 9. Agent Prompt Guide
```
You are designing for Riot Games — competitive gaming publisher.
Use a near-black background (#060608) with card surfaces at #0F0F14.
Brand red (#D13639) is for primary CTAs, active nav links, badges, and the logo.
All buttons, nav items, and headings use uppercase with letter-spacing — this is the brand's typographic voice.
Buttons and badges use very tight border-radius (2px) — sharp and tactical.
Game cards (4:5 portrait) have bottom-gradient overlay with game title and tagline.
Hero sections: full-bleed game artwork, bottom gradient overlay, large (80px) uppercase title, game label (12px red uppercase) above it.
Live badges have a red background and a pulsing white dot.
Nav links are uppercase 13px with 0.08em letter-spacing; active = red.
Tone is competitive-gaming, esports-cinematic, franchise-bold, dark-tactical, and red-energized.
```
