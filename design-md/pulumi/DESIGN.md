# Pulumi Design System
> Infrastructure as code platform with a modern dark aesthetic — deep navy surfaces, coral-orange brand, and cloud-infrastructure-first UI.

---

## 1. Visual Theme & Atmosphere
Pulumi lets teams define, deploy, and manage cloud infrastructure using familiar programming languages. The brand is bold and modern — a coral-orange accent pops against dark navy surfaces, signaling innovation and developer-friendliness in a space dominated by YAML. The primary interfaces are the documentation, the Pulumi Cloud console (stacks, deployments, resources), and code examples. The design is technical but approachable, targeting engineers who prefer code over config.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#F76C6C` | Brand coral-orange, CTAs |
| `--color-primary-dark` | `#D94B4B` | Hover/active |
| `--color-gradient` | `linear-gradient(135deg, #F76C6C, #F5A623)` | Brand gradient hero |
| `--color-bg-base` | `#0D1526` | App/page background |
| `--color-bg-sidebar` | `#0A1020` | Left nav |
| `--color-bg-card` | `#152035` | Cards, panels |
| `--color-bg-code` | `#080F1C` | Code blocks |
| `--color-bg-elevated` | `#1A2A42` | Modals, dropdowns |
| `--color-border` | `#1E3050` | Default borders |
| `--color-text-primary` | `#E8EDF5` | Headings, body text |
| `--color-text-secondary` | `#7898B8` | Labels, meta |
| `--color-text-muted` | `#3A5070` | Placeholders, disabled |
| `--color-stack-green` | `#22C55E` | Healthy stack |
| `--color-stack-red` | `#F87171` | Failed stack |
| `--color-stack-yellow` | `#FBBF24` | Update in progress |
| `--color-success` | `#22C55E` | Deployed, running |
| `--color-error` | `#F87171` | Failed, error |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;
--font-size-xs: 11px;
--font-size-sm: 13px;
--font-size-base: 14px;
--font-size-md: 16px;
--font-size-lg: 20px;
--font-size-xl: 26px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.3;
--line-height-base: 1.5;
--line-height-code: 1.65;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Console Title | 26px | 700 | 1.25 |
| Section Header | 16px | 600 | 1.4 |
| Stack Name | 15px | 600 | 1.4 |
| Body / Labels | 14px | 400 | 1.5 |
| Code | 12px | 400 | 1.65 |
| Metric Value | 24px | 700 | 1.2 |

## 4. Component Stylings
```css
/* CTA Button */
.button-primary {
  background: #F76C6C;
  color: #FFFFFF;
  border: none;
  border-radius: 8px;
  padding: 10px 22px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s;
}
.button-primary:hover { background: #D94B4B; }

/* Stack Card */
.stack-card {
  background: #152035;
  border: 1px solid #1E3050;
  border-radius: 10px;
  padding: 18px 20px;
  cursor: pointer;
  transition: border-color 0.15s;
}
.stack-card:hover { border-color: #F76C6C; }
.stack-card__header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
}
.stack-card__name { font-size: 15px; font-weight: 600; color: #E8EDF5; }
.stack-card__meta { font-size: 12px; color: #7898B8; margin-top: 4px; }
.stack-card__stats {
  display: flex;
  gap: 16px;
  margin-top: 14px;
}
.stack-stat__value { font-size: 20px; font-weight: 700; color: #E8EDF5; }
.stack-stat__label { font-size: 11px; color: #7898B8; text-transform: uppercase; letter-spacing: 0.05em; }

/* Stack Status Badge */
.stack-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 10px;
  border-radius: 100px;
  font-size: 12px;
  font-weight: 600;
}
.stack-badge--healthy { background: rgba(34,197,94,0.12); color: #22C55E; }
.stack-badge--failed { background: rgba(248,113,113,0.12); color: #F87171; }
.stack-badge--updating { background: rgba(251,191,36,0.12); color: #FBBF24; }
.stack-status-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: currentColor;
}

/* Code Block */
.code-block {
  background: #080F1C;
  border: 1px solid #1E3050;
  border-radius: 10px;
  overflow: hidden;
}
.code-block__header {
  background: #152035;
  padding: 8px 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid #1E3050;
}
.code-block__lang {
  font-size: 11px;
  font-weight: 600;
  color: #F76C6C;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-family: var(--font-mono);
}
.code-block__body {
  padding: 20px;
  font-family: var(--font-mono);
  font-size: 12px;
  color: #E8EDF5;
  line-height: 1.65;
  overflow-x: auto;
}

/* Resource Row */
.resource-row {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 16px;
  border-bottom: 1px solid #1A2A42;
  font-size: 13px;
  cursor: pointer;
  transition: background 0.08s;
}
.resource-row:hover { background: #1A2A42; }
.resource-type {
  font-size: 11px;
  color: #7898B8;
  font-family: var(--font-mono);
  flex-shrink: 0;
  width: 180px;
}
.resource-name { color: #E8EDF5; flex: 1; font-family: var(--font-mono); }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Tight gaps |
| `--spacing-sm` | `8px` | Card element spacing |
| `--spacing-md` | `16px` | Section padding |
| `--spacing-lg` | `24px` | Card gaps |
| `--spacing-xl` | `40px` | Page gutter |
| `--sidebar-width` | `240px` | Left navigation |
| `--radius-md` | `8px` | Buttons |
| `--radius-lg` | `10px` | Cards, code blocks |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 2px 8px rgba(0,0,0,0.5); }
.shadow-modal { box-shadow: 0 16px 48px rgba(0,0,0,0.7); }
.shadow-dropdown { box-shadow: 0 8px 24px rgba(0,0,0,0.6); }
```

## 7. Do's and Don'ts
**Do:**
- Use coral (#F76C6C) for the primary CTA and hero gradient moments
- Stack status badges use a dot + label: green (healthy), red (failed), amber (updating)
- Code blocks show the language in coral at the header
- Resource types appear in muted monospace — supporting, not primary

**Don't:**
- Don't use coral for error states — it's a brand color; use red (#F87171)
- Don't omit the resource count from stack cards
- Don't use a light background — Pulumi targets developers who prefer dark mode

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Stack list; resource tree hidden |
| Tablet | 768px | Compact sidebar + stacks |
| Desktop | 1024px | Sidebar + stacks + detail |
| Wide | 1440px | Full console + resource panel |

## 9. Agent Prompt Guide
```
You are designing for Pulumi — infrastructure as code platform.
Use a deep navy background (#0D1526) with card surfaces at #152035.
Coral (#F76C6C) is the brand color — CTA buttons, code block headers, hover borders.
Stack cards show stack name, status badge, resource count, and last update time.
Status badges are pill-shaped with a dot indicator: green (healthy), red (failed), amber (updating).
Code blocks have a dark background with a coral language label header; use monospace throughout.
Resource rows list resource type (muted monospace) and resource name side by side.
Tone is developer-modern, cloud-forward, code-first, and infrastructure-native.
```
