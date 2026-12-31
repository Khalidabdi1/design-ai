# Lululemon Design System
> Premium activewear brand with a clean, elevated aesthetic — white surfaces, dark brand, and product-and-community-first UI.

---

## 1. Visual Theme & Atmosphere
Lululemon is a premium athletic apparel brand known for yoga pants, running gear, and lifestyle activewear. The digital experience reflects the brand's elevated, community-driven identity: clean white surfaces, editorial-quality lifestyle photography, and a confident dark brand. The UI is minimal and product-first — large product images, editorial hero banners with models in motion, and community-focused storytelling. The brand avoids aggressive sales messaging, instead leaning into an aspirational, wellness-lifestyle tone. The tone is premium-activewear, wellness-community, clean-elevated, and aspirational.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#1D1D1B` | Brand dark, primary text, CTAs |
| `--color-secondary` | `#FFFFFF` | White surfaces, reversed text |
| `--color-accent` | `#CC0000` | Red for sale, alerts |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F7F7F7` | Product card backgrounds |
| `--color-bg-dark` | `#1D1D1B` | Dark hero sections, footer |
| `--color-border` | `#E8E8E8` | Product and input borders |
| `--color-text-primary` | `#1D1D1B` | Headings, prices |
| `--color-text-secondary` | `#767676` | Product color count, meta |
| `--color-text-muted` | `#B8B8B8` | Disabled, out of stock |
| `--color-sale` | `#CC0000` | Sale price |
| `--color-bestseller` | `#1D1D1B` | Bestseller badge text |
| `--color-new` | `#1D1D1B` | New arrival badge |
| `--color-community` | `#4A90D9` | Community / event blue |
| `--color-success` | `#2D7A4A` | Added to bag confirmation |
| `--color-wishlist-active` | `#CC0000` | Favorited heart |

## 3. Typography Rules
```css
--font-sans: 'Calibre', 'Helvetica Neue', Arial, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 13px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 22px;
--font-size-xl: 36px;
--font-size-hero: 60px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-bold: 700;
--font-weight-black: 900;
--line-height-tight: 1.2;
--line-height-base: 1.5;
--letter-spacing-tight: -0.01em;
--letter-spacing-wide: 0.1em;
```
| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Hero Title | 60px | 900 | Tight letter spacing |
| Section Header | 22px | 700 | Dark |
| Product Name | 14px | 400 | Regular weight (editorial) |
| Product Color | 13px | 400 | Muted gray |
| Price | 14px | 700 | Bold |
| Nav Item | 13px | 400 | Uppercase, wide spacing |

## 4. Component Stylings
```css
/* Add to Bag Button */
.button-add-to-bag {
  background: #1D1D1B;
  color: #FFFFFF;
  border: none;
  border-radius: 100px;
  padding: 14px 28px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  width: 100%;
  letter-spacing: 0.04em;
  transition: background 0.15s;
}
.button-add-to-bag:hover { background: #333331; }

/* Secondary / Outlined */
.button-secondary {
  background: #FFFFFF;
  color: #1D1D1B;
  border: 2px solid #1D1D1B;
  border-radius: 100px;
  padding: 12px 28px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  width: 100%;
  letter-spacing: 0.04em;
  transition: background 0.1s, color 0.1s;
}
.button-secondary:hover { background: #1D1D1B; color: #FFFFFF; }

/* Product Card */
.product-card {
  position: relative;
  cursor: pointer;
}
.product-card__image-wrap {
  position: relative;
  overflow: hidden;
  background: #F7F7F7;
  border-radius: 8px;
  aspect-ratio: 3/4;
}
.product-card__image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.4s;
}
.product-card:hover .product-card__image { transform: scale(1.04); }
.product-card__badge {
  position: absolute;
  top: 10px; left: 10px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #1D1D1B;
  background: #FFFFFF;
  padding: 3px 8px;
  border-radius: 100px;
}
.product-card__badge--sale { background: #CC0000; color: #FFFFFF; }
.product-card__wishlist {
  position: absolute;
  top: 10px; right: 10px;
  width: 36px; height: 36px;
  border-radius: 50%;
  background: rgba(255,255,255,0.85);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  border: none;
}
.wishlist-icon { color: #1D1D1B; width: 18px; height: 18px; }
.wishlist-icon--active { color: #CC0000; fill: #CC0000; }
.product-card__body { padding: 10px 2px; }
.product-card__name {
  font-size: 14px;
  font-weight: 400;
  color: #1D1D1B;
  margin-bottom: 3px;
  line-height: 1.4;
}
.product-card__colors { font-size: 12px; color: #767676; margin-bottom: 5px; }
.product-card__price {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  font-weight: 700;
  color: #1D1D1B;
}
.product-card__price-sale { color: #CC0000; }
.product-card__price-original { color: #767676; text-decoration: line-through; font-weight: 400; }

/* Color Swatch */
.color-swatches {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
  margin: 8px 0;
}
.color-swatch {
  width: 24px; height: 24px;
  border-radius: 50%;
  border: 1px solid #E8E8E8;
  cursor: pointer;
  transition: outline 0.1s;
}
.color-swatch--selected { outline: 2px solid #1D1D1B; outline-offset: 2px; }

/* Size Selector */
.size-row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 8px 0;
}
.size-btn {
  min-width: 48px;
  height: 44px;
  padding: 0 10px;
  border: 1px solid #E8E8E8;
  background: #FFFFFF;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  border-radius: 4px;
  transition: border-color 0.1s, background 0.1s;
}
.size-btn:hover { border-color: #1D1D1B; }
.size-btn--selected { border: 2px solid #1D1D1B; font-weight: 700; }
.size-btn--unavailable { color: #B8B8B8; cursor: not-allowed; }

/* Nav */
.nav-bar {
  position: sticky;
  top: 0;
  background: #FFFFFF;
  border-bottom: 1px solid #E8E8E8;
  height: 60px;
  display: flex;
  align-items: center;
  padding: 0 32px;
  gap: 28px;
  z-index: 100;
}
.nav-logo { font-size: 18px; font-weight: 900; color: #1D1D1B; letter-spacing: -0.02em; }
.nav-link {
  font-size: 13px;
  font-weight: 400;
  color: #1D1D1B;
  text-decoration: none;
  text-transform: uppercase;
  letter-spacing: 0.1em;
}
.nav-link:hover { text-decoration: underline; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Swatch gaps |
| `--spacing-sm` | `8px` | Product meta |
| `--spacing-md` | `16px` | Card padding |
| `--spacing-lg` | `24px` | Section gaps |
| `--spacing-xl` | `48px` | Page gutter |
| `--radius-pill` | `100px` | Buttons |
| `--radius-card` | `8px` | Product image wrap |
| `--radius-sm` | `4px` | Size buttons |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: none; } /* Lululemon is flat */
.shadow-hover { box-shadow: 0 4px 16px rgba(0,0,0,0.06); }
.shadow-modal { box-shadow: 0 12px 36px rgba(0,0,0,0.1); }
```

## 7. Do's and Don'ts
**Do:**
- Buttons are pill-shaped (100px border-radius) — a key brand shape distinction from competitors
- Product card images scale 1.04× on hover, never abruptly cut off
- Nav links are uppercase with 0.1em letter-spacing — editorial and refined
- Color swatches are small circles (24px) with a 2px outline ring on selection

**Don't:**
- Don't use aggressive sales language or urgent countdown timers — Lululemon avoids that tone
- Don't use sharp square buttons — pill shapes are non-negotiable for the brand
- Don't apply the red accent to anything other than sale prices and wishlist active state

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | 2-column product grid |
| Tablet | 768px | 3-column product grid |
| Desktop | 1024px | 4-column product grid |
| Wide | 1440px | 4–5 columns; wider hero text |

## 9. Agent Prompt Guide
```
You are designing for Lululemon — premium activewear brand.
Use a white background (#FFFFFF) with light gray product card backgrounds (#F7F7F7).
Dark near-black (#1D1D1B) is the primary brand color — pill-shaped buttons (100px radius), headings, and nav links.
Nav links are uppercase with 0.1em letter-spacing; this editorial voice is key to the brand.
Product cards (3:4 portrait) have an 8px rounded image container; images scale 1.04× on hover.
Badges (New, Bestseller) are small white pill chips with dark text; sale badges use red (#CC0000).
Color swatches are 24px circles with a 2px outline ring on selection.
Size buttons are 44px rounded rectangles (not pills); selected = double-width dark border.
Sale price: red text; original price: gray strikethrough.
Tone is premium-activewear, wellness-elevated, editorial-clean, aspirational-community, and product-first.
```
