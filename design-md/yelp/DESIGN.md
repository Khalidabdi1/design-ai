# Yelp Design System
> Local business discovery and review platform with a clean, trustworthy aesthetic — white surfaces, red brand, and review-community-first UI.

---

## 1. Visual Theme & Atmosphere
Yelp is the leading platform for discovering and reviewing local businesses — restaurants, shops, salons, and services. The interface is clean and community-driven: white backgrounds, a bold red brand, and a review-card-dominated layout. Business profiles show photos, star ratings, price range, category tags, and review excerpts. The map view is a core feature, showing nearby businesses color-coded by Yelp's red markers. The tone is community-authentic, local-first, review-trustworthy, and practical.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#CC0000` | Yelp red, CTAs, links, active |
| `--color-primary-dark` | `#A80000` | Hover/active |
| `--color-primary-light` | `#FFE8E8` | Red tint background |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F5F5F5` | Card and panel backgrounds |
| `--color-border` | `#E6E6E6` | Default borders |
| `--color-text-primary` | `#1A1A1A` | Business names, headings |
| `--color-text-secondary` | `#666666` | Descriptions, meta |
| `--color-text-muted` | `#9E9E9E` | Review date, placeholders |
| `--color-star-filled` | `#CC0000` | Yelp red star rating |
| `--color-star-empty` | `#E8E8E8` | Empty star |
| `--color-price-1` | `#006B4F` | $ — very affordable |
| `--color-price-active` | `#1A1A1A` | Active price tier |
| `--color-price-muted` | `#B0B0B0` | Inactive price tier |
| `--color-open` | `#006B4F` | "Open Now" green |
| `--color-closed` | `#CC0000` | "Closed" red |
| `--color-success` | `#006B4F` | Request sent, booked |
| `--color-map-marker` | `#CC0000` | Map pin |

## 3. Typography Rules
```css
--font-sans: 'Graphik', -apple-system, BlinkMacSystemFont, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 13px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 20px;
--font-size-xl: 28px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.3;
--line-height-base: 1.5;
--line-height-review: 1.65;
```
| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Business Name | 20px | 700 | Bold |
| Review Headline | 15px | 600 | Semibold |
| Review Body | 14px | 400 | High line height |
| Category / Tag | 13px | 400 | Blue link |
| Hours / Meta | 13px | 400 | Muted |
| Rating Count | 13px | 400 | Muted |

## 4. Component Stylings
```css
/* Write a Review Button */
.button-primary {
  background: #CC0000;
  color: #FFFFFF;
  border: none;
  border-radius: 4px;
  padding: 10px 22px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 6px;
  transition: background 0.15s;
}
.button-primary:hover { background: #A80000; }

/* Secondary Button */
.button-secondary {
  background: #FFFFFF;
  color: #CC0000;
  border: 1px solid #CC0000;
  border-radius: 4px;
  padding: 9px 20px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.1s;
}
.button-secondary:hover { background: #FFE8E8; }

/* Business Card */
.business-card {
  display: flex;
  gap: 14px;
  padding: 16px 0;
  border-bottom: 1px solid #E6E6E6;
  cursor: pointer;
}
.business-card__rank {
  width: 20px;
  font-size: 14px;
  font-weight: 700;
  color: #1A1A1A;
  flex-shrink: 0;
  padding-top: 2px;
}
.business-card__photo {
  width: 80px; height: 80px;
  border-radius: 4px;
  object-fit: cover;
  flex-shrink: 0;
  background: #F5F5F5;
}
.business-card__info { flex: 1; min-width: 0; }
.business-card__name {
  font-size: 17px;
  font-weight: 700;
  color: #CC0000;
  margin-bottom: 4px;
  text-decoration: none;
}
.business-card__name:hover { text-decoration: underline; }
.business-card__rating {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 4px;
}
.stars { display: flex; gap: 1px; }
.star {
  width: 14px; height: 14px;
  color: #CC0000;
  fill: #CC0000;
}
.star--empty { color: #E8E8E8; fill: #E8E8E8; }
.star--half { position: relative; }
.review-count { font-size: 13px; color: #666666; }
.business-card__meta {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px;
  font-size: 13px;
  color: #666666;
  margin-bottom: 4px;
}
.price-range { color: #1A1A1A; font-weight: 500; }
.separator { color: #B0B0B0; }
.category-link { color: #CC0000; text-decoration: none; }
.category-link:hover { text-decoration: underline; }
.open-status--open { color: #006B4F; font-weight: 600; }
.open-status--closed { color: #CC0000; font-weight: 600; }
.business-card__snippet { font-size: 13px; color: #666666; line-height: 1.5; }

/* Review Card */
.review-card {
  background: #FFFFFF;
  border: 1px solid #E6E6E6;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;
}
.reviewer-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 10px;
}
.reviewer-avatar {
  width: 40px; height: 40px;
  border-radius: 50%;
  object-fit: cover;
  flex-shrink: 0;
  background: #F5F5F5;
}
.reviewer-name { font-size: 14px; font-weight: 600; color: #1A1A1A; }
.reviewer-meta { font-size: 12px; color: #9E9E9E; }
.review-rating {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
}
.review-date { font-size: 12px; color: #9E9E9E; }
.review-body {
  font-size: 14px;
  color: #1A1A1A;
  line-height: 1.65;
}
.review-body--truncated {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.review-expand {
  font-size: 14px;
  color: #CC0000;
  cursor: pointer;
  background: none;
  border: none;
  padding: 0;
  margin-top: 4px;
}

/* Category Tag */
.category-tag {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 100px;
  border: 1px solid #E6E6E6;
  font-size: 12px;
  color: #1A1A1A;
  background: #FFFFFF;
  cursor: pointer;
  white-space: nowrap;
  transition: border-color 0.1s, background 0.1s;
}
.category-tag:hover { border-color: #CC0000; color: #CC0000; }
.category-tag--active { border-color: #CC0000; background: #FFE8E8; color: #CC0000; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Star gaps |
| `--spacing-sm` | `8px` | Meta items |
| `--spacing-md` | `16px` | Card padding |
| `--spacing-lg` | `24px` | Section gaps |
| `--spacing-xl` | `48px` | Page gutter |
| `--radius-sm` | `4px` | Buttons, photos |
| `--radius-md` | `8px` | Review cards |
| `--radius-pill` | `100px` | Category tags |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 1px 4px rgba(0,0,0,0.06); }
.shadow-hover { box-shadow: 0 4px 16px rgba(0,0,0,0.08); }
.shadow-modal { box-shadow: 0 12px 40px rgba(0,0,0,0.12); }
```

## 7. Do's and Don'ts
**Do:**
- Business names in search results are red hyperlinks — clicking navigates to the profile
- Stars are Yelp red (#CC0000) when filled; light gray when empty
- "Open Now" = green; "Closed" = red — critical status signaling
- Category tags are pill-shaped with a red border/text on active

**Don't:**
- Don't remove star ratings — they're the core trust signal on every business listing
- Don't use red for non-interactive or status elements not related to Yelp's brand or closings
- Don't clip business photos — show full composition, not just a tight crop

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column list + map drawer |
| Tablet | 768px | 2-column list; map sidebar |
| Desktop | 1024px | Business list + map split |
| Wide | 1440px | Extended list + full-width map |

## 9. Agent Prompt Guide
```
You are designing for Yelp — local business discovery and review platform.
Use a white background (#FFFFFF) with light gray surfaces (#F5F5F5) for panels.
Yelp red (#CC0000) is the brand color — business name links, star fills, primary CTAs, "Closed" status, map markers, and category tag active states.
Business cards show rank number, photo (80px square), name (red link), red star rating, review count, price range, category, and open/closed status.
Stars are Yelp red (#CC0000) when filled, light gray (#E8E8E8) when empty.
"Open Now" = green (#006B4F); "Closed" = red (#CC0000).
Review cards show avatar (40px circle), reviewer name, star rating + date, and body text (3-line truncate with a "Read more" link in red).
Category tags are pill-shaped with border and red tint on active state.
Tone is community-authentic, review-trustworthy, local-first, discovery-practical, and clean-helpful.
```
