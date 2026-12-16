# Braze Design System
> Customer engagement platform with a clean, enterprise aesthetic — white surfaces, cobalt blue brand, and customer-journey-first UI.

---

## 1. Visual Theme & Atmosphere
Braze is a leading customer engagement platform used by enterprise marketing teams. The interface is clean and business-focused — white surfaces with structured data tables, journey canvases, and campaign analytics. A cobalt blue brand accent signals reliability and professionalism. The UI handles complexity gracefully: multi-channel campaigns (email, push, SMS, in-app), audience segmentation, and A/B testing are presented in a logical, navigable layout. The tone is authoritative and enterprise-grade.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#3B82F6` | Brand blue, CTAs, links |
| `--color-primary-dark` | `#2563EB` | Hover/active |
| `--color-primary-light` | `#EFF6FF` | Blue tint backgrounds |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F9FAFB` | Sidebar, table rows |
| `--color-bg-card` | `#FFFFFF` | Cards |
| `--color-border` | `#E5E7EB` | Default borders |
| `--color-border-strong` | `#D1D5DB` | Table headers |
| `--color-text-primary` | `#111827` | Headings, primary text |
| `--color-text-secondary` | `#6B7280` | Labels, meta |
| `--color-text-muted` | `#9CA3AF` | Placeholders |
| `--color-channel-email` | `#3B82F6` | Email channel |
| `--color-channel-push` | `#8B5CF6` | Push notification channel |
| `--color-channel-sms` | `#10B981` | SMS channel |
| `--color-channel-inapp` | `#F59E0B` | In-app message channel |
| `--color-success` | `#10B981` | Sent, active |
| `--color-error` | `#EF4444` | Failed, error |
| `--color-warning` | `#F59E0B` | Paused, needs review |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 20px;
--font-size-xl: 24px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.3;
--line-height-base: 1.5;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Page Title | 24px | 700 | 1.3 |
| Section Header | 16px | 600 | 1.4 |
| Metric Value | 28px | 700 | 1.2 |
| Body / Table | 14px | 400 | 1.5 |
| Label / Badge | 12px | 500 | 1.4 |
| Caption | 11px | 400 | 1.3 |

## 4. Component Stylings
```css
/* Primary Button */
.button-primary {
  background: #3B82F6;
  color: #FFFFFF;
  border: none;
  border-radius: 6px;
  padding: 9px 20px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s;
}
.button-primary:hover { background: #2563EB; }

/* Channel Tag */
.channel-tag {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 10px;
  border-radius: 100px;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
.channel-tag--email { background: rgba(59,130,246,0.1); color: #3B82F6; }
.channel-tag--push { background: rgba(139,92,246,0.1); color: #8B5CF6; }
.channel-tag--sms { background: rgba(16,185,129,0.1); color: #10B981; }
.channel-tag--inapp { background: rgba(245,158,11,0.1); color: #F59E0B; }

/* Campaign Card */
.campaign-card {
  background: #FFFFFF;
  border: 1px solid #E5E7EB;
  border-radius: 8px;
  padding: 20px;
  transition: box-shadow 0.15s;
}
.campaign-card:hover { box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
.campaign-card__header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: 14px;
}
.campaign-card__name {
  font-size: 15px;
  font-weight: 600;
  color: #111827;
}
.campaign-card__stats {
  display: flex;
  gap: 20px;
  margin-top: 16px;
}
.campaign-stat { }
.campaign-stat__value { font-size: 20px; font-weight: 700; color: #111827; }
.campaign-stat__label { font-size: 11px; color: #6B7280; text-transform: uppercase; letter-spacing: 0.05em; }

/* Canvas Step Node */
.canvas-node {
  background: #FFFFFF;
  border: 1px solid #E5E7EB;
  border-radius: 8px;
  padding: 14px 16px;
  min-width: 180px;
  cursor: pointer;
  transition: border-color 0.15s;
}
.canvas-node:hover { border-color: #3B82F6; }
.canvas-node__channel {
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: 6px;
}
.canvas-node__name { font-size: 13px; font-weight: 600; color: #111827; }
.canvas-node__delay { font-size: 11px; color: #6B7280; margin-top: 4px; }

/* Segment Row */
.segment-row {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 16px;
  border-bottom: 1px solid #E5E7EB;
  font-size: 14px;
  cursor: pointer;
  transition: background 0.08s;
}
.segment-row:hover { background: #F9FAFB; }
.segment-name { flex: 1; font-weight: 500; color: #111827; }
.segment-count { font-size: 13px; color: #6B7280; font-weight: 500; }

/* Stat Badge */
.stat-badge {
  display: inline-block;
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 600;
}
.stat-badge--positive { background: #ECFDF5; color: #065F46; }
.stat-badge--negative { background: #FEF2F2; color: #991B1B; }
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
| `--radius-lg` | `8px` | Cards, nodes |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 2px 6px rgba(0,0,0,0.06); }
.shadow-hover { box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
.shadow-modal { box-shadow: 0 12px 40px rgba(0,0,0,0.12); }
```

## 7. Do's and Don'ts
**Do:**
- Color-code channels: email=blue, push=purple, SMS=green, in-app=amber
- Campaign canvas nodes show channel color in the type label
- Segment counts use muted secondary text — a supporting stat, not a headline
- Status badges (sent/paused/draft) use pill shapes with semantic backgrounds

**Don't:**
- Don't use dark backgrounds — Braze is a bright, enterprise dashboard
- Don't mix channel colors — each has a fixed assignment
- Don't omit send/open/click metrics on campaign cards

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Campaign list; canvas hidden |
| Tablet | 768px | Compact sidebar + campaign list |
| Desktop | 1024px | Sidebar + campaigns + detail |
| Wide | 1440px | Full canvas + side panel |

## 9. Agent Prompt Guide
```
You are designing for Braze — enterprise customer engagement platform.
Use a white background (#FFFFFF) with light gray surfaces (#F9FAFB) for sidebar and panels.
Cobalt blue (#3B82F6) is the primary brand color — CTAs, links, active states, email channel.
Channels are color-coded: email (blue), push (purple #8B5CF6), SMS (green #10B981), in-app (amber #F59E0B).
Campaign canvas nodes show channel type in its color, with a node name and delay info below.
Channel tags are pill-shaped with a tinted background matching the channel color.
Tone is enterprise-professional, marketing-data-first, and multi-channel-focused.
```
