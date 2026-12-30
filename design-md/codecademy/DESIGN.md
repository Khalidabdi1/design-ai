# Codecademy Design System
> Interactive coding education platform with a clean, energetic aesthetic — white surfaces, green brand, and learn-by-doing UI.

---

## 1. Visual Theme & Atmosphere
Codecademy is one of the world's leading interactive coding education platforms, teaching programming, data science, and web development to millions of learners. The interface is clean, modern, and encouraging — white backgrounds with a vibrant green brand signal growth, progress, and achievement. The core interaction is a split-pane code editor: instructions on the left, an in-browser IDE on the right, with a terminal below. Progress indicators, XP points, and achievement badges gamify the learning journey. The tone is accessible, motivating, and approachable for beginners while remaining credible for advanced learners.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#10B981` | Brand green, CTAs, progress, active |
| `--color-primary-dark` | `#059669` | Hover/active green |
| `--color-primary-light` | `#D1FAE5` | Green tint backgrounds |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F9FAFB` | Card backgrounds, sidebars |
| `--color-bg-editor` | `#1A1D2E` | Code editor background |
| `--color-bg-terminal` | `#111827` | Terminal background |
| `--color-bg-nav` | `#FFFFFF` | Top navigation |
| `--color-border` | `#E5E7EB` | Card and input borders |
| `--color-text-primary` | `#111827` | Headings, body |
| `--color-text-secondary` | `#6B7280` | Meta, descriptions |
| `--color-text-muted` | `#9CA3AF` | Placeholders, disabled |
| `--color-text-editor` | `#E2E8F0` | Editor text |
| `--color-syntax-keyword` | `#C084FC` | Keywords (purple) |
| `--color-syntax-string` | `#86EFAC` | Strings (light green) |
| `--color-syntax-comment` | `#64748B` | Comments (gray-blue) |
| `--color-syntax-number` | `#FCD34D` | Numbers (amber) |
| `--color-xp` | `#F59E0B` | XP points, achievements |
| `--color-success` | `#10B981` | Completed, passed |
| `--color-error` | `#EF4444` | Failed test, error |
| `--color-pro` | `#8B5CF6` | Pro/premium badge |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', 'Courier New', monospace;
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
--line-height-code: 1.7;
```
| Element | Size | Weight | Font |
|---------|------|--------|------|
| Course Title | 30px | 700 | Sans |
| Section Header | 22px | 700 | Sans |
| Lesson Title | 17px | 600 | Sans |
| Body / Instructions | 15px | 400 | Sans |
| Code | 14px | 400 | Mono |
| Badge / XP | 12px | 700 | Sans |

## 4. Component Stylings
```css
/* Primary CTA Button */
.button-primary {
  background: #10B981;
  color: #FFFFFF;
  border: none;
  border-radius: 6px;
  padding: 10px 24px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s;
}
.button-primary:hover { background: #059669; }

/* Run Code Button */
.button-run {
  background: #10B981;
  color: #FFFFFF;
  border: none;
  border-radius: 6px;
  padding: 8px 20px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 6px;
}

/* Course Card */
.course-card {
  background: #FFFFFF;
  border: 1px solid #E5E7EB;
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
  transition: box-shadow 0.15s, transform 0.15s;
}
.course-card:hover {
  box-shadow: 0 8px 24px rgba(0,0,0,0.08);
  transform: translateY(-2px);
}
.course-card__cover {
  width: 100%;
  aspect-ratio: 16/9;
  display: block;
  object-fit: cover;
  background: linear-gradient(135deg, #10B981, #059669);
}
.course-card__body { padding: 16px; }
.course-card__tag {
  font-size: 11px;
  font-weight: 700;
  color: #10B981;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: 6px;
}
.course-card__title {
  font-size: 16px;
  font-weight: 600;
  color: #111827;
  margin-bottom: 6px;
}
.course-card__meta { font-size: 13px; color: #6B7280; }
.course-card__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 12px;
  padding-top: 10px;
  border-top: 1px solid #F3F4F6;
}

/* Progress Bar */
.progress-bar {
  height: 6px;
  background: #E5E7EB;
  border-radius: 100px;
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  background: #10B981;
  border-radius: 100px;
  transition: width 0.3s;
}

/* Code Editor Pane */
.editor-pane {
  background: #1A1D2E;
  font-family: 'JetBrains Mono', monospace;
  font-size: 14px;
  line-height: 1.7;
  padding: 20px;
  color: #E2E8F0;
  overflow: auto;
  flex: 1;
}
.editor-line-number {
  color: #4B5563;
  margin-right: 20px;
  user-select: none;
  min-width: 28px;
  display: inline-block;
  text-align: right;
}

/* Terminal Pane */
.terminal-pane {
  background: #111827;
  font-family: 'JetBrains Mono', monospace;
  font-size: 13px;
  line-height: 1.6;
  padding: 14px 16px;
  color: #9CA3AF;
  min-height: 100px;
}
.terminal-output { color: #E2E8F0; }
.terminal-error { color: #F87171; }
.terminal-success { color: #86EFAC; }
.terminal-prompt { color: #10B981; }

/* XP Badge */
.xp-badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 3px 10px;
  border-radius: 100px;
  background: #FEF3C7;
  color: #B45309;
  font-size: 12px;
  font-weight: 700;
}

/* Pro Badge */
.pro-badge {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 4px;
  background: #EDE9FE;
  color: #7C3AED;
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

/* Lesson Sidebar Step */
.lesson-step {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 12px;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.08s;
}
.lesson-step:hover { background: #F3F4F6; }
.lesson-step--active { background: #D1FAE5; }
.lesson-step__dot {
  width: 20px; height: 20px;
  border-radius: 50%;
  border: 2px solid #D1D5DB;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}
.lesson-step--complete .lesson-step__dot {
  background: #10B981;
  border-color: #10B981;
  color: #FFFFFF;
  font-size: 12px;
}
.lesson-step__label { font-size: 13px; color: #374151; }
.lesson-step--active .lesson-step__label { font-weight: 600; color: #065F46; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Tag gaps |
| `--spacing-sm` | `8px` | Card meta |
| `--spacing-md` | `16px` | Card padding |
| `--spacing-lg` | `24px` | Section gaps |
| `--spacing-xl` | `48px` | Page gutter |
| `--editor-min-height` | `400px` | Code editor pane |
| `--sidebar-width` | `280px` | Lesson navigation |
| `--radius-md` | `6px` | Buttons, chips |
| `--radius-lg` | `12px` | Cards |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 1px 3px rgba(0,0,0,0.06); }
.shadow-hover { box-shadow: 0 8px 24px rgba(0,0,0,0.08); }
.shadow-modal { box-shadow: 0 16px 48px rgba(0,0,0,0.12); }
```

## 7. Do's and Don'ts
**Do:**
- Progress bars are always green (#10B981) on a light gray track
- Completed lesson steps have a green filled circle with a white checkmark
- The code editor pane is always dark (#1A1D2E) even on a white-background page
- XP and achievement badges use amber tones; Pro badges use purple

**Don't:**
- Don't use a dark background for the marketing or course catalog pages
- Don't use the green brand color on error states — it's reserved for success/progress
- Don't skip the split-pane layout for lesson views — it's the core Codecademy experience

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column; editor stacks below instructions |
| Tablet | 768px | 2-column course grid |
| Desktop | 1024px | Split-pane lesson view (instructions + editor) |
| Wide | 1440px | Full 3-column catalog + wider editor |

## 9. Agent Prompt Guide
```
You are designing for Codecademy — interactive coding education platform.
Use a white background (#FFFFFF) with light gray surfaces (#F9FAFB) for cards and sidebars.
Brand green (#10B981) is the primary color — CTA buttons, progress bar fills, active lesson steps, completed checkmarks, and course category labels.
The code editor pane is always dark (#1A1D2E) with light text (#E2E8F0) and a monospace font (JetBrains Mono). The terminal below it is near-black (#111827).
Progress bars are thin (6px), green on gray, with rounded ends.
Lesson sidebar steps show a circle indicator: empty (not started), green-filled with checkmark (complete), or highlighted with green tint (active).
Course cards show a 16:9 colored cover, subject tag (11px uppercase green), course title, and a progress bar in the footer.
XP badges are amber-tinted pills; Pro badges are small purple chips.
Tone is beginner-encouraging, education-structured, interactive-coding, gamified-progress, and clean-modern.
```
