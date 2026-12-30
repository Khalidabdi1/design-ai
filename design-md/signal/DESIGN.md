# Signal Design System
> Privacy-first messaging app with an ultra-clean, minimal aesthetic — white surfaces, navy-blue brand, and message-first UI.

---

## 1. Visual Theme & Atmosphere
Signal is the gold-standard privacy-focused encrypted messaging app trusted by journalists, activists, and privacy-conscious users worldwide. The design is deliberately minimal and clean — white backgrounds, a classic navy-blue brand, and a simple two-panel conversation interface. There are no ads, no trackers, no decorative chrome. Every pixel serves communication. The UI feels calm and purposeful: dark navy for the conversation list sidebar, white for the message pane, and a distinctive blue-green for sent message bubbles. The tone is trustworthy, minimal, and privacy-first.

## 2. Color Palette & Roles
| Token | Hex | Role |
|-------|-----|------|
| `--color-primary` | `#3A76F0` | Brand blue, links, active |
| `--color-primary-dark` | `#2563EB` | Hover/active |
| `--color-primary-light` | `#EFF6FF` | Blue tint backgrounds |
| `--color-bubble-sent` | `#2C6BED` | Sent message bubble |
| `--color-bubble-received` | `#FFFFFF` | Received message bubble |
| `--color-bubble-received-alt` | `#F3F4F6` | Received in group chat |
| `--color-bg-base` | `#FFFFFF` | Message pane |
| `--color-bg-sidebar` | `#1B2033` | Conversation list |
| `--color-bg-sidebar-hover` | `#252A3E` | Sidebar item hover |
| `--color-bg-sidebar-active` | `#2E3350` | Active conversation |
| `--color-bg-input` | `#F3F4F6` | Message input |
| `--color-border` | `#E5E7EB` | Panel separators |
| `--color-text-primary` | `#111827` | Messages, body text |
| `--color-text-secondary` | `#6B7280` | Timestamps, meta |
| `--color-text-muted` | `#9CA3AF` | Placeholders |
| `--color-text-sidebar` | `#FFFFFF` | Sidebar text |
| `--color-text-sidebar-muted` | `#9BA3B8` | Sidebar meta |
| `--color-online` | `#22C55E` | Online indicator |
| `--color-delivered` | `#9CA3AF` | Single checkmark |
| `--color-read` | `#3A76F0` | Double blue checkmark |

## 3. Typography Rules
```css
--font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
--font-size-xs: 11px;
--font-size-sm: 12px;
--font-size-base: 14px;
--font-size-md: 15px;
--font-size-lg: 18px;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--line-height-tight: 1.3;
--line-height-base: 1.5;
--line-height-message: 1.5;
```
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Contact Name (sidebar) | 14px | 600 | 1.3 |
| Last Message (sidebar) | 13px | 400 | 1.3 |
| Message Bubble | 15px | 400 | 1.5 |
| Timestamp | 11px | 400 | 1 |
| Section Header | 11px | 700 | 1 |
| Input Placeholder | 14px | 400 | 1 |

## 4. Component Stylings
```css
/* Conversation Sidebar */
.sidebar {
  width: 260px;
  background: #1B2033;
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  height: 100vh;
}
.sidebar-header {
  padding: 14px 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid rgba(255,255,255,0.08);
}
.sidebar-title {
  font-size: 18px;
  font-weight: 700;
  color: #FFFFFF;
}
.search-input {
  margin: 8px 12px;
  background: rgba(255,255,255,0.08);
  border: none;
  border-radius: 20px;
  padding: 8px 14px;
  font-size: 13px;
  color: #FFFFFF;
  font-family: var(--font-sans);
}
.search-input::placeholder { color: #9BA3B8; }
.search-input:focus { outline: none; background: rgba(255,255,255,0.12); }

/* Conversation List Item */
.convo-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 16px;
  cursor: pointer;
  transition: background 0.08s;
}
.convo-item:hover { background: #252A3E; }
.convo-item--active { background: #2E3350; }
.convo-avatar {
  width: 44px; height: 44px;
  border-radius: 50%;
  object-fit: cover;
  flex-shrink: 0;
  background: #3A76F0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  font-weight: 700;
  color: #FFFFFF;
}
.convo-info { flex: 1; min-width: 0; }
.convo-name {
  font-size: 14px;
  font-weight: 600;
  color: #FFFFFF;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.convo-preview {
  font-size: 13px;
  color: #9BA3B8;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.convo-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 4px;
  flex-shrink: 0;
}
.convo-time { font-size: 11px; color: #9BA3B8; }
.unread-badge {
  width: 20px; height: 20px;
  border-radius: 50%;
  background: #3A76F0;
  color: #FFFFFF;
  font-size: 11px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Message Bubble — Sent */
.bubble-sent {
  background: #2C6BED;
  color: #FFFFFF;
  border-radius: 18px 18px 4px 18px;
  padding: 10px 14px;
  max-width: 68%;
  align-self: flex-end;
  font-size: 15px;
  line-height: 1.5;
  position: relative;
}
.bubble-sent .bubble-time {
  font-size: 11px;
  color: rgba(255,255,255,0.65);
  margin-top: 4px;
  text-align: right;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 3px;
}

/* Message Bubble — Received */
.bubble-received {
  background: #F3F4F6;
  color: #111827;
  border-radius: 18px 18px 18px 4px;
  padding: 10px 14px;
  max-width: 68%;
  align-self: flex-start;
  font-size: 15px;
  line-height: 1.5;
}
.bubble-received .bubble-time {
  font-size: 11px;
  color: #9CA3AF;
  margin-top: 4px;
  text-align: right;
}

/* Message Input */
.message-input-row {
  display: flex;
  align-items: flex-end;
  gap: 10px;
  padding: 10px 16px;
  background: #FFFFFF;
  border-top: 1px solid #E5E7EB;
}
.message-input {
  flex: 1;
  background: #F3F4F6;
  border: none;
  border-radius: 20px;
  padding: 10px 16px;
  font-size: 14px;
  font-family: var(--font-sans);
  color: #111827;
  resize: none;
  line-height: 1.5;
  max-height: 120px;
  overflow-y: auto;
}
.message-input::placeholder { color: #9CA3AF; }
.message-input:focus { outline: none; }
.send-button {
  width: 38px; height: 38px;
  border-radius: 50%;
  background: #3A76F0;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: background 0.15s;
}
.send-button:hover { background: #2563EB; }
.send-icon { color: #FFFFFF; width: 18px; height: 18px; }
```

## 5. Layout Principles
| Token | Value | Usage |
|-------|-------|-------|
| `--spacing-xs` | `4px` | Bubble meta |
| `--spacing-sm` | `8px` | List item gaps |
| `--spacing-md` | `12px` | Message gaps |
| `--spacing-lg` | `16px` | Panel padding |
| `--sidebar-width` | `260px` | Conversation list |
| `--radius-bubble` | `18px` | Message bubbles |
| `--radius-pill` | `20px` | Search input, send button |

## 6. Depth & Elevation
```css
.shadow-panel { box-shadow: 2px 0 8px rgba(0,0,0,0.12); }
.shadow-modal { box-shadow: 0 16px 48px rgba(0,0,0,0.15); }
```

## 7. Do's and Don'ts
**Do:**
- Sent bubbles are blue (#2C6BED) with white text; received bubbles are light gray with dark text
- Sent bubble tail is bottom-right; received is bottom-left
- Read receipts use double blue checkmarks; delivered is single gray checkmark
- Unread count badges are blue circles with white text

**Don't:**
- Don't add decorative chrome — Signal's power is radical minimalism
- Don't use the brand blue on received bubbles — only sent messages are colored
- Don't add ads, banners, or promotional content — it violates Signal's design philosophy

## 8. Responsive Behavior
| Breakpoint | Min Width | Behavior |
|------------|-----------|----------|
| Mobile | 320px | Single-column; tap to open conversation |
| Tablet | 768px | Sidebar + conversation pane |
| Desktop | 1024px | Full two-pane layout |
| Wide | 1440px | Optional info panel on the right |

## 9. Agent Prompt Guide
```
You are designing for Signal — privacy-first encrypted messaging app.
Use a dark navy sidebar (#1B2033) for conversation list and white (#FFFFFF) for the message pane.
Brand blue (#3A76F0) for active highlights, unread badges, the send button, and the read-receipt checkmarks.
Sent message bubbles are blue (#2C6BED) with white text, rounded corners (18px) and a bottom-right tail corner (4px).
Received bubbles are light gray (#F3F4F6) with dark text and a bottom-left tail corner.
Message input is pill-shaped, light gray fill, no border; send button is a blue circle with a white arrow icon.
Conversation list items show avatar (44px circle), name (white, bold), last message preview (muted), time and unread count.
No ads, no decorative chrome, no tracking — the entire design serves private communication.
Tone is ultra-minimal, privacy-first, trustworthy, communication-focused, and clean.
```
