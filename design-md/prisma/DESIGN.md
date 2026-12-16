# Prisma Design System
> Next-generation ORM with a minimal dark aesthetic — deep surfaces, teal brand accent, and developer-documentation-first UI.

---

## 1. Visual Theme & Atmosphere
Prisma is a next-generation Node.js and TypeScript ORM. The brand is minimal and developer-focused — a clean dark documentation site with a distinctive teal accent. The primary interface is the docs: schema snippets, query examples, and migration guides. The Prisma Studio GUI adds a table-based database browser. The design communicates precision and type-safety — every surface is deliberate, uncluttered, and code-forward.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#16A394` | Brand teal, CTAs, active states |
| `--color-primary-dark` | `#0D7A6E` | Hover/active |
| `--color-primary-dim` | `rgba(22,163,148,0.12)` | Highlight backgrounds |
| `--color-bg-base` | `#1A1A2E` | Page background |
| `--color-bg-sidebar` | `#131323` | Docs sidebar |
| `--color-bg-card` | `#22223A` | Cards, panels |
| `--color-bg-code` | `#0D0D1A` | Code blocks |
| `--color-bg-elevated` | `#2A2A44` | Modals, dropdowns |
| `--color-border` | `#30304A` | Default borders |
| `--color-text-primary` | `#E8E8F0` | Headings, body text |
| `--color-text-secondary` | `#8080A0` | Labels, meta |
| `--color-text-muted` | `#484868` | Placeholders, disabled |
| `--color-model` | `#16A394` | Prisma model names |
| `--color-field-type` | `#818CF8` | Field type annotations |
| `--color-relation` | `#F472B6` | Relation fields |
| `--color-success` | `#22C55E` | Migration success |
| `--color-error` | `#F87171` | Schema error |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;
--font-size-xs: 11px;
--font-size-sm: 13px;
--font-size-base: 15px;
--font-size-md: 17px;
--font-size-h3: 20px;
--font-size-h2: 24px;
--font-size-h1: 32px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.3;
--line-height-base: 1.6;
--line-height-body: 1.75;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| H1 / Hero | 32px | 700 | 1.25 |
| H2 | 24px | 700 | 1.3 |
| H3 | 20px | 600 | 1.35 |
| Body / Docs | 15px | 400 | 1.75 |
| Sidebar Label | 13px | 400 | 1.5 |
| Code | 13px | 400 | 1.65 |

## 4. Component Stylings
```css
/* CTA Button */
.button-primary {
  background: #16A394;
  color: #FFFFFF;
  border: none;
  border-radius: 6px;
  padding: 10px 22px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s;
}
.button-primary:hover { background: #0D7A6E; }

/* Schema Block */
.schema-block {
  background: #0D0D1A;
  border: 1px solid #30304A;
  border-radius: 10px;
  overflow: hidden;
  margin: 20px 0;
}
.schema-block__header {
  background: #22223A;
  padding: 8px 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid #30304A;
}
.schema-block__lang {
  font-size: 11px;
  font-weight: 700;
  color: #16A394;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-family: var(--font-mono);
}
.schema-block__body {
  padding: 20px;
  font-family: var(--font-mono);
  font-size: 13px;
  color: #E8E8F0;
  line-height: 1.65;
  overflow-x: auto;
}
/* Prisma Schema Syntax */
.schema-keyword { color: #16A394; font-weight: 600; }
.schema-model { color: #16A394; font-weight: 700; }
.schema-field-name { color: #E8E8F0; }
.schema-field-type { color: #818CF8; }
.schema-relation { color: #F472B6; }
.schema-string { color: #98C379; }
.schema-comment { color: #484868; font-style: italic; }

/* Studio Table */
.studio-table { width: 100%; border-collapse: collapse; font-size: 13px; }
.studio-table th {
  background: #22223A;
  border-bottom: 1px solid #30304A;
  padding: 10px 16px;
  font-size: 11px;
  font-weight: 600;
  color: #8080A0;
  text-align: left;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  font-family: var(--font-mono);
}
.studio-table td {
  padding: 10px 16px;
  color: #E8E8F0;
  border-bottom: 1px solid #22223A;
  font-family: var(--font-mono);
}
.studio-table tr:hover td { background: #22223A; }
.studio-table td.null { color: #484868; font-style: italic; }
.studio-table td.relation { color: #16A394; }

/* Model Chip */
.model-chip {
  display: inline-flex;
  align-items: center;
  padding: 2px 8px;
  border-radius: 4px;
  background: rgba(22,163,148,0.1);
  color: #16A394;
  font-size: 12px;
  font-weight: 600;
  font-family: var(--font-mono);
}

/* Sidebar Item */
.sidebar-item {
  display: block;
  padding: 5px 14px;
  border-radius: 6px;
  font-size: 13px;
  color: #8080A0;
  text-decoration: none;
  transition: background 0.08s, color 0.08s;
}
.sidebar-item:hover { color: #E8E8F0; background: #22223A; }
.sidebar-item--active { color: #16A394; background: rgba(22,163,148,0.08); }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--docs-max-width` | `740px` | Documentation content |
| `--sidebar-width` | `260px` | Left documentation nav |
| `--spacing-xs` | `4px` | Inline gaps |
| `--spacing-sm` | `8px` | Sidebar item spacing |
| `--spacing-md` | `16px` | Section padding |
| `--spacing-lg` | `24px` | Block spacing |
| `--spacing-xl` | `40px` | Page gutter |
| `--radius-md` | `6px` | Buttons, chips |
| `--radius-lg` | `10px` | Schema blocks |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 2px 8px rgba(0,0,0,0.5); }
.shadow-modal { box-shadow: 0 16px 48px rgba(0,0,0,0.7); }
.shadow-dropdown { box-shadow: 0 8px 24px rgba(0,0,0,0.6); }
```

## 7. Do's and Don'ts
**Do:**
- Use teal (#16A394) for model names, keywords, CTAs, and active sidebar items
- Field types appear in indigo (#818CF8), relation fields in pink (#F472B6)
- Schema blocks use a header with "PRISMA" language label in teal
- Prisma Studio table uses monospace font throughout

**Don't:**
- Don't use a light background — Prisma is a developer dark-mode tool
- Don't omit monospace font for schema and table content
- Don't abbreviate model names in the schema viewer

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Full-width docs; sidebar hidden |
| Tablet | 768px | Collapsible sidebar + docs |
| Desktop | 1024px | Sidebar + documentation |
| Wide | 1440px | Sidebar + docs + TOC |

## 9. Agent Prompt Guide
```
You are designing for Prisma — next-generation TypeScript ORM.
Use a deep dark background (#1A1A2E) with darker sidebar (#131323) and code blocks (#0D0D1A).
Teal (#16A394) is the brand color — model names in schema, keywords, active sidebar, CTA button.
Schema blocks have a header with "PRISMA" in teal; field types appear in indigo (#818CF8), relations in pink (#F472B6).
Prisma Studio table uses monospace font with dark header row; null values appear in muted italic.
Sidebar links are gray by default, turning teal with a soft teal background when active.
Tone is developer-precise, type-safe-forward, documentation-first, and minimal-dark.
```
