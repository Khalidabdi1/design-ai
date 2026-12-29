# Zoho Design System
> Enterprise business software suite with a clean, structured aesthetic — white surfaces, blue brand, and data-rich CRM-first UI.

---

## 1. Visual Theme & Atmosphere
Zoho is an enterprise software company offering a complete suite of business applications — CRM, accounting, HR, project management, email, and more — serving over 100 million users. The interface is clean and functional, targeting business professionals and SMBs. White surfaces with blue accents create a trustworthy, enterprise feel. The UI is data-dense: tables, record forms, dashboards with charts, and sidebar navigation are the core patterns. The tone is professional, business-first, and dependably structured.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#1A73E8` | Brand blue, CTAs, links |
| `--color-primary-dark` | `#1557B0` | Hover/active |
| `--color-primary-light` | `#E8F0FE` | Blue tint backgrounds |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F4F6F8` | App background, table rows alt |
| `--color-bg-sidebar` | `#1C2B41` | Main navigation sidebar |
| `--color-bg-sidebar-hover` | `#263548` | Sidebar hover |
| `--color-bg-card` | `#FFFFFF` | Cards, panels |
| `--color-border` | `#DDE2E8` | Default borders |
| `--color-border-strong` | `#C1C9D2` | Table row borders |
| `--color-text-primary` | `#1A1D23` | Headings, body text |
| `--color-text-secondary` | `#505A65` | Labels, field names |
| `--color-text-muted` | `#9EA8B3` | Placeholders |
| `--color-status-open` | `#1A73E8` | Open, in-progress |
| `--color-status-won` | `#0E8A4A` | Won, closed positive |
| `--color-status-lost` | `#D93025` | Lost, closed negative |
| `--color-status-new` | `#F4A100` | New, needs attention |
| `--color-success` | `#0E8A4A` | Saved, success |
| `--color-error` | `#D93025` | Error, required |

## 3. Typography Rules
```css
--font-sans: 'Lato', 'Zoho Puvi', -apple-system, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 12px;
--font-size-base: 13px;
--font-size-md: 15px;
--font-size-lg: 18px;
--font-size-xl: 22px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.3;
--line-height-base: 1.5;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Module Title | 22px | 700 | 1.3 |
| Section Header | 15px | 600 | 1.4 |
| Table Header | 12px | 600 | 1.3 |
| Record Field Value | 13px | 400 | 1.5 |
| Label / Meta | 12px | 400 | 1.3 |
| Badge | 11px | 600 | 1.2 |

## 4. Component Stylings
```css
/* Primary Button */
.button-primary {
  background: #1A73E8;
  color: #FFFFFF;
  border: none;
  border-radius: 4px;
  padding: 8px 20px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s;
}
.button-primary:hover { background: #1557B0; }
.button-primary:focus {
  outline: 2px solid #1A73E8;
  outline-offset: 2px;
}

/* Secondary Button */
.button-secondary {
  background: #FFFFFF;
  color: #1A73E8;
  border: 1px solid #DDE2E8;
  border-radius: 4px;
  padding: 7px 18px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.1s;
}
.button-secondary:hover { background: #F4F6F8; }

/* CRM Record Card */
.record-card {
  background: #FFFFFF;
  border: 1px solid #DDE2E8;
  border-radius: 6px;
  padding: 16px;
  cursor: pointer;
  transition: box-shadow 0.15s;
}
.record-card:hover { box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
.record-card__header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: 10px;
}
.record-card__name {
  font-size: 14px;
  font-weight: 600;
  color: #1A73E8;
}
.record-card__name:hover { text-decoration: underline; }
.record-card__company { font-size: 12px; color: #505A65; margin-top: 2px; }
.record-card__fields {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-top: 10px;
}
.record-field {
  display: flex;
  gap: 10px;
  font-size: 12px;
}
.record-field__label { color: #9EA8B3; width: 90px; flex-shrink: 0; }
.record-field__value { color: #1A1D23; flex: 1; }

/* Data Table */
.data-table { width: 100%; border-collapse: collapse; font-size: 13px; }
.data-table th {
  background: #F4F6F8;
  border-bottom: 2px solid #DDE2E8;
  padding: 10px 14px;
  font-size: 12px;
  font-weight: 600;
  color: #505A65;
  text-align: left;
  white-space: nowrap;
}
.data-table th:first-child { padding-left: 20px; }
.data-table td {
  padding: 10px 14px;
  color: #1A1D23;
  border-bottom: 1px solid #DDE2E8;
}
.data-table td:first-child { padding-left: 20px; }
.data-table tr:hover td { background: #F4F6F8; }
.data-table tr:last-child td { border-bottom: none; }

/* Status Badge */
.status-badge {
  display: inline-block;
  padding: 2px 10px;
  border-radius: 100px;
  font-size: 11px;
  font-weight: 600;
}
.status-badge--open { background: #E8F0FE; color: #1A73E8; }
.status-badge--won { background: #E6F4EA; color: #0E8A4A; }
.status-badge--lost { background: #FCE8E6; color: #D93025; }
.status-badge--new { background: #FEF3E2; color: #F4A100; }

/* App Switcher (top nav) */
.app-nav {
  background: #1C2B41;
  height: 48px;
  display: flex;
  align-items: center;
  padding: 0 16px;
  gap: 2px;
}
.app-nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 6px 10px;
  border-radius: 4px;
  cursor: pointer;
  color: rgba(255,255,255,0.65);
  font-size: 10px;
  gap: 3px;
  transition: background 0.1s, color 0.1s;
}
.app-nav-item:hover { background: rgba(255,255,255,0.1); color: #FFFFFF; }
.app-nav-item--active { background: rgba(255,255,255,0.15); color: #FFFFFF; }
.app-nav-icon { width: 20px; height: 20px; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Tight gaps |
| `--spacing-sm` | `8px` | Field gaps |
| `--spacing-md` | `14px` | Card padding |
| `--spacing-lg` | `20px` | Section padding |
| `--spacing-xl` | `32px` | Module gutter |
| `--sidebar-width` | `200px` | Module navigation |
| `--app-nav-height` | `48px` | Top app switcher |
| `--radius-sm` | `4px` | Buttons |
| `--radius-md` | `6px` | Cards |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 1px 4px rgba(0,0,0,0.06); }
.shadow-hover { box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
.shadow-modal { box-shadow: 0 12px 36px rgba(0,0,0,0.12); }
.shadow-panel { box-shadow: 2px 0 8px rgba(0,0,0,0.06); }
```

## 7. Do's and Don'ts
**Do:**
- Status badges use color-coded pills: blue (open), green (won), red (lost), amber (new)
- CRM record names are blue hyperlinks — clicking navigates to the detail view
- Table alternates background on hover (#F4F6F8) for scanability
- The app switcher nav at the top is dark (#1C2B41) with icon + label per module

**Don't:**
- Don't use a dark background for content areas — Zoho is a bright enterprise dashboard
- Don't omit field labels in record cards — data context is essential in CRM
- Don't make buttons too large — Zoho uses compact 8px padding buttons for data-dense UIs

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column; sidebar hidden |
| Tablet | 768px | Collapsible sidebar + list |
| Desktop | 1024px | Sidebar + list + detail pane |
| Wide | 1440px | Full 3-pane CRM layout |

## 9. Agent Prompt Guide
```
You are designing for Zoho — enterprise business software suite.
Use a white background (#FFFFFF) with light gray surfaces (#F4F6F8) for the app background and table rows.
Dark navy sidebar (#1C2B41) for the app/module navigation with icon + label items.
Brand blue (#1A73E8) is the primary CTA color — buttons, record name links, open status badges.
Status badges are pill-shaped: blue (open), green (won), red (lost), amber (new).
CRM record cards show name (blue link), company (gray), and 2–3 key fields in label/value pairs.
Data tables use a light gray header row, 2px bottom border, and row hover highlight.
Tone is enterprise-professional, CRM-data-first, business-structured, and dependably clean.
```
