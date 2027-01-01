# Binance Design System
> World's largest crypto exchange with a bold dark aesthetic — near-black surfaces, vivid yellow brand, and trading-data-first UI.

---

## 1. Visual Theme & Atmosphere
Binance is the world's largest cryptocurrency exchange by trading volume, offering spot trading, futures, staking, NFTs, and Web3 services. The interface is dark and data-dense — near-black backgrounds make the vivid yellow brand and real-time price data pop with urgency and energy. Trading charts, order books, and market tickers dominate the visual language. The experience is power-user-focused: dense grids, compact typography, and color-coded price movements (green up, red down). The tone is bold, global, and crypto-native.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#F0B90B` | Brand yellow, CTAs, active |
| `--color-primary-dark` | `#D4A200` | Hover/active yellow |
| `--color-primary-light` | `rgba(240,185,11,0.12)` | Yellow tint backgrounds |
| `--color-bg-base` | `#0B0E11` | App background |
| `--color-bg-surface` | `#1E2026` | Card and panel backgrounds |
| `--color-bg-elevated` | `#2B2F36` | Hover states, modals |
| `--color-bg-input` | `#1E2026` | Input backgrounds |
| `--color-bg-nav` | `#181A20` | Top navigation |
| `--color-border` | `#2B2F36` | Panel and card borders |
| `--color-text-primary` | `#EAECEF` | Primary text, labels |
| `--color-text-secondary` | `#848E9C` | Muted labels, timestamps |
| `--color-text-muted` | `#474D57` | Placeholders, disabled |
| `--color-price-up` | `#03A66D` | Price increase (green) |
| `--color-price-down` | `#CF304A` | Price decrease (red) |
| `--color-chart-line` | `#F0B90B` | Chart primary line |
| `--color-buy` | `#03A66D` | Buy/long button |
| `--color-sell` | `#CF304A` | Sell/short button |
| `--color-btc` | `#F7931A` | Bitcoin brand orange |
| `--color-eth` | `#627EEA` | Ethereum brand blue |

## 3. Typography Rules
```css
--font-sans: 'IBM Plex Sans', 'Helvetica Neue', sans-serif;
--font-mono: 'IBM Plex Mono', 'Courier New', monospace;
--font-size-xs: 10px;
--font-size-sm: 12px;
--font-size-base: 13px;
--font-size-md: 14px;
--font-size-lg: 16px;
--font-size-xl: 22px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.25;
--line-height-base: 1.5;
--line-height-data: 1.2;
```
| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Price / Amount | 20px | 700 | Mono font |
| Coin Name | 14px | 600 | Sans |
| Change % | 13px | 600 | Green or red |
| Table Header | 11px | 500 | Uppercase, muted |
| Order Data | 12px | 400 | Mono |
| Nav Item | 14px | 500 | Sans |

## 4. Component Stylings
```css
/* Buy Button */
.button-buy {
  background: #03A66D;
  color: #FFFFFF;
  border: none;
  border-radius: 4px;
  padding: 12px 28px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  width: 100%;
  transition: background 0.15s;
}
.button-buy:hover { background: #02915F; }

/* Sell Button */
.button-sell {
  background: #CF304A;
  color: #FFFFFF;
  border: none;
  border-radius: 4px;
  padding: 12px 28px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  width: 100%;
  transition: background 0.15s;
}
.button-sell:hover { background: #B5283F; }

/* Primary CTA */
.button-primary {
  background: #F0B90B;
  color: #000000;
  border: none;
  border-radius: 4px;
  padding: 10px 22px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s;
}
.button-primary:hover { background: #D4A200; }

/* Coin / Market Row */
.market-row {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 16px;
  cursor: pointer;
  border-bottom: 1px solid #2B2F36;
  transition: background 0.08s;
}
.market-row:hover { background: #1E2026; }
.coin-icon {
  width: 32px; height: 32px;
  border-radius: 50%;
  flex-shrink: 0;
  object-fit: cover;
  background: #2B2F36;
}
.coin-info { flex: 1; min-width: 0; }
.coin-symbol {
  font-size: 14px;
  font-weight: 600;
  color: #EAECEF;
}
.coin-name { font-size: 12px; color: #848E9C; }
.price-data { text-align: right; }
.coin-price {
  font-size: 14px;
  font-weight: 600;
  color: #EAECEF;
  font-family: 'IBM Plex Mono', monospace;
}
.coin-change {
  font-size: 12px;
  font-weight: 600;
}
.coin-change--up { color: #03A66D; }
.coin-change--down { color: #CF304A; }

/* Order Book Entry */
.order-entry {
  display: flex;
  align-items: center;
  padding: 2px 8px;
  font-size: 12px;
  font-family: 'IBM Plex Mono', monospace;
  position: relative;
}
.order-entry__bar {
  position: absolute;
  right: 0; top: 0; bottom: 0;
  opacity: 0.12;
}
.order-entry--bid .order-entry__bar { background: #03A66D; }
.order-entry--ask .order-entry__bar { background: #CF304A; }
.order-entry__price { flex: 1; }
.order-entry--bid .order-entry__price { color: #03A66D; }
.order-entry--ask .order-entry__price { color: #CF304A; }
.order-entry__qty { flex: 1; text-align: right; color: #EAECEF; }
.order-entry__total { flex: 1; text-align: right; color: #848E9C; }

/* Nav Bar */
.nav-bar {
  background: #181A20;
  border-bottom: 1px solid #2B2F36;
  height: 56px;
  display: flex;
  align-items: center;
  padding: 0 20px;
  gap: 24px;
}
.nav-logo { font-size: 20px; font-weight: 900; color: #F0B90B; letter-spacing: -0.02em; }
.nav-link {
  font-size: 13px;
  font-weight: 500;
  color: #848E9C;
  text-decoration: none;
  transition: color 0.1s;
}
.nav-link:hover { color: #EAECEF; }
.nav-link--active { color: #F0B90B; }

/* Data Table */
.data-table { width: 100%; border-collapse: collapse; font-size: 12px; }
.data-table th {
  padding: 8px 12px;
  font-size: 11px;
  font-weight: 500;
  color: #848E9C;
  text-align: left;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  border-bottom: 1px solid #2B2F36;
  white-space: nowrap;
}
.data-table td {
  padding: 8px 12px;
  color: #EAECEF;
  border-bottom: 1px solid #1E2026;
  font-family: 'IBM Plex Mono', monospace;
}
.data-table tr:hover td { background: #1E2026; }

/* Card Panel */
.card-panel {
  background: #1E2026;
  border: 1px solid #2B2F36;
  border-radius: 8px;
  overflow: hidden;
}
.card-panel__header {
  padding: 14px 16px;
  border-bottom: 1px solid #2B2F36;
  font-size: 14px;
  font-weight: 600;
  color: #EAECEF;
}

/* Input */
.input-field {
  background: #1E2026;
  border: 1px solid #2B2F36;
  border-radius: 4px;
  padding: 9px 12px;
  font-size: 13px;
  color: #EAECEF;
  font-family: 'IBM Plex Mono', monospace;
  width: 100%;
  box-sizing: border-box;
  transition: border-color 0.15s;
}
.input-field::placeholder { color: #474D57; }
.input-field:focus {
  outline: none;
  border-color: #F0B90B;
  box-shadow: 0 0 0 2px rgba(240,185,11,0.15);
}
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Data row gaps |
| `--spacing-sm` | `8px` | Panel padding |
| `--spacing-md` | `14px` | Card padding |
| `--spacing-lg` | `20px` | Section gaps |
| `--spacing-xl` | `32px` | Page gutter |
| `--radius-sm` | `4px` | Buttons, inputs |
| `--radius-md` | `8px` | Cards, panels |
| `--nav-height` | `56px` | Top navigation |

## 6. Depth & Elevation
```css
.shadow-panel { box-shadow: 0 4px 12px rgba(0,0,0,0.3); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.6); }
```

## 7. Do's and Don'ts
**Do:**
- Price up = green (#03A66D), price down = red (#CF304A) — this is the universal crypto color convention
- Buy button is always green; Sell button is always red — never swap these
- Numeric data (prices, quantities) uses monospace font for alignment
- Table headers are 11px uppercase with muted color

**Don't:**
- Don't use a light background — Binance is a fully dark trading platform
- Don't use yellow for price up; green/red are reserved for up/down
- Don't use rounded pill buttons — trading UIs use compact 4px radius buttons

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column; simplified market list |
| Tablet | 768px | 2-column with order book |
| Desktop | 1024px | Full trading terminal layout |
| Wide | 1440px | Extended chart + full order book + trade history |

## 9. Agent Prompt Guide
```
You are designing for Binance — world's largest crypto exchange.
Use a near-black background (#0B0E11) with panel surfaces at #1E2026 and navigation at #181A20.
Brand yellow (#F0B90B) is for the logo, primary CTAs (black text on yellow), active nav links, and input focus rings.
Buy button = green (#03A66D), Sell button = red (#CF304A). Never swap these.
Price up = green, price down = red — this color convention is universal and non-negotiable.
Numeric values (prices, amounts, quantities) always use IBM Plex Mono for alignment.
Order book rows show a proportional green/red background bar at 12% opacity behind bid/ask entries.
Market rows show coin icon (32px circle), symbol + name, and right-aligned price + % change.
Table headers are 11px uppercase muted — very compact for data density.
Tone is trading-data-first, crypto-native, power-user-dense, dark-bold, and yellow-energized.
```
