# Adidas Design System
> Global sportswear brand with a clean, bold aesthetic — white surfaces, black brand, three-stripe identity, and performance-first UI.

---

## 1. Visual Theme & Atmosphere
Adidas is one of the world's most recognized sportswear brands, home to iconic footwear, athletic apparel, and collaborations with athletes and designers worldwide. The digital experience mirrors the brand's design philosophy: clean, minimal, and confident — white backgrounds, stark black typography, and the unmistakable three-stripe motif as a visual anchor. Product photography dominates; the UI steps back to let shoes and apparel speak. Hover states reveal full-bleed product imagery. The tone is performance-confident, street-culture-aware, and design-forward.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#000000` | Brand black, primary text, CTAs |
| `--color-secondary` | `#FFFFFF` | White surfaces, reversed text |
| `--color-accent` | `#E8FE00` | Adidas Originals neon yellow accent |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F5F5F5` | Alternate card backgrounds |
| `--color-bg-dark` | `#000000` | Dark hero sections |
| `--color-border` | `#E8E8E8` | Product card borders |
| `--color-border-strong` | `#C8C8C8` | Input borders, dividers |
| `--color-text-primary` | `#000000` | Headings, prices, labels |
| `--color-text-secondary` | `#767677` | Descriptions, secondary info |
| `--color-text-muted` | `#B4B4B5` | Disabled, placeholder |
| `--color-sale` | `#E03A3A` | Sale price, discount badge |
| `--color-new` | `#000000` | "New" badge (black on white) |
| `--color-members` | `#E8FE00` | adiClub members badge |
| `--color-success` | `#00AA55` | In stock, success |
| `--color-out-of-stock` | `#767677` | Out of stock |

## 3. Typography Rules
```css
--font-sans: 'AdihausDIN', 'Helvetica Neue', Arial, sans-serif;
--font-size-xs: 10px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 22px;
--font-size-xl: 36px;
--font-size-hero: 72px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-bold: 700;
--font-weight-black: 900;
--line-height-tight: 1.1;
--line-height-base: 1.5;
--letter-spacing-tight: -0.02em;
--letter-spacing-wide: 0.08em;
```
| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Hero Title | 72px | 900 | Tight letter spacing |
| Product Name | 15px | 700 | Uppercase |
| Product Category | 13px | 400 | Uppercase, muted |
| Price | 15px | 700 | Bold black |
| Nav Item | 13px | 700 | Uppercase |
| Filter Label | 12px | 700 | Uppercase |

## 4. Component Stylings
```css
/* Add to Cart Button */
.button-add-to-cart {
  background: #000000;
  color: #FFFFFF;
  border: none;
  border-radius: 0;
  padding: 14px 28px;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
  width: 100%;
  transition: background 0.15s;
}
.button-add-to-cart:hover { background: #222222; }

/* Secondary Button */
.button-secondary {
  background: #FFFFFF;
  color: #000000;
  border: 2px solid #000000;
  border-radius: 0;
  padding: 12px 28px;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
  width: 100%;
  transition: background 0.1s, color 0.1s;
}
.button-secondary:hover { background: #000000; color: #FFFFFF; }

/* Product Card */
.product-card {
  position: relative;
  cursor: pointer;
  flex-shrink: 0;
}
.product-card__image-wrap {
  position: relative;
  overflow: hidden;
  background: #F5F5F5;
  aspect-ratio: 3/4;
}
.product-card__image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: opacity 0.2s;
}
.product-card__image-alt {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0;
  transition: opacity 0.2s;
}
.product-card:hover .product-card__image { opacity: 0; }
.product-card:hover .product-card__image-alt { opacity: 1; }
.product-card__body { padding: 10px 0; }
.product-card__category {
  font-size: 12px;
  font-weight: 400;
  color: #767677;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 2px;
}
.product-card__name {
  font-size: 14px;
  font-weight: 700;
  color: #000000;
  text-transform: uppercase;
  margin-bottom: 4px;
}
.product-card__colors { font-size: 12px; color: #767677; margin-bottom: 6px; }
.product-card__price {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  font-weight: 700;
  color: #000000;
}
.product-card__price-sale { color: #E03A3A; }
.product-card__price-original {
  color: #767677;
  text-decoration: line-through;
  font-weight: 400;
}

/* Badge */
.product-badge {
  position: absolute;
  top: 10px; left: 10px;
  display: inline-block;
  padding: 3px 8px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  z-index: 1;
}
.product-badge--new { background: #000000; color: #FFFFFF; }
.product-badge--sale { background: #E03A3A; color: #FFFFFF; }
.product-badge--members { background: #E8FE00; color: #000000; }
.product-badge--bestseller { background: #FFFFFF; color: #000000; border: 1px solid #C8C8C8; }

/* Nav */
.nav-bar {
  position: sticky;
  top: 0;
  background: #FFFFFF;
  border-bottom: 1px solid #E8E8E8;
  height: 56px;
  display: flex;
  align-items: center;
  padding: 0 24px;
  gap: 28px;
  z-index: 100;
}
.nav-logo { font-size: 22px; font-weight: 900; color: #000000; letter-spacing: -0.04em; }
.nav-link {
  font-size: 13px;
  font-weight: 700;
  color: #000000;
  text-decoration: none;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  transition: color 0.1s;
}
.nav-link:hover { color: #767677; }

/* Size Selector */
.size-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(56px, 1fr));
  gap: 8px;
  margin: 12px 0;
}
.size-btn {
  height: 44px;
  border: 1px solid #C8C8C8;
  background: #FFFFFF;
  font-size: 13px;
  font-weight: 700;
  cursor: pointer;
  transition: border-color 0.1s;
}
.size-btn:hover { border-color: #000000; }
.size-btn--selected { border: 2px solid #000000; background: #000000; color: #FFFFFF; }
.size-btn--unavailable {
  color: #B4B4B5;
  cursor: not-allowed;
  text-decoration: line-through;
}
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Badge gaps |
| `--spacing-sm` | `8px` | Product meta |
| `--spacing-md` | `16px` | Card padding |
| `--spacing-lg` | `24px` | Section gaps |
| `--spacing-xl` | `48px` | Page gutter |
| `--radius` | `0px` | Adidas uses zero border-radius |
| `--max-width` | `1440px` | Page max width |

## 6. Depth & Elevation
```css
/* Adidas uses no shadows — flat design philosophy */
.shadow-none { box-shadow: none; }
.overlay-dark { background: rgba(0,0,0,0.4); }
```

## 7. Do's and Don'ts
**Do:**
- Use zero border-radius on all buttons, cards, and inputs — Adidas's design is sharp, not rounded
- Product card image swaps on hover to show alternate colorway — a core UX pattern
- Nav links and buttons are uppercase with 0.08em letter-spacing
- Sale price uses red (#E03A3A) alongside a gray strikethrough original price

**Don't:**
- Don't use rounded corners anywhere — the aesthetic is sharp and geometric
- Don't apply shadows — Adidas uses flat design with borders, not elevation
- Don't use the neon yellow (#E8FE00) on light backgrounds unless it's a "Members" badge — it's reserved for Originals/special contexts

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | 2-column product grid |
| Tablet | 768px | 3-column product grid |
| Desktop | 1024px | 4-column product grid |
| Wide | 1440px | 4–5 columns; wider hero text |

## 9. Agent Prompt Guide
```
You are designing for Adidas — global sportswear brand.
Use a white background (#FFFFFF) with black (#000000) as the primary brand color.
Zero border-radius everywhere — buttons, inputs, cards are all sharp right angles.
Nav links and buttons are uppercase with 0.08em letter-spacing; this is Adidas's typographic voice.
Product cards (3:4 portrait) swap to an alternate image on hover; category is 12px uppercase gray, name is 14px uppercase bold black.
Badges: black (New), red (Sale), neon yellow (Members), white-border (Bestseller).
Size selector grid: square buttons (44px), black border on hover, black fill with white text when selected.
Sale price: red text alongside gray strikethrough original price.
No shadows anywhere — flat borders only.
Tone is sportswear-minimal, brand-confident, sharp-geometric, performance-bold, and street-culture-forward.
```
