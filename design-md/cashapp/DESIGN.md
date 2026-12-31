# Cash App Design System
> Peer-to-peer payment and banking app with a bold dark aesthetic — near-black surfaces, vivid green brand, and money-action-first UI.

---

## 1. Visual Theme & Atmosphere
Cash App is Block's peer-to-peer payment platform and digital banking app, used by millions to send money, receive paychecks, buy stocks, and purchase Bitcoin. The interface is bold and dark — near-black backgrounds make the vivid green brand pop with high energy. Large rounded cards, prominent dollar amounts in bold white, and a minimal action-first layout define the experience. The brand leans into culture with "$Cashtag" usernames and influencer-style design. The tone is bold, youthful, and money-empowered.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#00D54B` | Brand green, primary CTAs, amounts |
| `--color-primary-dark` | `#00B840` | Hover/active green |
| `--color-primary-light` | `rgba(0,213,75,0.12)` | Green tint backgrounds |
| `--color-bg-base` | `#111214` | App background |
| `--color-bg-card` | `#1A1C1F` | Cards and panels |
| `--color-bg-elevated` | `#222428` | Hover, modals, sheets |
| `--color-bg-input` | `#1A1C1F` | Input backgrounds |
| `--color-border` | `#2A2D32` | Panel borders |
| `--color-text-primary` | `#FFFFFF` | Amounts, titles, primary |
| `--color-text-secondary` | `#8A8F98` | Labels, meta, timestamps |
| `--color-text-muted` | `#4A4F58` | Disabled, placeholders |
| `--color-amount-positive` | `#00D54B` | Received / positive amounts |
| `--color-amount-negative` | `#FFFFFF` | Sent / negative amounts |
| `--color-bitcoin` | `#F7931A` | Bitcoin brand orange |
| `--color-stocks` | `#00D54B` | Stocks / investing |
| `--color-boost` | `#FFD700` | Cash App Boost |
| `--color-success` | `#00D54B` | Payment sent successfully |
| `--color-error` | `#FF4B4B` | Payment failed |

## 3. Typography Rules
```css
--font-sans: 'Cash Market', -apple-system, BlinkMacSystemFont, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 13px;
--font-size-base: 15px;
--font-size-md: 17px;
--font-size-lg: 22px;
--font-size-xl: 36px;
--font-size-amount: 56px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--font-weight-black: 900;
--line-height-tight: 1.2;
--line-height-base: 1.5;
```
| Element | Size | Weight | Notes |
|---------|------|--------|-------|
| Payment Amount | 56px | 900 | Dominant white |
| Section Title | 22px | 700 | White |
| Transaction Name | 15px | 600 | White |
| Transaction Amount | 15px | 700 | Green (received) or white (sent) |
| Timestamp / Meta | 13px | 400 | Muted gray |
| Tab Label | 12px | 600 | Uppercase |

## 4. Component Stylings
```css
/* Pay Button */
.button-pay {
  background: #00D54B;
  color: #000000;
  border: none;
  border-radius: 100px;
  padding: 16px 48px;
  font-size: 17px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  transition: background 0.15s;
  min-width: 200px;
}
.button-pay:hover { background: #00B840; }

/* Request Button */
.button-request {
  background: #1A1C1F;
  color: #FFFFFF;
  border: 2px solid #2A2D32;
  border-radius: 100px;
  padding: 14px 48px;
  font-size: 17px;
  font-weight: 700;
  cursor: pointer;
  min-width: 200px;
  transition: border-color 0.15s;
}
.button-request:hover { border-color: #FFFFFF; }

/* Amount Input */
.amount-display {
  font-size: 56px;
  font-weight: 900;
  color: #FFFFFF;
  text-align: center;
  letter-spacing: -0.02em;
  line-height: 1.1;
  padding: 20px 0;
}
.amount-currency {
  font-size: 36px;
  font-weight: 700;
  color: #8A8F98;
  vertical-align: top;
  margin-top: 8px;
}

/* Transaction Card */
.transaction-card {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 20px;
  cursor: pointer;
  border-radius: 12px;
  transition: background 0.08s;
}
.transaction-card:hover { background: #1A1C1F; }
.transaction-avatar {
  width: 44px; height: 44px;
  border-radius: 50%;
  object-fit: cover;
  flex-shrink: 0;
  background: #2A2D32;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  font-weight: 700;
  color: #FFFFFF;
}
.transaction-info { flex: 1; min-width: 0; }
.transaction-name {
  font-size: 15px;
  font-weight: 600;
  color: #FFFFFF;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.transaction-note {
  font-size: 13px;
  color: #8A8F98;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.transaction-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 2px;
}
.transaction-amount {
  font-size: 15px;
  font-weight: 700;
}
.transaction-amount--positive { color: #00D54B; }
.transaction-amount--negative { color: #FFFFFF; }
.transaction-time { font-size: 12px; color: #4A4F58; }

/* Cashtag Card */
.cashtag-card {
  background: #1A1C1F;
  border: 1px solid #2A2D32;
  border-radius: 20px;
  padding: 20px;
  display: flex;
  align-items: center;
  gap: 14px;
}
.cashtag-avatar {
  width: 56px; height: 56px;
  border-radius: 50%;
  background: #00D54B;
  flex-shrink: 0;
}
.cashtag-name {
  font-size: 17px;
  font-weight: 700;
  color: #FFFFFF;
}
.cashtag-handle { font-size: 14px; color: #00D54B; }

/* Bottom Nav */
.bottom-nav {
  position: fixed;
  bottom: 0; left: 0; right: 0;
  height: 72px;
  background: #111214;
  border-top: 1px solid #2A2D32;
  display: flex;
  align-items: center;
  justify-content: space-around;
  padding: 0 20px;
}
.bottom-nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  cursor: pointer;
  color: #4A4F58;
  transition: color 0.1s;
}
.bottom-nav-item--active { color: #00D54B; }
.bottom-nav-icon { width: 24px; height: 24px; }
.bottom-nav-label { font-size: 11px; font-weight: 600; text-transform: uppercase; }

/* Balance Card */
.balance-card {
  background: linear-gradient(135deg, #161C1A, #0D1410);
  border: 1px solid rgba(0,213,75,0.15);
  border-radius: 20px;
  padding: 24px;
  text-align: center;
}
.balance-label { font-size: 13px; color: #8A8F98; margin-bottom: 6px; text-transform: uppercase; letter-spacing: 0.08em; }
.balance-amount { font-size: 48px; font-weight: 900; color: #FFFFFF; letter-spacing: -0.02em; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Icon gaps |
| `--spacing-sm` | `10px` | List gaps |
| `--spacing-md` | `16px` | Card padding |
| `--spacing-lg` | `24px` | Section gaps |
| `--spacing-xl` | `36px` | Page gutter |
| `--radius-pill` | `100px` | Buttons |
| `--radius-card` | `20px` | Cards, sheets |
| `--radius-item` | `12px` | List items |
| `--bottom-nav-height` | `72px` | Fixed bottom nav |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 4px 20px rgba(0,0,0,0.4); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.7); }
```

## 7. Do's and Don'ts
**Do:**
- Received amounts are green (#00D54B); sent amounts are white — this is the core visual signal
- The pay button is green with black text; the request button is dark with a border
- Balance and amount displays use very large (48–56px) bold white numbers
- Cashtag handles are styled in green ($Username format)

**Don't:**
- Don't use a light background — Cash App is fully dark
- Don't use green for negative/error states — it's the brand's positive/money color
- Don't add excessive borders to transaction items; use hover background change instead

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column; bottom tab nav |
| Tablet | 768px | Wider card layout |
| Desktop | 1024px | Side nav + wider content |
| Wide | 1440px | Max-width centered layout |

## 9. Agent Prompt Guide
```
You are designing for Cash App — peer-to-peer payment and digital banking app.
Use a near-black background (#111214) with card surfaces at #1A1C1F.
Brand green (#00D54B) is the primary color — pay button (black text on green), received amounts, Cashtag handles, active nav icon, balance card border glow.
Payment/request buttons are pill-shaped (100px radius); pay is green-filled, request is dark with a border.
Amount display is 56px bold white; currency symbol is 36px bold gray, vertically aligned top.
Transaction list items: avatar (44px circle), name + note, and right-aligned amount (green for received, white for sent).
Balance card uses a subtle dark gradient with a faint green border.
Bottom navigation: fixed, 72px tall, with icon + 11px uppercase label.
Tone is bold-dark, money-empowered, youthful-culture, payment-action-first, and green-energized.
```
