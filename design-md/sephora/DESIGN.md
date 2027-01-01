# Sephora Design System
> Global beauty retail brand with a clean, editorial aesthetic — white surfaces, signature black/gold brand, and product-discovery-first UI.

---

## 1. Visual Theme & Atmosphere
Sephora is the world's leading beauty retailer, offering makeup, skincare, fragrance, and haircare from thousands of brands. The digital experience is clean, editorial, and beauty-obsessed — white backgrounds, confident black branding with gold accents for premium tiers, and large product photography. The UI is discovery-rich: grid-based product browsing, beauty filters, shade swatches, community ratings, and editorial content. The Sephora Collection (private label) uses the black/white identity; the overall store experience layers brand diversity onto a clean white grid. The tone is beauty-expert, inclusive, trend-aware, and premium-approachable.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#000000` | Brand black, primary CTAs |
| `--color-secondary` | `#FFFFFF` | White surfaces |
| `--color-accent` | `#CC9900` | Gold — Sephora Collection, VIB Rouge |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F6F6F6` | Product grid background |
| `--color-border` | `#E8E8E8` | Product cards, inputs |
| `--color-text-primary` | `#1A1A1A` | Headings, product names |
| `--color-text-secondary` | `#737373` | Ratings, shade count |
| `--color-text-muted` | `#B0B0B0` | Disabled, placeholders |
| `--color-rating-star` | `#CC9900` | Star ratings gold |
| `--color-sale` | `#D4000E` | Sale price, discount |
| `--color-new` | `#000000` | "New" badge (black) |
| `--color-bestseller` | `#CC9900` | Bestseller badge gold |
| `--color-vib` | `#000000` | VIB program black |
| `--color-rouge` | `#CC0000` | VIB Rouge red tier |
| `--color-success` | `#00875A` | Added to basket, in stock |
| `--color-wishlist` | `#D4000E` | Saved/favorited heart |

## 3. Typography Rules
```css
--font-sans: 'Helvetica Neue', Arial, sans-serif;
--font-size-xs: 10px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 22px;
--font-size-xl: 36px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-bold: 700;
--line-height-tight: 1.2;
--line-height-base: 1.5;
```
| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Hero Title | 36px | 700 | Bold and confident |
| Brand Name | 12px | 700 | Uppercase above product name |
| Product Name | 14px | 400 | Regular — let the brand name dominate |
| Price | 14px | 700 | Bold |
| Rating Count | 12px | 400 | Muted |
| Shade Count | 12px | 400 | Muted |

## 4. Component Stylings
```css
/* Add to Basket Button */
.button-add-to-basket {
  background: #000000;
  color: #FFFFFF;
  border: none;
  border-radius: 0;
  padding: 14px 28px;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.04em;
  cursor: pointer;
  width: 100%;
  transition: background 0.15s;
}
.button-add-to-basket:hover { background: #2A2A2A; }

/* Secondary Button */
.button-secondary {
  background: #FFFFFF;
  color: #000000;
  border: 1px solid #000000;
  border-radius: 0;
  padding: 12px 28px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  width: 100%;
  transition: background 0.1s, color 0.1s;
}
.button-secondary:hover { background: #000000; color: #FFFFFF; }

/* Product Card */
.product-card {
  position: relative;
  background: #FFFFFF;
  cursor: pointer;
}
.product-card__image-wrap {
  position: relative;
  background: #F6F6F6;
  aspect-ratio: 1;
  overflow: hidden;
}
.product-card__image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  display: block;
  padding: 12px;
  box-sizing: border-box;
  transition: transform 0.3s;
}
.product-card:hover .product-card__image { transform: scale(1.06); }
.product-card__wishlist {
  position: absolute;
  top: 8px; right: 8px;
  width: 30px; height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  background: none;
  border: none;
}
.wishlist-icon { width: 20px; height: 20px; color: #B0B0B0; }
.wishlist-icon--saved { color: #D4000E; fill: #D4000E; }
.product-card__badge {
  position: absolute;
  top: 8px; left: 8px;
  padding: 2px 8px;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}
.badge--new { background: #000000; color: #FFFFFF; }
.badge--sale { background: #D4000E; color: #FFFFFF; }
.badge--bestseller { background: #CC9900; color: #FFFFFF; }
.product-card__body { padding: 10px 4px; }
.product-card__brand {
  font-size: 11px;
  font-weight: 700;
  color: #1A1A1A;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 2px;
}
.product-card__name {
  font-size: 13px;
  font-weight: 400;
  color: #1A1A1A;
  line-height: 1.4;
  margin-bottom: 4px;
}
.product-card__rating {
  display: flex;
  align-items: center;
  gap: 5px;
  margin-bottom: 4px;
}
.stars { display: flex; gap: 2px; }
.star { width: 12px; height: 12px; color: #CC9900; fill: #CC9900; }
.rating-count { font-size: 11px; color: #737373; }
.product-card__shades { font-size: 11px; color: #737373; margin-bottom: 5px; }
.product-card__price {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  font-weight: 700;
  color: #1A1A1A;
}
.price-sale { color: #D4000E; }
.price-original { color: #737373; text-decoration: line-through; font-weight: 400; }

/* Shade Swatch Row */
.shade-swatches {
  display: flex;
  gap: 4px;
  flex-wrap: wrap;
  margin: 6px 0;
}
.shade-swatch {
  width: 20px; height: 20px;
  border-radius: 50%;
  border: 1px solid rgba(0,0,0,0.1);
  cursor: pointer;
}
.shade-swatch--selected { outline: 2px solid #000000; outline-offset: 2px; }

/* Star Rating */
.rating-bar-row {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
}
.rating-bar-label { width: 30px; color: #737373; }
.rating-bar {
  flex: 1;
  height: 4px;
  background: #E8E8E8;
  border-radius: 2px;
  overflow: hidden;
}
.rating-bar-fill { height: 100%; background: #CC9900; border-radius: 2px; }
.rating-bar-count { width: 30px; color: #737373; text-align: right; }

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
  gap: 20px;
  z-index: 100;
}
.nav-logo { font-size: 20px; font-weight: 900; color: #000000; flex-shrink: 0; }
.nav-link {
  font-size: 13px;
  font-weight: 400;
  color: #1A1A1A;
  text-decoration: none;
  transition: color 0.1s;
}
.nav-link:hover { color: #000000; text-decoration: underline; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Swatch gaps |
| `--spacing-sm` | `8px` | Product meta |
| `--spacing-md` | `16px` | Card padding |
| `--spacing-lg` | `24px` | Section gaps |
| `--spacing-xl` | `48px` | Page gutter |
| `--radius` | `0px` | Zero border-radius |
| `--product-grid` | `repeat(4, 1fr)` | Default 4-column grid |

## 6. Depth & Elevation
```css
.shadow-card-hover { box-shadow: 0 4px 16px rgba(0,0,0,0.08); }
.shadow-modal { box-shadow: 0 12px 40px rgba(0,0,0,0.12); }
```

## 7. Do's and Don'ts
**Do:**
- Brand name above product name in uppercase (11px bold) — brand is the first hierarchy signal
- Product images are 1:1 square with contain (not cover) — shows full product
- Shade swatches are 20px circles with a black outline ring on selection
- Star ratings use gold (#CC9900) — both filled stars and bar chart fills

**Don't:**
- Don't use rounded corners — Sephora is sharp/zero-radius
- Don't use crop/cover for product images — beauty products need full-product visibility
- Don't deprioritize the brand name — in beauty retail, the brand is the first thing customers look for

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | 2-column product grid |
| Tablet | 768px | 3-column product grid |
| Desktop | 1024px | 4-column product grid |
| Wide | 1440px | 5-column product grid |

## 9. Agent Prompt Guide
```
You are designing for Sephora — global beauty retail brand.
Use a white background (#FFFFFF) with light gray product grid surfaces (#F6F6F6).
Black (#000000) is the primary brand color — add-to-basket button (white text on black), badges, and the logo.
Gold (#CC9900) is the accent — star ratings, bestseller badges, rating bar fills, VIB program elements.
Product cards show a 1:1 square image with contain (not cover), brand name (11px bold uppercase), product name (13px regular), star rating, shade count, and price.
Zero border-radius on all buttons, cards, and inputs.
Brand name is always displayed above the product name and uses uppercase bold — it's the first hierarchy signal.
Shade swatches are 20px circles with a black outline ring on selection.
Sale price = red; original price = gray strikethrough.
Tone is beauty-editorial, product-discovery-first, inclusive-expert, brand-hierarchical, and clean-retail.
```
