# Stability AI Design System
> AI image generation platform with a dark, cutting-edge aesthetic — deep surfaces, vibrant gradient brand, and generation-first UI.

---

## 1. Visual Theme & Atmosphere
Stability AI is the company behind Stable Diffusion and DreamStudio. The platform aesthetic is immersive and generation-centric — dark backgrounds let AI-generated artwork take center stage. Bright gradient accents (purple → cyan) signal creativity and AI energy. The interfaces are prompt-first: a large text input, generation parameters, and a grid of generated images. The tone is bold, creative, and frontier-AI-native.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-brand-start` | `#7C3AED` | Gradient start (purple) |
| `--color-brand-end` | `#06B6D4` | Gradient end (cyan) |
| `--color-brand-gradient` | `linear-gradient(135deg, #7C3AED, #06B6D4)` | Brand gradient |
| `--color-bg-base` | `#0D0D14` | Page background |
| `--color-bg-panel` | `#15151F` | Sidebar, control panel |
| `--color-bg-card` | `#1C1C2A` | Image cards, parameter rows |
| `--color-bg-elevated` | `#22223A` | Modals, popups |
| `--color-bg-input` | `#1A1A2E` | Prompt input area |
| `--color-border` | `#2A2A42` | Default borders |
| `--color-border-focus` | `#7C3AED` | Focused input border |
| `--color-text-primary` | `#E8E8F0` | Headings, body text |
| `--color-text-secondary` | `#8080A0` | Labels, meta |
| `--color-text-muted` | `#484868` | Placeholders |
| `--color-credit` | `#06B6D4` | Credit/token accent |
| `--color-success` | `#22C55E` | Generation complete |
| `--color-warning` | `#FBBF24` | Low credits |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', monospace;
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
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Page Title | 28px | 700 | 1.25 |
| Section Header | 16px | 600 | 1.4 |
| Prompt Input | 15px | 400 | 1.6 |
| Parameter Label | 12px | 500 | 1.3 |
| Image Caption | 11px | 400 | 1.3 |
| Credit Display | 14px | 600 | 1.4 |

## 4. Component Stylings
```css
/* Generate Button */
.button-generate {
  background: linear-gradient(135deg, #7C3AED, #06B6D4);
  color: #FFFFFF;
  border: none;
  border-radius: 8px;
  padding: 12px 28px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  transition: opacity 0.15s;
}
.button-generate:hover { opacity: 0.9; }
.button-generate:disabled { opacity: 0.4; cursor: not-allowed; }

/* Prompt Input */
.prompt-input {
  background: #1A1A2E;
  border: 1px solid #2A2A42;
  border-radius: 10px;
  padding: 14px 18px;
  font-size: 15px;
  color: #E8E8F0;
  font-family: var(--font-sans);
  resize: vertical;
  line-height: 1.6;
  min-height: 100px;
  width: 100%;
  box-sizing: border-box;
  transition: border-color 0.15s;
}
.prompt-input::placeholder { color: #484868; }
.prompt-input:focus {
  outline: none;
  border-color: #7C3AED;
  box-shadow: 0 0 0 3px rgba(124,58,237,0.15);
}

/* Generated Image Card */
.image-card {
  position: relative;
  border-radius: 10px;
  overflow: hidden;
  cursor: pointer;
  transition: transform 0.15s;
  aspect-ratio: 1;
  background: #1C1C2A;
}
.image-card:hover { transform: scale(1.02); }
.image-card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
.image-card__overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, transparent 50%, rgba(0,0,0,0.75));
  opacity: 0;
  transition: opacity 0.15s;
  display: flex;
  align-items: flex-end;
  padding: 12px;
}
.image-card:hover .image-card__overlay { opacity: 1; }
.image-card__actions { display: flex; gap: 8px; }
.image-action {
  width: 32px; height: 32px;
  background: rgba(255,255,255,0.15);
  border: none;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #FFFFFF;
  cursor: pointer;
  backdrop-filter: blur(4px);
}

/* Parameter Row */
.param-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 0;
  border-bottom: 1px solid #2A2A42;
}
.param-label { font-size: 12px; color: #8080A0; font-weight: 500; }
.param-value { font-size: 13px; color: #E8E8F0; font-weight: 600; }

/* Slider (parameter control) */
.param-slider {
  -webkit-appearance: none;
  width: 100%;
  height: 4px;
  background: #2A2A42;
  border-radius: 2px;
  outline: none;
}
.param-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 16px; height: 16px;
  border-radius: 50%;
  background: linear-gradient(135deg, #7C3AED, #06B6D4);
  cursor: pointer;
}

/* Credit Display */
.credit-display {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  background: rgba(6,182,212,0.1);
  border: 1px solid rgba(6,182,212,0.2);
  border-radius: 100px;
  font-size: 13px;
  font-weight: 600;
  color: #06B6D4;
}

/* Model Selector Badge */
.model-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 12px;
  border-radius: 100px;
  border: 1px solid #2A2A42;
  background: #1C1C2A;
  font-size: 12px;
  font-weight: 600;
  color: #E8E8F0;
  cursor: pointer;
  transition: border-color 0.1s;
}
.model-badge--active { border-color: #7C3AED; color: #C4B5FD; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Tight gaps |
| `--spacing-sm` | `8px` | Card gaps |
| `--spacing-md` | `16px` | Panel padding |
| `--spacing-lg` | `24px` | Section spacing |
| `--spacing-xl` | `40px` | Page gutter |
| `--panel-width` | `320px` | Parameter sidebar |
| `--radius-md` | `8px` | Buttons |
| `--radius-lg` | `10px` | Cards, inputs |

## 6. Depth & Elevation
```css
.shadow-card { box-shadow: 0 4px 16px rgba(0,0,0,0.6); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.8); }
.shadow-dropdown { box-shadow: 0 8px 24px rgba(0,0,0,0.6); }
```

## 7. Do's and Don'ts
**Do:**
- Use the purple → cyan gradient for the generate button — it's the brand's signature moment
- Prompt input has a large, inviting text area with a subtle purple glow on focus
- Image cards show action buttons on hover via a gradient overlay
- Credit display uses cyan tint — it's a resource, not a warning

**Don't:**
- Don't use a light background — dark surfaces make generated images pop
- Don't apply the brand gradient to anything other than the generate CTA and key brand moments
- Don't truncate the prompt input area — users need to write detailed prompts

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column; params below prompt |
| Tablet | 768px | 2-column image grid + params |
| Desktop | 1024px | Side-by-side: params (320px) + image grid |
| Wide | 1440px | Wider image grid, more columns |

## 9. Agent Prompt Guide
```
You are designing for Stability AI — AI image generation platform.
Use a very dark background (#0D0D14) with panel surfaces at #15151F.
Brand gradient is purple (#7C3AED) → cyan (#06B6D4); use it exclusively on the generate button.
Prompt input is a tall text area on a dark background (#1A1A2E) with a purple border glow on focus.
Image cards are square with a gradient overlay revealing action buttons on hover.
Parameter rows show a label (12px muted) and value (13px bold) pair with a 4px gradient slider thumb.
Credit display is a cyan pill badge (rgba(6,182,212,0.1) background, cyan text).
Model selector uses pill-shaped badges; active model gets a purple border and light purple text.
Tone is immersive-dark, generative-AI-native, creative, and generation-first.
```
