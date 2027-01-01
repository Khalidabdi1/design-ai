# Chipotle Design System
> Fast-casual Mexican food brand with a bold, earthy aesthetic — dark surfaces, warm red-brown brand, and digital-ordering-first UI.

---

## 1. Visual Theme & Atmosphere
Chipotle Mexican Grill is a leading fast-casual restaurant chain known for customizable burritos, bowls, tacos, and salads with a focus on fresh ingredients and sustainability. The digital experience is bold and earthy — dark charcoal-black backgrounds contrast with warm red-brown brand accents that evoke natural ingredients and fire. The app and website are optimized for order flow: a clear step-by-step bowl/burrito builder is the centerpiece. The tone is bold-authentic, ingredient-forward, warm, and culturally rich.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#A81612` | Chipotle red, CTAs, active |
| `--color-primary-dark` | `#8B1010` | Hover/active |
| `--color-primary-light` | `rgba(168,22,18,0.1)` | Red tint |
| `--color-brand-tan` | `#E8D5A3` | Warm tan — logo, accent text |
| `--color-bg-base` | `#191715` | App/page dark background |
| `--color-bg-surface` | `#221F1C` | Card and panel background |
| `--color-bg-elevated` | `#2C2924` | Hover, modals |
| `--color-bg-order` | `#FFFFFF` | Order builder (white within dark) |
| `--color-border` | `#3A3530` | Panel borders |
| `--color-text-primary` | `#FFFFFF` | Titles on dark |
| `--color-text-secondary` | `#B5A898` | Meta, descriptions on dark |
| `--color-text-muted` | `#6B6258` | Placeholders on dark |
| `--color-text-on-light` | `#1A1715` | Text on white order builder |
| `--color-ingredient-veg` | `#4A8A3C` | Vegetarian indicator |
| `--color-ingredient-spicy` | `#D4380D` | Spicy indicator |
| `--color-calories` | `#B5A898` | Calorie count |
| `--color-success` | `#4A8A3C` | Order confirmed |
| `--color-reward` | `#E8D5A3` | Chipotle Rewards gold |

## 3. Typography Rules
```css
--font-sans: 'Freight Sans Pro', 'Georgia', serif;
--font-display: 'Henderson BCG Sans', sans-serif;
--font-size-xs: 11px;
--font-size-sm: 13px;
--font-size-base: 15px;
--font-size-md: 17px;
--font-size-lg: 22px;
--font-size-xl: 36px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-bold: 700;
--font-weight-black: 900;
--line-height-tight: 1.2;
--line-height-base: 1.5;
```
| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Hero Title | 36px | 900 | Uppercase, earthy |
| Section Header | 22px | 700 | White on dark |
| Menu Item Name | 17px | 700 | Dark on white |
| Description | 14px | 400 | Muted on white |
| Calorie Count | 13px | 400 | Muted |
| Step Header | 14px | 700 | Uppercase in builder |

## 4. Component Stylings
```css
/* Order Button */
.button-order {
  background: #A81612;
  color: #FFFFFF;
  border: none;
  border-radius: 4px;
  padding: 14px 32px;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  width: 100%;
  letter-spacing: 0.03em;
  transition: background 0.15s;
}
.button-order:hover { background: #8B1010; }

/* Outline Button */
.button-outline {
  background: transparent;
  color: #FFFFFF;
  border: 2px solid rgba(255,255,255,0.4);
  border-radius: 4px;
  padding: 12px 28px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  transition: border-color 0.15s;
}
.button-outline:hover { border-color: #FFFFFF; }

/* Menu Item Card (order builder) */
.menu-item {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 20px;
  background: #FFFFFF;
  border-bottom: 1px solid #E8E8E8;
  cursor: pointer;
  transition: background 0.08s;
}
.menu-item:hover { background: #FBF9F6; }
.menu-item--selected { background: #FFF3F3; border-left: 3px solid #A81612; padding-left: 17px; }
.menu-item__image {
  width: 56px; height: 56px;
  border-radius: 8px;
  object-fit: cover;
  flex-shrink: 0;
  background: #F5F0E8;
}
.menu-item__info { flex: 1; min-width: 0; }
.menu-item__name {
  font-size: 16px;
  font-weight: 700;
  color: #1A1715;
  margin-bottom: 2px;
}
.menu-item__description { font-size: 13px; color: #6B6258; margin-bottom: 4px; }
.menu-item__meta {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  color: #9E9488;
}
.menu-item__calories { color: #9E9488; }
.menu-item__price { font-size: 15px; font-weight: 700; color: #1A1715; flex-shrink: 0; }
.menu-item__check {
  width: 22px; height: 22px;
  border-radius: 50%;
  border: 2px solid #A81612;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}
.menu-item--selected .menu-item__check { background: #A81612; }

/* Ingredient Tag */
.ingredient-tag {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 10px;
  border-radius: 100px;
  font-size: 11px;
  font-weight: 600;
}
.ingredient-tag--veg { background: rgba(74,138,60,0.12); color: #4A8A3C; }
.ingredient-tag--spicy { background: rgba(212,56,13,0.12); color: #D4380D; }

/* Step Progress */
.order-step {
  display: flex;
  align-items: center;
  padding: 12px 20px;
  background: #191715;
  border-bottom: 1px solid #3A3530;
}
.order-step__number {
  width: 28px; height: 28px;
  border-radius: 50%;
  background: #3A3530;
  color: #B5A898;
  font-size: 13px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  margin-right: 12px;
}
.order-step--active .order-step__number { background: #A81612; color: #FFFFFF; }
.order-step--complete .order-step__number { background: #4A8A3C; color: #FFFFFF; }
.order-step__label {
  font-size: 14px;
  font-weight: 700;
  color: #B5A898;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}
.order-step--active .order-step__label { color: #FFFFFF; }
.order-step__selection { font-size: 13px; color: #B5A898; margin-left: auto; }

/* Rewards Badge */
.rewards-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 4px 12px;
  border-radius: 100px;
  background: rgba(232,213,163,0.15);
  border: 1px solid rgba(232,213,163,0.3);
  font-size: 12px;
  font-weight: 700;
  color: #E8D5A3;
}
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Tag gaps |
| `--spacing-sm` | `8px` | Meta gaps |
| `--spacing-md` | `14px` | Item padding |
| `--spacing-lg` | `20px` | Section gaps |
| `--spacing-xl` | `32px` | Page gutter |
| `--radius-sm` | `4px` | Buttons |
| `--radius-md` | `8px` | Item photos |
| `--radius-pill` | `100px` | Tags, rewards |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 4px 12px rgba(0,0,0,0.3); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.6); }
```

## 7. Do's and Don'ts
**Do:**
- Dark background (#191715) for the overall app; white panels for the actual item selection step
- Step progress: muted dark (not started), red (current), green (complete)
- Selected menu items get a red left border and a light red tint background
- Ingredient tags use color-coded pills: green for veg, red-orange for spicy

**Don't:**
- Don't use a fully white background for the main layout — Chipotle's brand is dark and earthy
- Don't use bright colors — the palette should feel warm, natural, and earthy
- Don't remove calorie counts from menu items — Chipotle surfaces them prominently

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column order flow; step-by-step |
| Tablet | 768px | 2-column menu + order summary |
| Desktop | 1024px | Full order builder + map |
| Wide | 1440px | Extended order builder layout |

## 9. Agent Prompt Guide
```
You are designing for Chipotle — fast-casual Mexican restaurant chain.
Use a dark earthy background (#191715) for the main layout with white (#FFFFFF) panels for the order builder interior.
Chipotle red (#A81612) is the primary action color — order buttons, active step indicators, and selected item left-border.
Step progress: dark/muted (not started) → red + white label (current) → green (complete).
Menu items in the order builder show a 56px image, name (16px bold), description (13px muted), calories, and price.
Selected items get a 3px left red border and a soft red tint background (#FFF3F3).
Ingredient tags are pill-shaped: green (vegetarian), red-orange (spicy).
Rewards badge uses the warm tan (#E8D5A3) on a dark semi-transparent background.
Tone is bold-earthy, ingredient-authentic, warm-dark, fast-casual, and order-flow-first.
```
