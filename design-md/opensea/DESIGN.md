# OpenSea Design System
> NFT marketplace with a clean, light aesthetic — white surfaces, cobalt blue brand, and digital-collectibles-first UI.

---

## 1. Visual Theme & Atmosphere
OpenSea is the world's largest NFT marketplace. The brand is clean and approachable — white backgrounds with a cobalt blue accent that signals reliability in a space associated with volatility. NFT grids are the primary interface: square cards showing artwork thumbnails, floor prices, and collection names. The aesthetic bridges art-gallery clarity with crypto-native data density. The tone is modern, collector-focused, and community-driven.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#2081E2` | Brand cobalt blue, CTAs, links |
| `--color-primary-dark` | `#1868B7` | Hover/active |
| `--color-primary-light` | `#E9F3FF` | Blue tint backgrounds |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F4F5F6` | Sidebar, filters panel |
| `--color-bg-card` | `#FFFFFF` | NFT cards |
| `--color-bg-elevated` | `#FFFFFF` | Modals |
| `--color-border` | `#E5E8EB` | Default borders |
| `--color-border-strong` | `#D3D8DF` | Hover card border |
| `--color-text-primary` | `#04111D` | Headings, primary text |
| `--color-text-secondary` | `#707A83` | Labels, meta |
| `--color-text-muted` | `#B2BCC5` | Placeholders |
| `--color-eth` | `#627EEA` | Ethereum blue (ETH prices) |
| `--color-verified` | `#2081E2` | Verified collection badge |
| `--color-auction` | `#FB7319` | Live auction accent |
| `--color-success` | `#34C759` | Sold, completed |
| `--color-rare` | `#9B59B6` | Rare trait badge |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
--font-mono: 'Roboto Mono', monospace;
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
--line-height-tight: 1.3;
--line-height-base: 1.5;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Collection Title | 28px | 700 | 1.25 |
| Section Header | 20px | 700 | 1.3 |
| NFT Name (card) | 14px | 600 | 1.4 |
| Price (ETH) | 14px | 600 | 1.4 |
| Body / Meta | 14px | 400 | 1.5 |
| Label / Badge | 12px | 500 | 1.3 |

## 4. Component Stylings
```css
/* Primary Button */
.button-primary {
  background: #2081E2;
  color: #FFFFFF;
  border: none;
  border-radius: 10px;
  padding: 12px 24px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s;
}
.button-primary:hover { background: #1868B7; }

/* NFT Card */
.nft-card {
  background: #FFFFFF;
  border: 1px solid #E5E8EB;
  border-radius: 10px;
  overflow: hidden;
  cursor: pointer;
  transition: box-shadow 0.15s, border-color 0.15s;
}
.nft-card:hover {
  box-shadow: 0 8px 20px rgba(0,0,0,0.1);
  border-color: #D3D8DF;
}
.nft-card__image {
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  display: block;
}
.nft-card__body { padding: 12px; }
.nft-card__collection {
  font-size: 11px;
  color: #707A83;
  margin-bottom: 2px;
  display: flex;
  align-items: center;
  gap: 3px;
}
.nft-card__name {
  font-size: 14px;
  font-weight: 600;
  color: #04111D;
  margin-bottom: 8px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.nft-card__price-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.nft-card__price-label { font-size: 10px; color: #707A83; text-transform: uppercase; letter-spacing: 0.05em; }
.nft-card__price-value {
  font-size: 14px;
  font-weight: 600;
  color: #04111D;
  display: flex;
  align-items: center;
  gap: 4px;
}
.eth-icon { width: 10px; height: 16px; }

/* Verified Badge */
.verified-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 14px;
  height: 14px;
  background: #2081E2;
  border-radius: 50%;
  flex-shrink: 0;
}

/* Trait Badge */
.trait-badge {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  padding: 8px 12px;
  border-radius: 6px;
  border: 1px solid #E5E8EB;
  background: #E9F3FF;
  min-width: 80px;
}
.trait-badge__type { font-size: 10px; color: #2081E2; font-weight: 600; text-transform: uppercase; letter-spacing: 0.06em; }
.trait-badge__value { font-size: 13px; font-weight: 600; color: #04111D; margin-top: 2px; }
.trait-badge__rarity { font-size: 11px; color: #707A83; margin-top: 2px; }

/* Filter Sidebar Row */
.filter-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 16px;
  font-size: 14px;
  cursor: pointer;
  transition: background 0.08s;
  border-radius: 8px;
}
.filter-row:hover { background: #F4F5F6; }
.filter-label { color: #04111D; font-weight: 500; }
.filter-count { color: #707A83; font-size: 12px; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Tag gaps |
| `--spacing-sm` | `8px` | Card body spacing |
| `--spacing-md` | `16px` | Section padding |
| `--spacing-lg` | `24px` | Grid gutter |
| `--spacing-xl` | `40px` | Page gutter |
| `--filter-sidebar-width` | `280px` | Left filter panel |
| `--nft-grid-min` | `180px` | NFT grid cell minimum |
| `--radius-md` | `10px` | Cards, buttons |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 2px 8px rgba(0,0,0,0.06); }
.shadow-hover { box-shadow: 0 8px 20px rgba(0,0,0,0.1); }
.shadow-modal { box-shadow: 0 16px 48px rgba(0,0,0,0.12); }
```

## 7. Do's and Don'ts
**Do:**
- NFT cards use a 1:1 aspect ratio image, collection name, NFT name, and ETH price
- Verified collections show a filled blue circle checkmark next to the collection name
- Trait badges use a blue-tinted background (#E9F3FF) with the trait type in blue and rarity percentage in gray
- ETH prices include the small Ethereum diamond icon in blue-purple (#627EEA)

**Don't:**
- Don't use dark backgrounds — OpenSea is a bright, gallery-like marketplace
- Don't omit the ETH icon beside prices — context is critical in crypto
- Don't abbreviate collection names on cards if avoidable

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | 2-column NFT grid; filters hidden |
| Tablet | 768px | 3-column grid + filter drawer |
| Desktop | 1024px | 4-column grid + filter sidebar |
| Wide | 1440px | 5-column grid + filter sidebar |

## 9. Agent Prompt Guide
```
You are designing for OpenSea — NFT marketplace.
Use a white background (#FFFFFF) with light gray filter panel (#F4F5F6).
Cobalt blue (#2081E2) is the brand color — CTA buttons, links, verified badge, trait type labels.
NFT cards are square-thumbnail cards with collection name (11px gray), NFT name (14px bold), and ETH floor price below.
The verified badge is a 14×14 filled blue circle beside the collection name.
Trait badges use a blue-tinted background (#E9F3FF) with trait type in blue, value in dark, and rarity percentage in gray.
ETH prices include the Ethereum icon in purple-blue (#627EEA).
Tone is digital-art-gallery, collector-focused, NFT-native, and community-driven.
```
