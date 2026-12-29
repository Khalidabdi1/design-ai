# Suno Design System
> AI music generation platform with an immersive dark aesthetic — deep surfaces, purple-to-pink gradient brand, and audio-creation-first UI.

---

## 1. Visual Theme & Atmosphere
Suno is a leading AI music generation platform that creates complete songs from text prompts — vocals, instrumentation, and lyrics included. The interface is dark and atmospheric, with a deep purple-to-pink gradient brand that signals creative AI energy. Waveform visualizations and album-artwork-style generation cards are the primary visual elements. The experience feels like a creative studio: dark, immersive, and focused on the music. The tone is bold, creative, and AI-native.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-brand-start` | `#8B5CF6` | Gradient start (violet) |
| `--color-brand-end` | `#EC4899` | Gradient end (pink) |
| `--color-brand-gradient` | `linear-gradient(135deg, #8B5CF6, #EC4899)` | Brand gradient |
| `--color-bg-base` | `#0D0D14` | App background |
| `--color-bg-sidebar` | `#0A0A10` | Left navigation |
| `--color-bg-card` | `#17171F` | Song cards |
| `--color-bg-elevated` | `#1E1E2A` | Hover, modals |
| `--color-bg-player` | `#111118` | Now-playing bar |
| `--color-border` | `#252530` | Panel borders |
| `--color-text-primary` | `#E8E8F0` | Titles, primary text |
| `--color-text-secondary` | `#7878A0` | Metadata, duration |
| `--color-text-muted` | `#404058` | Placeholders, disabled |
| `--color-waveform-active` | `#8B5CF6` | Played waveform |
| `--color-waveform-inactive` | `#252530` | Unplayed waveform |
| `--color-like` | `#EC4899` | Liked/heart state |
| `--color-success` | `#22C55E` | Generation complete |
| `--color-warning` | `#FBBF24` | Generating... |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, sans-serif;
--font-size-xs: 10px;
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
| Song Title | 15px | 600 | 1.35 |
| Genre / Tag | 12px | 500 | 1.3 |
| Duration | 12px | 400 | 1 |
| Prompt Text | 14px | 400 | 1.6 |
| Sidebar Label | 13px | 500 | 1.4 |

## 4. Component Stylings
```css
/* Generate Button */
.button-generate {
  background: linear-gradient(135deg, #8B5CF6, #EC4899);
  color: #FFFFFF;
  border: none;
  border-radius: 100px;
  padding: 12px 28px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: opacity 0.15s;
}
.button-generate:hover { opacity: 0.88; }
.button-generate:disabled { opacity: 0.35; cursor: not-allowed; }

/* Prompt Input */
.prompt-input {
  background: #17171F;
  border: 1px solid #252530;
  border-radius: 12px;
  padding: 14px 18px;
  font-size: 14px;
  color: #E8E8F0;
  font-family: var(--font-sans);
  resize: vertical;
  line-height: 1.6;
  min-height: 90px;
  width: 100%;
  box-sizing: border-box;
  transition: border-color 0.15s;
}
.prompt-input::placeholder { color: #404058; }
.prompt-input:focus {
  outline: none;
  border-color: #8B5CF6;
  box-shadow: 0 0 0 3px rgba(139,92,246,0.15);
}

/* Song Card */
.song-card {
  background: #17171F;
  border: 1px solid #252530;
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
  transition: border-color 0.15s, box-shadow 0.15s;
}
.song-card:hover {
  border-color: #8B5CF6;
  box-shadow: 0 4px 20px rgba(139,92,246,0.15);
}
.song-card__cover {
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  display: block;
  background: linear-gradient(135deg, #1A1024, #0D0D14);
}
.song-card__body { padding: 12px; }
.song-card__title {
  font-size: 14px;
  font-weight: 600;
  color: #E8E8F0;
  margin-bottom: 4px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.song-card__meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.song-card__tags {
  display: flex;
  gap: 5px;
  flex-wrap: wrap;
}
.song-card__duration { font-size: 11px; color: #7878A0; }

/* Genre Tag */
.genre-tag {
  display: inline-flex;
  align-items: center;
  padding: 2px 8px;
  border-radius: 100px;
  background: rgba(139,92,246,0.12);
  border: 1px solid rgba(139,92,246,0.25);
  font-size: 10px;
  font-weight: 600;
  color: #C4B5FD;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

/* Waveform */
.waveform {
  display: flex;
  align-items: center;
  gap: 2px;
  height: 32px;
  overflow: hidden;
}
.waveform__bar {
  width: 3px;
  border-radius: 2px;
  flex-shrink: 0;
  transition: background 0.1s;
}
.waveform__bar--played { background: #8B5CF6; }
.waveform__bar--unplayed { background: #252530; }

/* Now Playing Bar */
.player-bar {
  position: fixed;
  bottom: 0; left: 0; right: 0;
  height: 72px;
  background: #111118;
  border-top: 1px solid #252530;
  display: flex;
  align-items: center;
  padding: 0 24px;
  gap: 20px;
  backdrop-filter: blur(20px);
}
.player-cover {
  width: 48px; height: 48px;
  border-radius: 8px;
  object-fit: cover;
  flex-shrink: 0;
}
.player-info { flex: 1; min-width: 0; }
.player-title { font-size: 14px; font-weight: 600; color: #E8E8F0; }
.player-meta { font-size: 11px; color: #7878A0; }

/* Sidebar Item */
.sidebar-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 14px;
  border-radius: 8px;
  font-size: 13px;
  color: #7878A0;
  cursor: pointer;
  transition: background 0.08s, color 0.08s;
  margin: 2px 8px;
}
.sidebar-item:hover { background: #17171F; color: #E8E8F0; }
.sidebar-item--active {
  background: rgba(139,92,246,0.12);
  color: #C4B5FD;
}
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Tag gaps |
| `--spacing-sm` | `8px` | Card meta |
| `--spacing-md` | `14px` | Card padding |
| `--spacing-lg` | `24px` | Grid gap |
| `--spacing-xl` | `40px` | Page gutter |
| `--sidebar-width` | `220px` | Left navigation |
| `--player-height` | `72px` | Bottom player bar |
| `--radius-md` | `12px` | Cards, inputs |
| `--radius-pill` | `100px` | Generate button, genre tags |

## 6. Depth & Elevation
```css
.shadow-card-hover { box-shadow: 0 4px 20px rgba(139,92,246,0.15); }
.shadow-modal { box-shadow: 0 20px 60px rgba(0,0,0,0.8); }
```

## 7. Do's and Don'ts
**Do:**
- Use the violet → pink gradient exclusively on the generate button — it's the brand's signature action
- Song cards have square (1:1) cover art with genre tags below as small purple-tinted pills
- Waveform bars alternate between purple (played) and dark (unplayed) to show progress
- Genre tags are uppercase, 10px, purple-tinted — small but distinct

**Don't:**
- Don't use a light background — Suno is a dark creative studio
- Don't apply the brand gradient to anything other than the primary generate CTA
- Don't omit the waveform visualizer in the player — it's visually central to the music experience

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | 2-column song grid; sidebar hidden |
| Tablet | 768px | 3-column grid + collapsed nav |
| Desktop | 1024px | Sidebar + 3–4 column grid |
| Wide | 1440px | Full layout + wider song grid |

## 9. Agent Prompt Guide
```
You are designing for Suno — AI music generation platform.
Use a very dark background (#0D0D14) with card surfaces at #17171F and sidebar at #0A0A10.
Brand gradient is violet (#8B5CF6) → pink (#EC4899); use it only on the pill-shaped generate button.
Song cards are square (1:1) with cover art, song title (14px bold), and genre tags (purple-tinted uppercase pills).
Prompt input is dark (#17171F) with a purple border glow on focus; min-height 90px.
Waveform bars: purple (#8B5CF6) for played, dark (#252530) for unplayed.
Genre tags: rgba(139,92,246,0.12) background, purple border, light lavender uppercase text.
Fixed bottom player bar is near-black (#111118) with cover art, title, meta, waveform and controls.
Tone is AI-creative, music-studio-dark, immersive, generation-first, and audio-native.
```
