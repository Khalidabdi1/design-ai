# Calm Design System
> Mental wellness platform with a serene, immersive aesthetic — gradient blues, nature-inspired surfaces, and mindfulness-first UI.

---

## 1. Visual Theme & Atmosphere
Calm is a leading mental wellness app focused on meditation, sleep, and relaxation. The design is intentionally tranquil — deep blue-to-indigo gradient backgrounds evoke calm water and night skies. Soft animated nature scenes play behind the UI. Typography is generous and unhurried; spacing is open and breathing. Every visual decision reinforces the product's core promise: slow down, be present. The tone is serene, warm, and deeply human.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-bg-gradient-start` | `#1A3A5C` | Background gradient top |
| `--color-bg-gradient-end` | `#0D1E3A` | Background gradient bottom |
| `--color-brand` | `#4FC3F7` | Sky blue, links, active |
| `--color-brand-warm` | `#FFB347` | Sunset orange, premium |
| `--color-surface` | `rgba(255,255,255,0.08)` | Card/pill glass surfaces |
| `--color-surface-hover` | `rgba(255,255,255,0.14)` | Hover state |
| `--color-border` | `rgba(255,255,255,0.12)` | Subtle borders |
| `--color-text-primary` | `#FFFFFF` | Titles, primary text |
| `--color-text-secondary` | `rgba(255,255,255,0.7)` | Subtitles, descriptions |
| `--color-text-muted` | `rgba(255,255,255,0.4)` | Placeholders, secondary meta |
| `--color-sleep` | `#7C83E8` | Sleep content accent |
| `--color-meditation` | `#4FC3F7` | Meditation accent |
| `--color-music` | `#A78BFA` | Music/soundscape accent |
| `--color-success` | `#86EFAC` | Streak achieved |
| `--color-premium` | `#FFB347` | Calm Premium badge |

## 3. Typography Rules
```css
--font-serif: 'Tiempos Headline', 'Georgia', serif;
--font-sans: 'DM Sans', -apple-system, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 13px;
--font-size-base: 15px;
--font-size-md: 18px;
--font-size-lg: 24px;
--font-size-xl: 32px;
--font-size-hero: 44px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.2;
--line-height-base: 1.5;
--line-height-body: 1.75;
```
| Element | Size | Weight | Font | Line Height |
|---------|------|--------|------|-------------|
| Hero Title | 44px | 400 | Serif | 1.1 |
| Section Header | 24px | 400 | Serif | 1.25 |
| Card Title | 18px | 600 | Sans | 1.3 |
| Body | 15px | 400 | Sans | 1.75 |
| Duration / Meta | 13px | 400 | Sans | 1.4 |
| Badge | 11px | 600 | Sans | 1 |

## 4. Component Stylings
```css
/* CTA Button */
.button-primary {
  background: rgba(255,255,255,0.15);
  color: #FFFFFF;
  border: 1px solid rgba(255,255,255,0.3);
  border-radius: 100px;
  padding: 14px 32px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  backdrop-filter: blur(10px);
  transition: background 0.2s;
}
.button-primary:hover { background: rgba(255,255,255,0.25); }

/* Premium CTA */
.button-premium {
  background: linear-gradient(135deg, #FFB347, #FF8C42);
  color: #FFFFFF;
  border: none;
  border-radius: 100px;
  padding: 14px 32px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  transition: opacity 0.15s;
}
.button-premium:hover { opacity: 0.9; }

/* Content Card */
.content-card {
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(255,255,255,0.12);
  border-radius: 16px;
  overflow: hidden;
  cursor: pointer;
  backdrop-filter: blur(10px);
  transition: background 0.2s, transform 0.2s;
}
.content-card:hover {
  background: rgba(255,255,255,0.14);
  transform: translateY(-2px);
}
.content-card__thumbnail {
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  display: block;
}
.content-card__body { padding: 14px; }
.content-card__label {
  font-size: 11px;
  font-weight: 600;
  color: #4FC3F7;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: 4px;
}
.content-card__title {
  font-size: 15px;
  font-weight: 600;
  color: #FFFFFF;
  margin-bottom: 4px;
}
.content-card__duration { font-size: 12px; color: rgba(255,255,255,0.6); }

/* Breathe Circle */
.breathe-circle {
  width: 180px;
  height: 180px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(79,195,247,0.3), rgba(28,163,210,0.1));
  border: 2px solid rgba(79,195,247,0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  animation: breathe 4s ease-in-out infinite;
  cursor: pointer;
}
.breathe-label {
  font-size: 18px;
  font-weight: 400;
  font-family: var(--font-serif);
  color: #FFFFFF;
  letter-spacing: 0.03em;
}
@keyframes breathe {
  0%, 100% { transform: scale(1); opacity: 0.8; }
  50% { transform: scale(1.15); opacity: 1; }
}

/* Streak Badge */
.streak-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 14px;
  background: rgba(134,239,172,0.15);
  border: 1px solid rgba(134,239,172,0.3);
  border-radius: 100px;
  font-size: 13px;
  font-weight: 600;
  color: #86EFAC;
}

/* Category Pill */
.category-pill {
  display: inline-flex;
  align-items: center;
  padding: 7px 16px;
  border-radius: 100px;
  border: 1px solid rgba(255,255,255,0.2);
  background: rgba(255,255,255,0.08);
  font-size: 13px;
  font-weight: 500;
  color: rgba(255,255,255,0.8);
  cursor: pointer;
  transition: background 0.15s, border-color 0.15s;
}
.category-pill:hover { background: rgba(255,255,255,0.14); }
.category-pill--active {
  background: rgba(79,195,247,0.2);
  border-color: rgba(79,195,247,0.5);
  color: #4FC3F7;
}

/* Player Bar */
.player-bar {
  background: rgba(10,25,55,0.9);
  border-top: 1px solid rgba(255,255,255,0.1);
  padding: 12px 24px;
  display: flex;
  align-items: center;
  gap: 20px;
  backdrop-filter: blur(20px);
}
.player-title { font-size: 14px; font-weight: 600; color: #FFFFFF; }
.player-subtitle { font-size: 12px; color: rgba(255,255,255,0.6); }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Label gaps |
| `--spacing-sm` | `8px` | Card meta spacing |
| `--spacing-md` | `16px` | Card padding |
| `--spacing-lg` | `28px` | Section gaps |
| `--spacing-xl` | `48px` | Page breathing room |
| `--radius-sm` | `8px` | Small elements |
| `--radius-md` | `16px` | Cards |
| `--radius-pill` | `100px` | Buttons, pills |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 4px 20px rgba(0,0,0,0.3); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.6); }
/* Primary depth comes from blur() on glass surfaces, not hard shadows */
```

## 7. Do's and Don'ts
**Do:**
- Use glassmorphism for cards: `rgba(255,255,255,0.08)` background with `backdrop-filter: blur(10px)`
- Buttons are pill-shaped (border-radius: 100px) — rounded forms feel calmer than sharp rectangles
- Serif headlines contrast with sans-serif body text for a premium editorial feel
- Animation should be slow and breathing (3–5s duration)

**Don't:**
- Don't use hard white backgrounds — the entire experience is a layered gradient dark canvas
- Don't use bright, high-saturation colors as primary accents; keep everything soft and muted
- Don't rush transitions — Calm's UX is intentionally slow and deliberate

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single column; bottom nav bar |
| Tablet | 768px | 2-column grid; side nav |
| Desktop | 1024px | 3-column grid + sidebar |
| Wide | 1440px | Full layout with ambient scenes |

## 9. Agent Prompt Guide
```
You are designing for Calm — mental wellness platform.
Use a deep blue-to-indigo gradient background (#1A3A5C → #0D1E3A) with glassmorphic card surfaces (rgba(255,255,255,0.08), backdrop-filter blur(10px)).
Sky blue (#4FC3F7) is the brand accent — links, active state, meditation category label.
Buttons are pill-shaped with a glass border on dark background; premium actions use a warm orange gradient (#FFB347 → #FF8C42).
Serif font (Tiempos Headline / Georgia) for display titles; sans-serif (DM Sans) for body.
Breathing animations are slow (4–5s) and subtle — scale 1→1.15.
Streak badges are pale green; sleep content uses lavender (#7C83E8); music uses purple (#A78BFA).
Tone is serene, mindful, unhurried, glassmorphic-dark, and human-warm.
```
