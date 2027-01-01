# BMW Design System
> Luxury automotive brand with a clean, premium aesthetic — white surfaces, signature blue brand, and vehicle-showcase-first UI.

---

## 1. Visual Theme & Atmosphere
BMW (Bayerische Motoren Werke) is a global luxury automotive brand known for premium vehicles, motorcycles, and the "Sheer Driving Pleasure" philosophy. The digital experience mirrors the brand's engineering precision and design excellence: clean white backgrounds, confident navy/blue brand accents, and large-format vehicle photography. The UI is editorial and restrained — maximum whitespace, minimal chrome, and the vehicle as the hero. Configurator tools let customers personalize vehicles in real-time. The tone is precision-engineered, premium-aspirational, and understated-confident.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#1C69D4` | BMW brand blue, CTAs, links |
| `--color-primary-dark` | `#1555B0` | Hover/active |
| `--color-primary-light` | `#E8F0FD` | Blue tint backgrounds |
| `--color-brand-navy` | `#1B244A` | Deep navy for dark sections |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F2F2F2` | Light gray sections |
| `--color-bg-dark` | `#1B244A` | Dark hero and footer |
| `--color-border` | `#E6E6E6` | Default borders |
| `--color-border-strong` | `#C8C8C8` | Input and divider |
| `--color-text-primary` | `#1A1A1A` | Headings, body |
| `--color-text-secondary` | `#6B6B6B` | Specs, labels |
| `--color-text-muted` | `#9A9A9A` | Disabled, secondary |
| `--color-text-on-dark` | `#FFFFFF` | Text on dark/navy |
| `--color-vehicle-m` | `#DC143C` | M Sport red accent |
| `--color-electric` | `#00B4E6` | BMW i electric blue |
| `--color-success` | `#00875A` | In stock, confirmed |
| `--color-price` | `#1A1A1A` | Vehicle price |

## 3. Typography Rules
```css
--font-sans: 'BMW Type Next', 'Helvetica Neue', Arial, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 13px;
--font-size-base: 15px;
--font-size-md: 17px;
--font-size-lg: 24px;
--font-size-xl: 40px;
--font-size-hero: 64px;
--font-weight-light: 300;
--font-weight-regular: 400;
--font-weight-bold: 700;
--line-height-tight: 1.2;
--line-height-base: 1.5;
--line-height-heading: 1.15;
```
| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Hero Title | 64px | 300 | Light weight — editorial |
| Section Title | 40px | 300 | Light weight |
| Vehicle Name | 24px | 700 | Bold |
| Body Copy | 15px | 400 | Regular |
| Spec Label | 12px | 400 | Muted |
| Price | 20px | 700 | Bold |

## 4. Component Stylings
```css
/* Configure Button */
.button-configure {
  background: #1C69D4;
  color: #FFFFFF;
  border: none;
  border-radius: 0;
  padding: 14px 32px;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 0.04em;
  cursor: pointer;
  transition: background 0.15s;
}
.button-configure:hover { background: #1555B0; }

/* Ghost Button */
.button-ghost {
  background: transparent;
  color: #1A1A1A;
  border: 1px solid #1A1A1A;
  border-radius: 0;
  padding: 12px 30px;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.04em;
  cursor: pointer;
  transition: background 0.1s, color 0.1s;
}
.button-ghost:hover { background: #1A1A1A; color: #FFFFFF; }

/* Ghost Button on Dark */
.button-ghost-light {
  background: transparent;
  color: #FFFFFF;
  border: 1px solid rgba(255,255,255,0.5);
  border-radius: 0;
  padding: 12px 30px;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.04em;
  cursor: pointer;
  transition: border-color 0.1s;
}
.button-ghost-light:hover { border-color: #FFFFFF; }

/* Vehicle Card */
.vehicle-card {
  background: #FFFFFF;
  cursor: pointer;
  flex-shrink: 0;
  transition: box-shadow 0.2s;
}
.vehicle-card:hover { box-shadow: 0 8px 32px rgba(0,0,0,0.1); }
.vehicle-card__image {
  width: 100%;
  aspect-ratio: 16/9;
  object-fit: cover;
  display: block;
  background: #F2F2F2;
}
.vehicle-card__body { padding: 16px 0; }
.vehicle-card__category {
  font-size: 12px;
  font-weight: 400;
  color: #6B6B6B;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: 4px;
}
.vehicle-card__name {
  font-size: 20px;
  font-weight: 700;
  color: #1A1A1A;
  margin-bottom: 4px;
}
.vehicle-card__tagline { font-size: 14px; color: #6B6B6B; margin-bottom: 12px; }
.vehicle-card__price {
  font-size: 16px;
  font-weight: 700;
  color: #1A1A1A;
}
.vehicle-card__price-from { font-size: 13px; color: #6B6B6B; font-weight: 400; }

/* Spec Item */
.spec-item {
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding: 14px 0;
  border-bottom: 1px solid #E6E6E6;
}
.spec-label { font-size: 12px; color: #6B6B6B; text-transform: uppercase; letter-spacing: 0.06em; }
.spec-value { font-size: 16px; font-weight: 700; color: #1A1A1A; }

/* Nav */
.nav-bar {
  position: sticky;
  top: 0;
  background: #FFFFFF;
  border-bottom: 1px solid #E6E6E6;
  height: 64px;
  display: flex;
  align-items: center;
  padding: 0 40px;
  gap: 32px;
  z-index: 100;
}
.nav-logo { font-size: 20px; font-weight: 900; color: #1A1A1A; flex-shrink: 0; }
.nav-link {
  font-size: 14px;
  font-weight: 400;
  color: #1A1A1A;
  text-decoration: none;
  transition: color 0.1s;
}
.nav-link:hover { color: #1C69D4; }
.nav-link--active { color: #1C69D4; font-weight: 700; }

/* M Sport Badge */
.badge-m {
  display: inline-block;
  padding: 3px 10px;
  background: #DC143C;
  color: #FFFFFF;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.06em;
  border-radius: 2px;
}

/* Electric Badge */
.badge-electric {
  display: inline-block;
  padding: 3px 10px;
  background: #00B4E6;
  color: #FFFFFF;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.06em;
  border-radius: 2px;
}

/* Color Swatch (Configurator) */
.color-swatch-grid {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}
.color-swatch {
  width: 32px; height: 32px;
  border-radius: 50%;
  border: 2px solid #E6E6E6;
  cursor: pointer;
  transition: outline 0.1s;
}
.color-swatch--selected { outline: 2px solid #1A1A1A; outline-offset: 3px; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Label gaps |
| `--spacing-sm` | `12px` | Spec rows |
| `--spacing-md` | `20px` | Card padding |
| `--spacing-lg` | `40px` | Section gaps |
| `--spacing-xl` | `80px` | Hero gutter |
| `--max-width` | `1440px` | Content max width |
| `--radius` | `0px` | BMW is sharp/zero-radius |

## 6. Depth & Elevation
```css
.shadow-card-hover { box-shadow: 0 8px 32px rgba(0,0,0,0.1); }
.shadow-modal { box-shadow: 0 12px 40px rgba(0,0,0,0.15); }
```

## 7. Do's and Don'ts
**Do:**
- Use light-weight (300) typography for large headings — it signals luxury and restraint
- Vehicle category is 12px uppercase muted — editorial hierarchy
- Buttons are zero border-radius and understated — confidence without flashiness
- M Sport = crimson red badge; BMW i Electric = cyan blue badge

**Don't:**
- Don't use rounded pill buttons — BMW's aesthetic is precise and architectural
- Don't crowd the layout — generous whitespace is intentional and brand-essential
- Don't use bold weight for hero headings — light/thin weight is the luxury signal

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column; vehicle cards stacked |
| Tablet | 768px | 2-column vehicle grid |
| Desktop | 1024px | 3-column grid; full configurator |
| Wide | 1440px | Wide hero + 3–4 column grid |

## 9. Agent Prompt Guide
```
You are designing for BMW — global luxury automotive brand.
Use a white background (#FFFFFF) with light gray sections (#F2F2F2) and deep navy dark sections (#1B244A).
BMW blue (#1C69D4) is the primary action color — configure buttons, active nav links, links.
Zero border-radius everywhere — buttons, inputs, badges are all sharp.
Hero headings use light weight (300) at 64px — luxury and restraint, not boldness.
Vehicle cards show 16:9 images, category (12px uppercase muted), vehicle name (20px bold), tagline, and "From $XX,XXX" price.
Spec items are label (12px uppercase gray) + value (16px bold dark) rows with bottom borders.
M Sport badge = crimson red; BMW i Electric badge = cyan blue.
Color swatches in the configurator are 32px circles with a 2px outline ring on selection.
Tone is luxury-precision, automotive-aspirational, restrained-whitespace, editorial-light-weight, and brand-confident.
```
