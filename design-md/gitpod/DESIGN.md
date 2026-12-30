# Gitpod Design System
> Cloud development environment platform with a clean, developer-first aesthetic — dark surfaces, orange brand, and IDE-ready-workspace UI.

---

## 1. Visual Theme & Atmosphere
Gitpod is a cloud-based development environment (CDE) platform that spins up pre-configured, ephemeral workspaces directly from a Git repository. The design is developer-focused: dark surfaces that mirror IDE aesthetics, a warm orange brand that signals speed and energy, and a clean, structured dashboard for managing workspaces. The UI is functional-minimal — no decorative chrome, just workspace cards, activity logs, and configuration UIs. The tone is developer-pragmatic, fast, and cloud-native.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#FF8A00` | Brand orange, CTAs, active |
| `--color-primary-dark` | `#E07000` | Hover/active |
| `--color-primary-light` | `rgba(255,138,0,0.12)` | Orange tint backgrounds |
| `--color-bg-base` | `#1A1A1A` | App background |
| `--color-bg-nav` | `#141414` | Top navigation |
| `--color-bg-card` | `#222222` | Workspace cards |
| `--color-bg-elevated` | `#2A2A2A` | Hover states, modals |
| `--color-bg-panel` | `#1E1E1E` | Sidebar, settings panels |
| `--color-bg-input` | `#2A2A2A` | Input backgrounds |
| `--color-border` | `#333333` | Panel borders |
| `--color-border-focus` | `#FF8A00` | Focused input borders |
| `--color-text-primary` | `#EDEDED` | Headings, body text |
| `--color-text-secondary` | `#888888` | Meta, timestamps |
| `--color-text-muted` | `#555555` | Placeholders, disabled |
| `--color-status-running` | `#22C55E` | Running workspace |
| `--color-status-stopped` | `#888888` | Stopped workspace |
| `--color-status-starting` | `#FF8A00` | Starting / loading |
| `--color-status-error` | `#EF4444` | Error state |
| `--color-success` | `#22C55E` | Success, online |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;
--font-size-xs: 11px;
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
--line-height-code: 1.6;
```
| Element | Size | Weight | Font |
|---------|------|--------|------|
| Page Title | 28px | 700 | Sans |
| Workspace Name | 15px | 600 | Sans |
| Repository URL | 13px | 400 | Mono |
| Meta / Timestamp | 12px | 400 | Sans |
| Status Badge | 11px | 600 | Sans |
| Log Output | 12px | 400 | Mono |

## 4. Component Stylings
```css
/* New Workspace Button */
.button-primary {
  background: #FF8A00;
  color: #FFFFFF;
  border: none;
  border-radius: 6px;
  padding: 10px 22px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 7px;
  transition: background 0.15s;
}
.button-primary:hover { background: #E07000; }

/* Open Workspace Button */
.button-open {
  background: rgba(255,138,0,0.1);
  color: #FF8A00;
  border: 1px solid rgba(255,138,0,0.3);
  border-radius: 6px;
  padding: 7px 16px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.1s;
}
.button-open:hover { background: rgba(255,138,0,0.18); }

/* Workspace Card */
.workspace-card {
  background: #222222;
  border: 1px solid #333333;
  border-radius: 10px;
  padding: 16px 20px;
  display: flex;
  align-items: flex-start;
  gap: 16px;
  cursor: pointer;
  transition: border-color 0.15s, box-shadow 0.15s;
}
.workspace-card:hover {
  border-color: #FF8A00;
  box-shadow: 0 0 0 1px rgba(255,138,0,0.2);
}
.workspace-icon {
  width: 40px; height: 40px;
  border-radius: 8px;
  background: #2A2A2A;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
}
.workspace-info { flex: 1; min-width: 0; }
.workspace-name {
  font-size: 15px;
  font-weight: 600;
  color: #EDEDED;
  margin-bottom: 4px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.workspace-repo {
  font-size: 12px;
  font-family: 'JetBrains Mono', monospace;
  color: #888888;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.workspace-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

/* Status Indicator */
.status-dot {
  width: 8px; height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}
.status-dot--running { background: #22C55E; }
.status-dot--stopped { background: #888888; }
.status-dot--starting {
  background: #FF8A00;
  animation: pulse 1.5s ease-in-out infinite;
}
.status-dot--error { background: #EF4444; }

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}

/* Status Badge */
.status-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 2px 8px;
  border-radius: 100px;
  font-size: 11px;
  font-weight: 600;
}
.status-badge--running { background: rgba(34,197,94,0.12); color: #22C55E; }
.status-badge--stopped { background: rgba(136,136,136,0.12); color: #888888; }
.status-badge--starting { background: rgba(255,138,0,0.12); color: #FF8A00; }
.status-badge--error { background: rgba(239,68,68,0.12); color: #EF4444; }

/* Log Output */
.log-panel {
  background: #141414;
  border: 1px solid #333333;
  border-radius: 8px;
  padding: 14px 16px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  line-height: 1.6;
  color: #888888;
  overflow: auto;
  max-height: 300px;
}
.log-line--success { color: #22C55E; }
.log-line--error { color: #EF4444; }
.log-line--info { color: #60A5FA; }
.log-line--warning { color: #FBBF24; }
.log-timestamp { color: #555555; margin-right: 8px; }

/* Input Field */
.input-field {
  background: #2A2A2A;
  border: 1px solid #333333;
  border-radius: 6px;
  padding: 9px 14px;
  font-size: 14px;
  color: #EDEDED;
  font-family: var(--font-sans);
  width: 100%;
  box-sizing: border-box;
  transition: border-color 0.15s;
}
.input-field::placeholder { color: #555555; }
.input-field:focus {
  outline: none;
  border-color: #FF8A00;
  box-shadow: 0 0 0 3px rgba(255,138,0,0.12);
}

/* Sidebar Nav */
.sidebar-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 14px;
  border-radius: 6px;
  font-size: 14px;
  color: #888888;
  cursor: pointer;
  margin: 2px 8px;
  transition: background 0.08s, color 0.08s;
}
.sidebar-item:hover { background: #2A2A2A; color: #EDEDED; }
.sidebar-item--active { background: rgba(255,138,0,0.1); color: #FF8A00; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Badge gaps |
| `--spacing-sm` | `8px` | Card meta |
| `--spacing-md` | `16px` | Card padding |
| `--spacing-lg` | `24px` | Section gaps |
| `--spacing-xl` | `40px` | Page gutter |
| `--sidebar-width` | `200px` | Navigation |
| `--radius-md` | `6px` | Buttons, inputs |
| `--radius-lg` | `10px` | Workspace cards |

## 6. Depth & Elevation
```css
.shadow-card-hover { box-shadow: 0 0 0 1px rgba(255,138,0,0.2); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.6); }
```

## 7. Do's and Don'ts
**Do:**
- Workspace cards get an orange border glow on hover — not a shadow, a colored border
- Status dots pulse when a workspace is starting up
- Repository URLs in workspace cards use monospace font
- Log output uses a darker near-black background with colored log-level text

**Don't:**
- Don't use a light background — Gitpod is a developer-dark platform
- Don't use orange for error states — it's the primary brand/loading color; use red for errors
- Don't add decorative chrome — the UI is functional and developer-pragmatic

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column workspace list; sidebar hidden |
| Tablet | 768px | 2-column grid + collapsible sidebar |
| Desktop | 1024px | Sidebar + workspace list |
| Wide | 1440px | Full sidebar + wider workspace grid |

## 9. Agent Prompt Guide
```
You are designing for Gitpod — cloud development environment platform.
Use a dark background (#1A1A1A) with workspace card surfaces at #222222 and sidebar at #1E1E1E.
Brand orange (#FF8A00) is the primary color — CTA buttons, active sidebar items, starting-state badges, focused input borders, and card hover border glow.
Workspace cards show an icon, workspace name (bold), repository URL (monospace gray), and an action button. On hover: orange border highlight (not a shadow).
Status indicators: green (running), gray (stopped), pulsing orange (starting), red (error) — both as a 8px dot and as a tinted pill badge.
Log output panels use near-black (#141414) background with monospace text, color-coded by level (green success, red error, blue info, amber warning).
Repository URLs in workspace cards always render in monospace font.
Tone is developer-pragmatic, cloud-IDE-dark, fast-workspace, functional-minimal, and orange-energetic.
```
