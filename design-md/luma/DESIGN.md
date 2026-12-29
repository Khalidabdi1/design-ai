# Luma Design System
> Event discovery and management platform with a clean, modern aesthetic — white surfaces, purple brand gradient, and community-first UI.

---

## 1. Visual Theme & Atmosphere
Luma (lu.ma) is a modern event hosting and discovery platform used by tech communities, startups, conferences, and creators. The design is clean, minimal, and premium — white backgrounds, generous whitespace, and a distinctive purple brand gradient. Event covers dominate the visual language: colorful, full-bleed images in card format. The UI is elegant and community-forward, feeling simultaneously personal and professional. The tone is vibrant, modern, and community-driven.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-brand-start` | `#7C3AED` | Gradient start (violet) |
| `--color-brand-end` | `#4F46E5` | Gradient end (indigo) |
| `--color-brand-gradient` | `linear-gradient(135deg, #7C3AED, #4F46E5)` | Brand gradient |
| `--color-primary` | `#6D28D9` | Primary purple, links, active |
| `--color-primary-dark` | `#5B21B6` | Hover/active |
| `--color-primary-light` | `#EDE9FE` | Purple tint backgrounds |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F9F9FB` | App background, card bg |
| `--color-bg-hover` | `#F4F3FF` | Hovered list items |
| `--color-border` | `#E8E8F0` | Default borders |
| `--color-border-focus` | `#7C3AED` | Focused input border |
| `--color-text-primary` | `#111118` | Headings, body text |
| `--color-text-secondary` | `#6B6B82` | Date, location, meta |
| `--color-text-muted` | `#B0B0C4` | Placeholders |
| `--color-going` | `#22C55E` | RSVP confirmed |
| `--color-waitlist` | `#F59E0B` | Waitlist |
| `--color-sold-out` | `#9CA3AF` | Sold out |
| `--color-free` | `#22C55E` | Free event label |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 13px;
--font-size-base: 15px;
--font-size-md: 17px;
--font-size-lg: 22px;
--font-size-xl: 30px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.3;
--line-height-base: 1.5;
--line-height-body: 1.65;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Event Title (hero) | 30px | 700 | 1.25 |
| Section Header | 22px | 700 | 1.3 |
| Event Card Name | 15px | 600 | 1.35 |
| Event Meta (date, loc) | 13px | 400 | 1.4 |
| Body / Description | 15px | 400 | 1.65 |
| Badge | 11px | 600 | 1.2 |

## 4. Component Stylings
```css
/* CTA Button — RSVP */
.button-rsvp {
  background: linear-gradient(135deg, #7C3AED, #4F46E5);
  color: #FFFFFF;
  border: none;
  border-radius: 8px;
  padding: 12px 28px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  transition: opacity 0.15s;
  width: 100%;
  text-align: center;
}
.button-rsvp:hover { opacity: 0.9; }

/* Event Card */
.event-card {
  background: #FFFFFF;
  border: 1px solid #E8E8F0;
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
  transition: box-shadow 0.15s, transform 0.15s;
}
.event-card:hover {
  box-shadow: 0 8px 24px rgba(0,0,0,0.1);
  transform: translateY(-2px);
}
.event-card__cover {
  width: 100%;
  aspect-ratio: 16/9;
  object-fit: cover;
  display: block;
  background: linear-gradient(135deg, #7C3AED, #4F46E5);
}
.event-card__body { padding: 14px 16px; }
.event-card__date {
  font-size: 11px;
  font-weight: 700;
  color: #7C3AED;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: 4px;
}
.event-card__name {
  font-size: 15px;
  font-weight: 600;
  color: #111118;
  margin-bottom: 6px;
  line-height: 1.35;
}
.event-card__location {
  font-size: 12px;
  color: #6B6B82;
  display: flex;
  align-items: center;
  gap: 4px;
  margin-bottom: 10px;
}
.event-card__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.event-card__attendees {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: #6B6B82;
}
.attendee-avatars {
  display: flex;
}
.attendee-avatar {
  width: 22px; height: 22px;
  border-radius: 50%;
  border: 2px solid #FFFFFF;
  margin-left: -6px;
  object-fit: cover;
  background: #EDE9FE;
}
.attendee-avatar:first-child { margin-left: 0; }

/* Price / Status Badge */
.event-badge {
  display: inline-flex;
  padding: 3px 10px;
  border-radius: 100px;
  font-size: 11px;
  font-weight: 700;
}
.event-badge--free { background: #DCFCE7; color: #15803D; }
.event-badge--paid { background: #EDE9FE; color: #6D28D9; }
.event-badge--waitlist { background: #FEF3C7; color: #B45309; }
.event-badge--soldout { background: #F3F4F6; color: #6B7280; }

/* Host Row */
.host-row {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 0;
}
.host-avatar {
  width: 36px; height: 36px;
  border-radius: 50%;
  object-fit: cover;
  background: #EDE9FE;
  flex-shrink: 0;
}
.host-name { font-size: 14px; font-weight: 600; color: #111118; }
.host-title { font-size: 12px; color: #6B6B82; }

/* Calendar Date Block */
.date-block {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 44px;
  flex-shrink: 0;
}
.date-block__month {
  font-size: 10px;
  font-weight: 700;
  color: #7C3AED;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}
.date-block__day { font-size: 24px; font-weight: 700; color: #111118; line-height: 1.1; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Avatar stacking gap |
| `--spacing-sm` | `8px` | Card meta spacing |
| `--spacing-md` | `16px` | Card padding |
| `--spacing-lg` | `24px` | Section gaps |
| `--spacing-xl` | `48px` | Page gutter |
| `--max-width` | `960px` | Page content max width |
| `--radius-md` | `8px` | Buttons |
| `--radius-lg` | `12px` | Event cards |
| `--radius-pill` | `100px` | Status badges |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 2px 8px rgba(0,0,0,0.06); }
.shadow-hover { box-shadow: 0 8px 24px rgba(0,0,0,0.1); }
.shadow-modal { box-shadow: 0 16px 48px rgba(0,0,0,0.12); }
```

## 7. Do's and Don'ts
**Do:**
- Event date in cards is 11px uppercase purple — it's the first thing to scan
- Attendee avatar stacks overlap with a white border and negative margin
- Status badges are pill-shaped: green (free), purple (paid), amber (waitlist), gray (sold out)
- The RSVP button spans full width in event pages and uses the brand gradient

**Don't:**
- Don't use a dark background — Luma is a bright, community-friendly platform
- Don't omit the event cover image — it's the primary visual for each event
- Don't use the purple gradient for anything other than primary CTAs and covers

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column event list |
| Tablet | 768px | 2-column event grid |
| Desktop | 1024px | 3-column event grid |
| Wide | 1440px | 3–4 columns with max-width constraint |

## 9. Agent Prompt Guide
```
You are designing for Luma (lu.ma) — event hosting and discovery platform.
Use a white background (#FFFFFF) with light gray page surface (#F9F9FB).
Brand gradient is violet (#7C3AED) → indigo (#4F46E5); use it on the RSVP button and event covers.
Event cards show a 16:9 cover image, then date (11px uppercase purple), event name (15px bold), location (12px gray), and stacked attendee avatars.
Status badges are pill-shaped: green/DCFCE7 (free), purple/EDE9FE (paid), amber/FEF3C7 (waitlist), gray (sold out).
Attendee avatars stack with negative left margin and a white border.
Calendar date blocks show month (10px uppercase purple) + day (24px bold dark) for quick scanning.
Tone is community-modern, event-forward, clean-minimal, vibrant-purple, and approachable.
```
