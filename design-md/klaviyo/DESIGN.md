# Klaviyo Design System
> Email and SMS marketing platform with a clean professional aesthetic — white surfaces, navy-teal brand, and campaign-analytics-first UI.

---

## 1. Visual Theme & Atmosphere
Klaviyo is the email and SMS marketing platform built for e-commerce. The interface is clean, light, and data-rich — white surfaces filled with campaign metrics, subscriber segments, and automation flows. The navy-teal brand signals trust and expertise. The UI centers on three core workflows: building flows (automation), creating campaigns, and reading analytics. The design is professional and business-focused, speaking to marketers who live in their dashboards.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#1D4ED8` | Brand blue, CTAs, links |
| `--color-primary-dark` | `#1E40AF` | Hover/active |
| `--color-primary-light` | `#EFF6FF` | Blue tint backgrounds |
| `--color-accent` | `#0EA5E9` | Teal accent, charts, highlights |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F8FAFC` | Sidebar, panel backgrounds |
| `--color-bg-card` | `#FFFFFF` | Cards |
| `--color-border` | `#E2E8F0` | Default borders |
| `--color-text-primary` | `#0F172A` | Headings, primary text |
| `--color-text-secondary` | `#64748B` | Labels, meta |
| `--color-text-muted` | `#94A3B8` | Placeholders, disabled |
| `--color-success` | `#10B981` | Delivered, active |
| `--color-error` | `#EF4444` | Bounced, failed |
| `--color-warning` | `#F59E0B` | Paused, needs attention |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 20px;
--font-size-xl: 24px;
--font-size-2xl: 32px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.3;
--line-height-base: 1.5;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Dashboard Title | 24px | 700 | 1.3 |
| Section Header | 16px | 600 | 1.4 |
| Metric Value | 32px | 700 | 1.2 |
| Body / Table | 14px | 400 | 1.5 |
| Label / Meta | 12px | 500 | 1.4 |
| Caption | 11px | 400 | 1.3 |

## 4. Component Stylings
```css
/* Primary Button */
.button-primary {
  background: #1D4ED8;
  color: #FFFFFF;
  border: none;
  border-radius: 6px;
  padding: 9px 20px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s;
}
.button-primary:hover { background: #1E40AF; }

/* Metric Card */
.metric-card {
  background: #FFFFFF;
  border: 1px solid #E2E8F0;
  border-radius: 10px;
  padding: 20px 24px;
}
.metric-card__label {
  font-size: 12px;
  font-weight: 500;
  color: #64748B;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 8px;
}
.metric-card__value {
  font-size: 32px;
  font-weight: 700;
  color: #0F172A;
  line-height: 1.2;
}
.metric-card__change {
  font-size: 12px;
  font-weight: 500;
  color: #10B981;
  margin-top: 4px;
}
.metric-card__change--down { color: #EF4444; }

/* Campaign Row */
.campaign-row {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr 100px;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid #E2E8F0;
  font-size: 14px;
  cursor: pointer;
  transition: background 0.08s;
}
.campaign-row:hover { background: #F8FAFC; }
.campaign-name {
  font-weight: 500;
  color: #0F172A;
}
.campaign-meta { font-size: 12px; color: #64748B; margin-top: 2px; }

/* Status Badge */
.status-badge {
  display: inline-block;
  padding: 3px 10px;
  border-radius: 100px;
  font-size: 12px;
  font-weight: 500;
}
.status-badge--sent { background: #ECFDF5; color: #065F46; }
.status-badge--scheduled { background: #EFF6FF; color: #1E40AF; }
.status-badge--draft { background: #F3F4F6; color: #6B7280; }
.status-badge--paused { background: #FFFBEB; color: #92400E; }

/* Flow Node */
.flow-node {
  background: #FFFFFF;
  border: 1px solid #E2E8F0;
  border-radius: 8px;
  padding: 12px 16px;
  min-width: 200px;
  cursor: pointer;
  transition: border-color 0.15s, box-shadow 0.15s;
}
.flow-node:hover {
  border-color: #1D4ED8;
  box-shadow: 0 0 0 3px rgba(29,78,216,0.08);
}
.flow-node__type {
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #64748B;
  margin-bottom: 4px;
}
.flow-node__label { font-size: 14px; font-weight: 600; color: #0F172A; }

/* Segment Tag */
.segment-tag {
  display: inline-flex;
  align-items: center;
  padding: 4px 10px;
  border-radius: 100px;
  background: #EFF6FF;
  color: #1D4ED8;
  font-size: 12px;
  font-weight: 500;
}
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Tag gaps |
| `--spacing-sm` | `8px` | Row padding |
| `--spacing-md` | `16px` | Card inner spacing |
| `--spacing-lg` | `24px` | Section gaps |
| `--spacing-xl` | `40px` | Page gutter |
| `--sidebar-width` | `240px` | Left navigation |
| `--radius-sm` | `4px` | Tags |
| `--radius-md` | `6px` | Buttons |
| `--radius-lg` | `10px` | Metric cards |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 2px 6px rgba(0,0,0,0.06); }
.shadow-hover { box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
.shadow-modal { box-shadow: 0 12px 40px rgba(0,0,0,0.12); }
```

## 7. Do's and Don'ts
**Do:**
- Use blue (#1D4ED8) for primary actions, links, and selected navigation items
- Metric cards feature large bold numbers as the primary visual element
- Campaign status badges use pill-shapes with semantic colors
- Flow nodes have a hover ring in blue to indicate interactivity

**Don't:**
- Don't use a dark background — Klaviyo is a bright, data-focused workspace
- Don't mix chart accent colors with the primary brand blue
- Don't omit open rate / click rate — they are the core campaign metrics

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single column; sidebar hidden |
| Tablet | 768px | Collapsible sidebar + content |
| Desktop | 1024px | Sidebar + content |
| Wide | 1440px | Sidebar + wider metrics grid |

## 9. Agent Prompt Guide
```
You are designing for Klaviyo — email and SMS marketing platform.
Use a white background (#FFFFFF) with light blue-gray surfaces (#F8FAFC) for sidebar and panels.
Navy blue (#1D4ED8) is the primary brand color — CTAs, links, active nav, flow node hover rings.
Metric cards use large bold numbers (32px) with uppercase muted labels.
Campaign rows show name, send date, open rate, click rate, and status badge in a grid.
Status badges are pill-shaped: green (sent), blue (scheduled), gray (draft), amber (paused).
Tone is professional, marketing-data-first, and e-commerce-focused.
```
