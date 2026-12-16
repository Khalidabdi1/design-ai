# WordPress Design System
> Open-source CMS with a clean editorial aesthetic — white surfaces, blue brand, and content-first block editor UI.

---

## 1. Visual Theme & Atmosphere
WordPress powers over 40% of the web. The admin interface (wp-admin) is clean and functional — white content area, light sidebar navigation, and a blue brand accent. The modern block editor (Gutenberg) embraces full-site editing with a sidebar panel system. The brand radiates accessibility and approachability, targeting bloggers, developers, and enterprise content teams alike. The tone is open, editorial, and content-first.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--wp-admin-blue` | `#2271B1` | Primary admin blue, links, focus |
| `--wp-admin-blue-dark` | `#135E96` | Hover/active |
| `--wp-admin-blue-light` | `#F0F6FC` | Blue tint backgrounds |
| `--wp-admin-bg` | `#F0F0F1` | Admin page background |
| `--wp-admin-sidebar` | `#1D2327` | Sidebar navigation |
| `--wp-admin-sidebar-active` | `#2C3338` | Sidebar hover/open |
| `--wp-admin-highlight` | `#D63638` | Notification bubbles, delete |
| `--wp-admin-card` | `#FFFFFF` | Post table, settings cards |
| `--wp-admin-border` | `#C3C4C7` | Default borders |
| `--wp-admin-text` | `#1D2327` | Primary body text |
| `--wp-admin-text-muted` | `#50575E` | Muted labels |
| `--wp-admin-text-light` | `#787C82` | Placeholders |
| `--block-bg` | `#FFFFFF` | Editor canvas |
| `--block-toolbar` | `#1E1E1E` | Block toolbar (dark) |
| `--success` | `#00A32A` | Publish success |
| `--warning` | `#DBA617` | Needs update |

## 3. Typography Rules
```css
--font-sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
--font-serif: 'Georgia', serif;
--font-mono: 'Menlo', 'Monaco', Consolas, monospace;
--font-size-xs: 11px;
--font-size-sm: 12px;
--font-size-base: 13px;
--font-size-md: 14px;
--font-size-lg: 18px;
--font-size-xl: 23px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--line-height-tight: 1.4;
--line-height-base: 1.5;
--line-height-body: 1.65;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Screen Title | 23px | 400 | 1.3 |
| Section Heading | 14px | 600 | 1.4 |
| Table Row / Body | 13px | 400 | 1.5 |
| Sidebar Nav Item | 13px | 400 | 1.4 |
| Meta / Label | 12px | 400 | 1.3 |
| Notice / Alert | 13px | 400 | 1.5 |

## 4. Component Stylings
```css
/* Primary Button */
.button-primary {
  background: #2271B1;
  color: #FFFFFF;
  border: 1px solid #2271B1;
  border-radius: 3px;
  padding: 6px 14px;
  font-size: 13px;
  font-weight: 600;
  line-height: 2;
  cursor: pointer;
  transition: background 0.1s;
}
.button-primary:hover { background: #135E96; border-color: #135E96; }
.button-primary:focus {
  outline: 2px solid #2271B1;
  outline-offset: 2px;
}

/* Admin Notice */
.notice {
  border-left: 4px solid #2271B1;
  background: #FFFFFF;
  padding: 10px 12px;
  margin: 20px 0;
  box-shadow: 0 1px 1px rgba(0,0,0,0.04);
  border-radius: 2px;
}
.notice--success { border-color: #00A32A; }
.notice--error { border-color: #D63638; }
.notice--warning { border-color: #DBA617; }
.notice p { margin: 4px 0; font-size: 13px; color: #1D2327; }

/* Post Row (table) */
.post-row {
  background: #FFFFFF;
  border-bottom: 1px solid #C3C4C7;
  font-size: 13px;
}
.post-row:hover { background: #F6F7F7; }
.post-row td { padding: 8px 10px; }
.post-title { font-size: 14px; font-weight: 600; color: #2271B1; }
.post-title:hover { text-decoration: underline; }
.post-status { font-size: 11px; font-style: italic; color: #787C82; }

/* Admin Sidebar Nav */
.admin-menu-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 12px;
  color: #E2E4E7;
  font-size: 13px;
  cursor: pointer;
  transition: background 0.1s;
  text-decoration: none;
}
.admin-menu-item:hover { background: #2C3338; color: #FFFFFF; }
.admin-menu-item--active { background: #2271B1; color: #FFFFFF; }
.admin-menu-icon { width: 20px; opacity: 0.7; flex-shrink: 0; }

/* Block Toolbar (editor) */
.block-toolbar {
  background: #1E1E1E;
  border-radius: 4px;
  display: flex;
  align-items: center;
  padding: 4px;
  gap: 2px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.3);
}
.block-toolbar-button {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 2px;
  color: #E2E4E7;
  cursor: pointer;
  transition: background 0.08s;
}
.block-toolbar-button:hover { background: rgba(255,255,255,0.1); }
.block-toolbar-button--active { background: rgba(255,255,255,0.15); }

/* Publish Panel Button */
.publish-button {
  background: #3858E9;
  color: #FFFFFF;
  border: none;
  border-radius: 2px;
  padding: 8px 16px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
}
.publish-button:hover { background: #2145E6; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--admin-sidebar-width` | `160px` | Left nav |
| `--admin-sidebar-collapsed` | `36px` | Icon-only mode |
| `--content-max-width` | `1200px` | Admin content |
| `--spacing-xs` | `4px` | Tight gaps |
| `--spacing-sm` | `8px` | Row padding |
| `--spacing-md` | `16px` | Card/section padding |
| `--spacing-lg` | `24px` | Section spacing |
| `--radius-sm` | `2px` | Buttons, notices |
| `--radius-md` | `4px` | Toolbars |

## 6. Depth & Elevation
```css
.shadow-postbox { box-shadow: 0 1px 1px rgba(0,0,0,0.04); }
.shadow-dropdown { box-shadow: 0 4px 12px rgba(0,0,0,0.12); }
.shadow-modal { box-shadow: 0 10px 32px rgba(0,0,0,0.2); }
.shadow-toolbar { box-shadow: 0 4px 12px rgba(0,0,0,0.3); }
```

## 7. Do's and Don'ts
**Do:**
- Use the dark sidebar (#1D2327) for admin navigation — it's a WordPress hallmark
- Primary admin blue (#2271B1) for links, buttons, and active states
- Admin notices use a 4px colored left border — the color signals type (blue=info, green=success, red=error, amber=warning)
- Block toolbar uses a dark (#1E1E1E) floating bar

**Don't:**
- Don't mix wp-admin blue with the editor's publish blue (#3858E9) — they're different contexts
- Don't use large border radii — WordPress is 2–4px maximum
- Don't omit accessibility focus rings — WordPress ships strict WCAG 2.1 compliance

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Full-width admin; sidebar hidden |
| Tablet | 782px | Sidebar collapses to icons |
| Desktop | 1024px | Full admin sidebar + content |
| Wide | 1440px | Wider content area |

## 9. Agent Prompt Guide
```
You are designing for WordPress — open-source CMS admin interface.
Use a light gray page background (#F0F0F1) with white card/table surfaces (#FFFFFF).
Dark sidebar (#1D2327) holds navigation — menu items use light gray text with blue active state (#2271B1).
Admin blue (#2271B1) is the primary CTA color for buttons, links, and focused inputs.
Admin notices use a 4px left border color-coded by type (blue info, green success, red error, amber warning).
Block editor toolbar is a dark floating pill (#1E1E1E) with icon buttons and a 4px border radius.
Post rows use small 2px border radius, with blue linked post titles and italic status labels.
Tone is open-source, editorial-first, accessibility-focused, and approachable.
```
