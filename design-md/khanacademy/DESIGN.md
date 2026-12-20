# Khan Academy Design System
> Free education platform with a clean, approachable aesthetic — white surfaces, teal brand, and mastery-learning-first UI.

---

## 1. Visual Theme & Atmosphere
Khan Academy is a free, nonprofit education platform serving K–12 students, teachers, and lifelong learners worldwide. The interface is clean, friendly, and distraction-free — white backgrounds with a distinctive teal accent and warm, motivating content. The UI is organized around mastery: skill trees, progress bars, and achievement badges encourage learners to advance step by step. The tone is accessible, inclusive, and empowering.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#14BF96` | Brand teal, CTAs, links |
| `--color-primary-dark` | `#0E9E7E` | Hover/active |
| `--color-primary-light` | `#E8F9F5` | Teal tint backgrounds |
| `--color-bg-base` | `#FFFFFF` | Page background |
| `--color-bg-surface` | `#F7F8FA` | Sidebar, cards |
| `--color-bg-hover` | `#F0F4F9` | Hovered list items |
| `--color-border` | `#E8ECF0` | Default borders |
| `--color-border-strong` | `#C6CDD5` | Input borders |
| `--color-text-primary` | `#21242C` | Headings, body text |
| `--color-text-secondary` | `#626972` | Labels, description text |
| `--color-text-muted` | `#9EA5AD` | Placeholders |
| `--color-mastered` | `#14BF96` | Mastered skill |
| `--color-practiced` | `#1865F2` | Practiced/familiar skill |
| `--color-attempted` | `#E07D10` | Attempted/needs work |
| `--color-not-started` | `#D6DAE0` | Not started |
| `--color-success` | `#14BF96` | Correct answer, earned |
| `--color-error` | `#D92916` | Incorrect answer |
| `--color-energy-point` | `#E0A500` | Energy points (gamification) |

## 3. Typography Rules
```css
--font-sans: 'Lato', -apple-system, BlinkMacSystemFont, sans-serif;
--font-serif: 'Libre Baskerville', Georgia, serif;
--font-size-xs: 11px;
--font-size-sm: 13px;
--font-size-base: 15px;
--font-size-md: 17px;
--font-size-lg: 22px;
--font-size-xl: 28px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-bold: 700;
--font-weight-black: 900;
--line-height-tight: 1.3;
--line-height-base: 1.6;
--line-height-body: 1.75;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Course Title | 28px | 700 | 1.25 |
| Section Header | 22px | 700 | 1.3 |
| Skill / Exercise | 17px | 700 | 1.4 |
| Body / Instructions | 15px | 400 | 1.75 |
| Sidebar Label | 13px | 500 | 1.4 |
| Badge Label | 11px | 700 | 1.2 |

## 4. Component Stylings
```css
/* CTA Button */
.button-primary {
  background: #14BF96;
  color: #FFFFFF;
  border: none;
  border-radius: 4px;
  padding: 10px 24px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s;
}
.button-primary:hover { background: #0E9E7E; }

/* Mastery Level Dot */
.mastery-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  flex-shrink: 0;
}
.mastery-dot--mastered { background: #14BF96; }
.mastery-dot--practiced { background: #1865F2; }
.mastery-dot--attempted { background: #E07D10; }
.mastery-dot--not-started { background: #D6DAE0; }

/* Skill Row */
.skill-row {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 16px;
  border-radius: 6px;
  cursor: pointer;
  text-decoration: none;
  transition: background 0.08s;
}
.skill-row:hover { background: #F0F4F9; }
.skill-name {
  flex: 1;
  font-size: 15px;
  color: #21242C;
  font-weight: 500;
}
.skill-progress {
  font-size: 13px;
  color: #626972;
}

/* Exercise Card */
.exercise-card {
  background: #FFFFFF;
  border: 1px solid #E8ECF0;
  border-radius: 8px;
  padding: 24px;
  margin-bottom: 16px;
}
.exercise-card__prompt {
  font-size: 17px;
  color: #21242C;
  line-height: 1.65;
  margin-bottom: 20px;
}
.exercise-card__answer {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 16px;
  border: 2px solid #E8ECF0;
  border-radius: 6px;
  cursor: pointer;
  margin-bottom: 8px;
  font-size: 15px;
  color: #21242C;
  transition: border-color 0.1s, background 0.1s;
}
.exercise-card__answer:hover { border-color: #14BF96; background: #E8F9F5; }
.exercise-card__answer--correct { border-color: #14BF96; background: #E8F9F5; color: #0E9E7E; }
.exercise-card__answer--incorrect { border-color: #D92916; background: #FEF2F0; color: #D92916; }

/* Progress Bar */
.progress-bar {
  height: 8px;
  background: #E8ECF0;
  border-radius: 4px;
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  background: #14BF96;
  border-radius: 4px;
  transition: width 0.4s ease;
}

/* Achievement Badge */
.badge {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  padding: 12px;
  border-radius: 10px;
  background: #F7F8FA;
  border: 1px solid #E8ECF0;
  min-width: 80px;
}
.badge__icon { width: 40px; height: 40px; }
.badge__name {
  font-size: 11px;
  font-weight: 700;
  color: #21242C;
  text-align: center;
}
.badge__points {
  font-size: 11px;
  color: #E0A500;
  font-weight: 700;
}

/* Video Player Progress */
.video-progress-bar {
  height: 4px;
  background: rgba(255,255,255,0.3);
  border-radius: 2px;
  cursor: pointer;
}
.video-progress-fill {
  height: 100%;
  background: #14BF96;
  border-radius: 2px;
}
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Dot gaps |
| `--spacing-sm` | `8px` | Skill row spacing |
| `--spacing-md` | `16px` | Card padding |
| `--spacing-lg` | `24px` | Section gaps |
| `--spacing-xl` | `40px` | Page gutter |
| `--sidebar-width` | `280px` | Course outline sidebar |
| `--content-max-width` | `680px` | Exercise/lesson content |
| `--radius-sm` | `4px` | Buttons, badges |
| `--radius-md` | `8px` | Cards |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 1px 4px rgba(0,0,0,0.08); }
.shadow-hover { box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
.shadow-modal { box-shadow: 0 12px 40px rgba(0,0,0,0.12); }
```

## 7. Do's and Don'ts
**Do:**
- Mastery dots use a 4-color system: teal (mastered), blue (practiced), orange (attempted), gray (not started)
- Exercise answer options have a 2px border that turns teal on hover and green/red on selection
- Progress bars are 8px tall with a teal fill on a light gray track
- Energy points and achievement labels appear in amber (#E0A500)

**Don't:**
- Don't use a dark background — Khan Academy is a bright, accessible learning environment
- Don't skip mastery-level indicators next to skills
- Don't use all-caps labels — the tone is friendly and approachable, not corporate

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Full-width exercises; nav collapses |
| Tablet | 768px | Collapsible outline + content |
| Desktop | 1024px | Sidebar outline + lesson area |
| Wide | 1440px | Wider content; outline + exercise |

## 9. Agent Prompt Guide
```
You are designing for Khan Academy — free education platform.
Use a white background (#FFFFFF) with light gray surfaces (#F7F8FA) for sidebar and cards.
Teal (#14BF96) is the brand color — CTA buttons, mastered skill dots, progress bars, correct answer highlights.
Mastery dots: teal (mastered), blue (#1865F2, practiced), orange (#E07D10, attempted), gray (not started).
Exercise cards show a question prompt and 4 answer options with 2px borders that turn teal on hover.
Progress bars are 8px with a teal fill; achievement points appear in amber (#E0A500).
Tone is accessible, educational, mastery-driven, and encouragingly warm.
```
