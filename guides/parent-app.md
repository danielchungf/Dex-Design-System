# Parent app (Copilot) style guide

Copilot is the iPhone app parents use to follow their child's language learning on Dex. It has five tabs (Chat, Explore, Routines, Family, Dex Apps), plus the child's profile, their Dex's settings and the Routine Builder, which slide in over a tab. Screens are drawn for a 402 × 874 pt iPhone canvas. The app is light theme only today. Dark values exist for the core semantic tokens, but not for the Copilot chat set, and the code forces light. The canonical token values live in the [Dex design system](https://claude.ai/artifact/1d6hUZXCnDgzHqAgeUcE6Z). This guide quotes them, and when they differ, the design system is right. Last updated 2026-12-04.

**Sources and precedence.** The order is:

1. The [Dex design system](https://claude.ai/artifact/1d6hUZXCnDgzHqAgeUcE6Z) (Oct–Nov 2026) wins for tokens, type, buttons and the Copilot chat surfaces.
2. The [Dex UI Inventory](https://claude.ai/artifact/K78o2PPg68Pz1iznVBdtLA) (28 decisions, all agreed Nov 13, 2026) fills the gaps: press state, springs, durations, reduced motion, elevation rules and dark-mode policy.
3. The code is not a source. Where it differs from this guide, it's listed in [Where the code disagrees](#where-the-code-disagrees-with-this-guide).

## Principles

- **Progress first, by name.** Every screen answers "how is Oliver doing?" before it asks the parent to do anything.
- **Quiet UI, loud art.** Cards, rows, chips, sheets and toasts stay plain: white, hairlines, one accent. Color and personality come from stickers, story covers, tint tiles and celebrations (inventory #25).
- **One primary action per screen or card**, in `action-primary`. Everything else is secondary or tertiary.
- **Dex is someone you talk to.** The chat is home. Other tabs hand work to it: Customize on an app and New routine both open the chat, where Dex asks and makes.
- **Tokens, not hex.** Build from semantic tokens. Spectrum values only define new tokens.

## Voice and copy

- Celebrate the child's progress, not finished tasks. Name the child.
- Talk to the parent as "you". Keep it short and conversational, as Dex would say it in a message.
- Use sentence case everywhere: titles, buttons, tabs, chips. No all-caps labels.
- Make button labels short verbs that name the outcome. Include the child's name when the action reaches the child.
- Plan for long child names. Copy must still fit at 320 pt card width and truncate cleanly.
- Make small, natural edits rather than rewriting into marketing language.

| Do | Don't |
| --- | --- |
| "Mia said 12 new words this week" | "3 activities completed" |
| "Oliver found 3 butterflies and called every one *mariposa*. It's his new favorite word." | "Weekly report: 3 objects detected" |
| "His morning routine's going well: 4 of 5 mornings done in time." | "Routine completion rate: 80%" |
| Button: "Send to Oliver's Dex" | Button: "Submit", "Send to Dex" |
| Toast: "Bedtime routine is on Oliver's Dex" | Toast: "Saved successfully!" |
| "No problem! Just ask whenever you'd like one." | "Request cancelled." |
| "Only you and Dex can see this" | "Private: visible to account owner" |
| "Delete bedtime routine?" + "It comes off Oliver's Dex for good, with its 5 tasks. To stop it for a while instead, turn it off." | "Are you sure? This action cannot be undone." |

Formats used across the app (from [model.ts](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/model.ts)):

- **Clock times:** "7:15 AM". Drop the AM/PM in tight time columns: "7:15".
- **Durations:** "27 min", "1 hr 5 min", "1 hr".
- **Days:** "Every day", "Weekdays", "Weekends", "Mon, Wed, Fri", "No days".
- **Relative times:** "Tonight at 7:30 PM", "Tomorrow at 7:15 AM", "in 50 min".
- **Separator:** a spaced middle dot, as in "Routine · 7:15 AM · Weekdays" or "Oliver's week · Oct 1 to 7".
- **Ranges in prose** use "to", as in "5 to 10 min". Compact stat cells may use an en dash: "5–10 min".
- **Punctuation:** curly apostrophes and quotes (’ “ ”), never straight ones in visible copy.
- **Status toasts:** "[Thing] is on Oliver's Dex", "[Thing] is back on Oliver's Dex", "[Thing] is off for now", "Dex will remember that".

## Color

Use `content-*` on `background-*`, actions from `action-*` and lines from `border-*`. Give `action-primary` to one primary action per screen, with its label in `on-action-primary`.

### Core semantic tokens

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `content-primary` | `#222229` | `#FFFFFF` | Primary text and icons |
| `content-secondary` | `#5F616C` | `#E4E4E7` | Supporting text |
| `content-tertiary` | `#A1A1AA` | `#A1A1AA` | Placeholder and disabled only (2.6:1 on white) |
| `action-primary` | `#8125F6` | `#AD6DFF` | Primary buttons, selected states, key links |
| `action-primary-muted` | `#F2E7FF` | `#54179B` | Selected chips |
| `on-action-primary` | `#FFFFFF` | `#222229` | Label on `action-primary` |
| `action-text` | `#0197B2` | `#16A8C3` | Inline text links |
| `action-positive` | `#5B945C` | `#74BA76` | Success and completion |
| `action-notice` | `#FF914D` | `#FFA56D` | Warnings: a fill with `content-primary` text, never text on white |
| `action-negative` | `#FF5755` | `#FF686B` | Errors and destructive actions |
| `background-low` | `#FFFFFF` | `#222229` | The page ground |
| `background-mid` | `#FAFAFA` | `#2C2D37` | Grouped or secondary page areas |
| `background-high` | `#FFFFFF` | `#3B3C46` | Raised surfaces: cards, sheets, modals |
| `border-action` | `#6A27C0` | `#54179B` | Focus and selected outlines |
| `border-secondary-action` | `#00000026` | `#FFFFFF1A` | Secondary buttons and inputs |
| `border-muted` | `#00000026` | `#FFFFFF1A` | Default hairlines and card dividers |
| `border-strong` | `#00000040` | `#FFFFFF33` | Emphasized dividers, input borders |
| `highlight-muted` | `#00000008` | `#FFFFFF1A` | Pressed tint on rows |
| `highlight-strong` | `#0000000D` | `#FFFFFF26` | Stronger pressed or selected tint |
| `highlight-negative` | `#FF57550D` | `#FFC0C340` | Error row or field tint |
| `overlay-primary-75` | `#FFFFFFBF` | `#000000BF` | Heavy scrim |
| `overlay-primary-50` | `#FFFFFF80` | `#00000080` | Medium scrim, fades over imagery |
| `overlay-primary-0` | `#FFFFFF00` | `#00000000` | Transparent end of fades |

### Brand

| Token | Value | Use |
| --- | --- | --- |
| `brand-red` | `#FF5755` | Logo "d". Illustration and celebration, never UI state |
| `brand-blue` | `#2196F3` | Logo "e". Illustration and celebration |
| `brand-yellow` | `#FAC013` | Logo "x". A fill only, with `content-primary` text. Never text or icons on light (1.7:1) |

### Copilot tokens (light only; dark values still to design)

| Token | Value | Use |
| --- | --- | --- |
| `brand-hover` | `#6A12D6` | Pressed primary, play and record (white label 7.9:1) |
| `brand-ink` | `#5E14B8` | Text on `brand-soft`: word chips, selected pill (7.8:1) |
| `brand-soft` | `#F2E7FF` | Parent's chat bubble, word chips, selected pill, playback bar |
| `brand-muted` | `#D9BDFC` | Unplayed waveform bars, word underline, disabled primary. Decorative, never text |
| `brand-pressed` | `#E9D9FF` | Tapped word in the reader |
| `brand-track` | `#E6D4FD` | Spinner track |
| `surface-agent` | `#EEEFF1` | Dex's chat bubble (`content-primary` on it is 13.7:1) |
| `content-quaternary` | `#8A8D94` | Timestamps, placeholders, hints, typing dots. Non-essential text only (3.3:1 on white) |
| `sheet-handle` | `#D5D6DA` | Bottom-sheet grabber |
| `border-dashed` | `#C9CBD0` | 1.5px dashed outline on unanswered options. Pair with text (1.6:1) |
| `record` | `#E5484D` | Recording dot. Never for errors |
| `overlay-subtle` | `rgba(15,16,18,0.06)` | Close-button fill |
| `scrim` | `rgba(15,16,18,0.38)` | Bottom-sheet backdrop |

**Tints.** Bento tiles, tags and app cards use a `tint-*-bg` with its own `tint-*-ink`. Never mix hues. A purple tile is `brand-soft` with `brand-ink`.

| Hue | Background | Ink | Ink contrast |
| --- | --- | --- | --- |
| Blue | `#E3F2FD` | `#1E6FB8` | 4.6:1 |
| Teal | `#E0F5F1` | `#1F7A6B` | 4.6:1 |
| Orange | `#FFF1E0` | `#8A4B00` | 6.1:1 |
| Indigo | `#E8EAF6` | `#3F4AA0` | 6.5:1 |

**Postcards** use only this set: paper `#FFF8EC`, edge `#F3E6CF`, stamp `#E0B97A` (decorative), ink `#3B2A1A` (13:1), meta `#8A6A40` (4.7:1), "Now" badge `#FFD84D` with `#3B2A00` text (10:1).

**Glass** is used for the header buttons, the tab bar, the composer and the toast. It always takes all four parts:

- Fill: `glass-fill` `rgba(255,255,255,0.58)`
- Outline: `glass-stroke` `rgba(255,255,255,0.80)`, 1px
- Backdrop filter: `glass-blur` `blur(22px) saturate(180%)`
- Shadow: `shadow-glass`

### Contrast warnings (as the design system states them)

- In the light theme, `action-text` (3.5:1), `action-negative` (3.1:1), `action-positive` (3.6:1) and `content-tertiary` (2.6:1) are below 4.5:1 on white. Use them for large or bold text, icons and fills. Keep small body text in `content-primary` or `content-secondary`. Links in `action-text` must be 17px semibold or larger, or underlined.
- `content-quaternary` is 3.3:1 on white and 2.9:1 on `surface-agent`, so use it only for non-essential text.
- The light-theme green and red are close in lightness. Always pair a status color with an icon or a word.
- In dark, white on `#AD6DFF` is only 3.3:1, so `on-action-primary` flips to `#222229` (4.8:1).

## Type

| Style | Font | Size / line height | Weight | Use |
| --- | --- | --- | --- | --- |
| `hero` | Allo | 34 / 34 | 600 | Big stat numbers ("23") |
| `large-title` | Allo | 34 / 41 | 700 | Screen titles, celebration moments |
| `title-1` | Allo | 28 / 34 | 700 | Section heroes, paywall and milestone headlines |
| `title-2` | Allo | 22 / 28 | 700 | Card and sheet titles |
| `title-3` | Allo | 20 / 25 | 600 | Small headings, list group titles |
| `title-4` | Allo | 18 / 23 | 600 | Card labels, activity names, small section titles |
| `title-5` | Allo | 16 / 20 | 600 | Bento tile titles, compact labels in cards; pair with `caption-1` |
| `button` | Allo | 15 / 20 | 500 | Primary button label (44px) |
| `button-lg` | Allo | 16 / 20 | 500 | Primary button label (52px) |
| `headline` | SF Pro | 17 / 22 | 600 | Row titles, emphasized body |
| `body` | SF Pro | 17 / 22 | 400 | Reading text, chat messages |
| `callout` | SF Pro | 16 / 21 | 400 | Callouts, secondary paragraphs |
| `subheadline` | SF Pro | 15 / 20 | 400 | Supporting row text, descriptions |
| `footnote` | SF Pro | 13 / 18 | 400 | Meta, timestamps, helper text |
| `caption-1` | SF Pro | 12 / 16 | 400 | Labels on images, tab labels |
| `caption-2` | SF Pro | 11 / 13 | 400 | Smallest legal or meta text; use sparingly |
| `reader` | SF Pro | 20 / 1.45 | 400, −0.2px | Read-aloud scripts |
| `chip` | SF Pro | 15 / 1.38 | 500, −0.2px | Chips, word pills, hints |
| `button-secondary` | SF Pro | 15 / 20 | 500, −0.2px | Secondary and tertiary button labels |

- **Allo replaces Roundo.** The design system sets `display` (hero, large-title, title-1 to title-5, button, button-lg) in Roundo. In this project those styles use Allo at the same size and weight. Get it through `HEADING` in [ParentPhone.tsx](https://github.com/danielchungf/dex-device/blob/main/components/previews/ParentPhone.tsx), re-exported from [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx). It resolves to `var(--font-allo), var(--font-nunito), sans-serif` with weight 700, so set `fontWeight` for the 600 and 500 styles. Allo's variable "friendly" cut (weights 100–900) is loaded in [app/layout.tsx](https://github.com/danielchungf/dex-device/blob/main/app/layout.tsx). Don't add Roundo.
- **Body is SF Pro.** [ParentApp.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ParentApp.tsx) sets `-apple-system, BlinkMacSystemFont, 'SF Pro Text', var(--font-geist-sans), sans-serif` on the app root, so SF Pro renders on Apple devices and Geist elsewhere. Root text is 17/22 `content-primary`. This settles the inventory's question 4 and overrides inventory #9 (Nunito for all product UI) for this surface.
- Sizes follow the iOS text styles, so they map one-to-one to Dynamic Type.
- Use tabular numbers for times, durations and counters.
- Use only the sizes above. The inventory's app scale (#10: 12/13/15/17/20/24/28 at 600–800) is superseded: no 24, no 800.

## Layout, spacing, radius, elevation

### Canvas and chrome

- **Screen:** 402 × 874 pt. The status bar takes the top 62 pt. The home indicator is 134 × 5 at 8 pt from the bottom. (Design system sizes were measured on a 390 × 844 frame, and they carry over unchanged.)
- **Page ground:** `background-low`. Grouped areas use `background-mid`.
- **Header buttons:** glass circles at `size-header-button` (52), 20 pt from the sides, just under the status bar. Back is on the left. More or Settings is on the right.
- **Tab bar:** a glass pill floating 16 pt from the sides and 24 pt from the bottom, 66 pt tall, radius 33, with five items 54 pt tall (radius 27). The open tab gets an `rgba(15,16,18,0.08)` fill that slides between items. Icons are 26 pt and have no labels. The bar slides away while a pushed screen is open.
- **Composer:** glass, `size-composer` (54) tall for one line, radius 27, 16 pt from the sides, sitting above the tab bar (102 pt from the bottom). It has a 38 pt add button, the field (placeholder "Message Dex"), and a 38 pt mic that becomes a filled `action-primary` send button once there's text.
- **Scroll clearance:** content scrolls under the chrome and clears it with bottom padding. Content fades to the page color under the top and bottom chrome with a gradient.

### Spacing

Spacing sits on a 4px grid. The design system's tokens come first. Gaps between them use the agreed scale (inventory #12): 4, 8, 12, 16, 20, 24, 32, 40, 48, 64.

| Token | Value | Use |
| --- | --- | --- |
| `space-1` | 4 | Icon-to-label gaps |
| `space-2` | 8 | Tight stacks, chip padding, gap between chips |
| `space-4` | 16 | Screen side margins, card padding |
| `space-6` | 24 | Gaps between sections |
| `space-gutter` | 18 | Chat screen gutter, bubble horizontal padding |
| `space-bubble-y` | 14 | Chat bubble vertical padding |
| `space-section` | 22 | Header inset, gap between chat sections |

### Radius

| Token | Value | Use |
| --- | --- | --- |
| `radius-xs` | 3 | Waveform bars, progress segments |
| `radius-sm` | 8 | Chips, small inputs, thumbnails |
| `radius-md` | 12 | Option cards |
| `radius-lg` | 20 | Cards, sheets, flashcards, bento tiles |
| `radius-xl` | 26 | Chat bubbles, chat cards, postcard |
| `radius-sheet` | 28 | Bottom sheet, playback bar |
| `radius-full` | 9999 | Buttons, pills, avatars, icon buttons |

Write "fully round" one way only: `rounded-full` (inventory #15).

### Sizes

| Token | Value | Use |
| --- | --- | --- |
| `size-control` | 44 | Button and chip height |
| `size-icon-button` | 38 | Composer icons, send |
| `size-play` | 40 | Play button |
| `size-header-button` | 52 | Glass menu and profile buttons |
| `size-composer` | 54 | Chat composer |
| `size-avatar-dex` | 76 | Dex avatar |
| `size-record` | 84 | Record button |
| `size-icon` | 24 | Icons |
| `size-bubble-max` | 320 | Max width of Dex's messages and chat cards |
| `size-bubble-max-user` | 260 | Max width of the parent's messages |

### Elevation

Cards get no shadow, only a `border-muted` hairline (inventory #17). Shadows are for things that float:

| Token | Value | Use |
| --- | --- | --- |
| `shadow-tag` | `0 4px 16px rgba(20,16,40,0.08), 0 0 0 1px rgba(15,16,18,0.04)` | Dex name tag |
| `shadow-image` | `0 6px 18px rgba(20,16,40,0.10)` | Story covers, scene circles |
| `shadow-thumb` | `0 4px 12px rgba(20,16,40,0.10)` | Thumbnails |
| `shadow-sheet` | `0 -10px 40px rgba(15,16,18,0.18)` | Bottom sheet |
| `shadow-glass` | `0 10px 30px rgba(20,16,40,0.10), inset 0 1px 0 rgba(255,255,255,0.95), inset 0 -1px 0 rgba(0,0,0,0.04)` | Glass buttons and bars |

## Motion

**Named moments (design system).**

| Moment | Duration | Curve |
| --- | --- | --- |
| Waveform bars | 0.18s | — |
| Fades, progress | 0.25s | `ease-out` |
| Message rising, sheet sliding | 0.32s | Sheets: `cubic-bezier(.2,.8,.2,1)` |
| Postcard flip | 0.7s | `cubic-bezier(.3,.7,.2,1)` |
| Typing dots (loop) | 1.2s | — |
| CTA attention pulse (loop) | 1.6s | A 12px ring of `action-primary` at 45% spreading to transparent |

**Everything else (inventory).**

- **Durations (#21):** instant 100ms, fast 200ms, base 300ms, slow 500ms, slower 700ms.
- **Springs (#19):**
  - snap: 200ms, no bounce, for presses
  - settle: 400ms, a little bounce, for most UI
  - pop: 500ms, bouncy, for rewards and "it's on his Dex" moments
  - gentle: 600ms, for sheets
- **Writing springs:** use duration plus bounce (`{ type: "spring", visualDuration, bounce }`). Today's shared ones are `SPRING` (0.38s, bounce 0.12) and `SHEET_SPRING` (0.45s, bounce 0.08) in [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx).
- **Curves (#20):** the inventory names four (settle, slide, exit, standard) but doesn't record their values. Until it does, use the design system curves above. Height reveals use `[0.22, 1, 0.36, 1]`, as [`Unfold`](https://github.com/danielchungf/dex-device/blob/main/components/previews/ParentPhone.tsx) and [ProgressBar.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/phone/ProgressBar.tsx) do.
- **Press (#18):** one press everywhere. Shrink to 0.96 while a 2px base compresses, on snap, released with a small overshoot. A primary button also turns `brand-hover`. Rows tint `highlight-muted`. Don't fade opacity to show a press.
- **Chat messages:** a message grows from the corner it was sent from (bottom left for Dex, bottom right for the parent), and its height opens so the thread pushes up. Typing dots pulse in turn.
- **Navigation:** pushed screens (profile, settings, builder) slide in from the right. Tabs crossfade and keep their scroll position.
- **Reduced motion (#28):** every component respects the setting. Springs become instant or a short fade. Loops (typing dots, attention pulse, preview bobbing) stop. Use `useReducedMotion` or `<MotionConfig reducedMotion="user">` at the app root.

## Icons and imagery

- **Set:** Hugeicons (`@hugeicons/core-free-icons`) through the `HugeiconsIcon` wrapper in [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx). It fixes the stroke at 2 pt absolute, whatever the icon's size (`ICON_STROKE`), so a 16 pt close icon and a 24 pt button icon share one line weight. This follows the design system (Hugeicons, 24px, stroke 2–2.2) and inventory #22 (24px, stroke 2).
- **Sizes:** 24 by default, 22 in header buttons, 16–18 inline with text, 26 in the tab bar.
- **Color:** `currentColor` from a content token. Brand and status colors never mark UI state on an icon alone.
- **Hand-drawn exceptions:** `Chevron` and `Plus` (stroke 2.2) and `Check` (2.6) in [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx), and the tab icons (`TABS` in [ParentPhone.tsx](https://github.com/danielchungf/dex-device/blob/main/components/previews/ParentPhone.tsx)). New icons come from Hugeicons.
- **Stickers:** task pictures share one outlined style ([model.ts](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/model.ts) `STICKERS`). Show them with `StickerArt`, optionally in a white badge, or a frosted one over photos.
- **Covers and app art:** story covers are round (74 pt in Explore). App art sits on its tint.
- **People:** the child's photo is a circle with a 2 pt white ring. Dex's avatar is the animated Dex in a `tint-blue-bg` circle, with his name tag (`shadow-tag`) below.
- **Logo:**
  - Use `dex-logo-color` on `background-low` in light, and `dex-logo-white` on dark grounds, purple fills and photography.
  - Never recolor, outline, stretch or rebuild the wordmark.
  - Keep clear space at least the height of the "e" on every side.
  - The SVGs live in the design system's Logos group.

## Components

- **Button** ([ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)). A pill, 44 tall (`md`, 18 pt side padding) or 52 (`lg`, 22 pt).
  - Primary: `action-primary` with an Allo `button` label (or `button-lg`); pressed is `brand-hover`, disabled is `brand-muted`.
  - Secondary: white, 1px `border-secondary-action`, SF Pro `button-secondary` label.
  - Tertiary: no fill or stroke, `content-tertiary` label.
  - One primary per screen or card. Focus is a 2px `border-action` ring at 2px offset.
- **PrimaryButton** ([ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)). The sticky full-width `lg` primary at the bottom of a screen or sheet, 16 pt from the sides.
- **IconButton**. An icon-only circle at `size-control` (44). In the composer, icon buttons are `size-icon-button` (38). In the header, glass buttons are `size-header-button` (52) ([`GlassButton`](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)). Always set an `aria-label`.
- **Chat bubbles** ([ParentPhone.tsx](https://github.com/danielchungf/dex-device/blob/main/components/previews/ParentPhone.tsx): `Bubble`, `Mine`, `Typing`).
  - Dex's messages are on `surface-agent`, left-aligned, max 320. The parent's are on `brand-soft`, right-aligned, max 260.
  - `radius-xl` corners, 18 × 14 padding, `body` text.
  - Timestamps ("Today at 2:31 PM") are centered `footnote`. Typing dots are 7 pt in `content-quaternary`.
- **Suggestion chips** (`Pill` in [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)).
  - 44 tall, `radius-full`, `chip` type, white with a `border-muted` outline, 8 pt apart.
  - They sit under Dex's last message and leave when one is tapped.
  - Selected: `action-primary-muted` fill, `brand-ink` text, `action-primary` outline.
- **Chat cards** (`WeekCard` in [ParentPhone.tsx](https://github.com/danielchungf/dex-device/blob/main/components/previews/ParentPhone.tsx); `DraftCard` and `AppCard` in [ParentApp.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ParentApp.tsx)).
  - Up to 320 wide, `radius-xl`, white with a hairline, no shadow.
  - A `footnote` meta line, an Allo title, the content, then at most one primary and one secondary button.
- **Bento tiles** (`WeekCard`). Each tile is one tint pair, `radius-lg`, 12 pt padding. A `hero` number or an image goes on top, with a `title-5` label and a `caption-1` note in the tile's ink below.
- **Card and rows** (`Card` and `CARD` in [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx); `Line` in [Profile.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Profile.tsx)).
  - The card is `background-high`, a 1px `border-muted` hairline and `radius-lg`.
  - Rows are 16 × 14 with a `body` label on the left and a `content-secondary` value and a chevron on the right. They're separated by hairlines and tint `highlight-muted` when pressed. Minimum height is 44.
- **Section titles** (`SectionTitle` and `SectionLabel` in [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)). `title-3` for a tab's list groups and `title-4` above cards inside a screen. Either can have an optional `footnote` on the right. Always sentence case.
- **Toggle** (`Toggle` in [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)). 51 × 31, a 27 white knob, `action-primary` when on and `#E4E4E7` (gray-200) when off. Green means success, not on. Give it a label naming what it controls.
- **Segmented control** (`Segmented` in [Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx)). A full-width pill track with 48-tall segments. The chosen one sits on a white pill that slides to it. Use it for two or three views of the same thing (Tasks / Insights).
- **Sheet** (`Sheet` and `FloatingSheet` in [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)). `background-high`, `radius-sheet`, `shadow-sheet` and a `sheet-handle` grabber, over a `scrim` backdrop. The title (`title-2`) is on the left with a close button on the right. The main action is a full-width `lg` button in the footer. Tapping the scrim, the close button or pulling down dismisses it. Use `FloatingSheet` for short confirmations.
- **Destructive confirmation** (`DeleteSheet` in [Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx)). A floating sheet in this order:
  - an icon
  - "Delete [name]?"
  - what happens, and the gentler alternative
  - one full-width destructive button
- **Wheel** (`Wheel` in [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)). A snapping time column with 40 pt rows. The middle row is `content-primary` and the others `content-quaternary`.
- **Minutes picker** (`MinutesPicker` in [Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx)). Five preset tiles and Custom in a 3-column grid. The chosen tile is `action-primary` with `on-action-primary` text. Custom opens a 44 pt − / + stepper.
- **Toast** ([ParentApp.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ParentApp.tsx)). A glass pill near the top with a check in an `action-positive` circle and one line of 15 pt medium text. It hides after 2.6s and has `role="status"`.
- **Tab bar** (`AppNav` in [ParentApp.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ParentApp.tsx)). See Layout. Each item has `aria-label` and `aria-current="page"`.
- **Progress.** Inline bars are 6 tall with `radius-xs`, `action-primary` on `surface-agent` (`MakingCard`). The spinner sits on `brand-track`. Onboarding uses [ProgressBar.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/phone/ProgressBar.tsx): 16 tall, a black 6% track and a purple-to-blue gradient fill.
- **Search field** (`ExploreTab` in [Explore.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Explore.tsx)). A pill 50 tall with a search icon, a `body` input and a `content-quaternary` placeholder. Its border turns `action-primary` on focus.
- **Sticker art** (`StickerArt` in [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)). Grayscale at 55% opacity means its routine is off. Always pair that with the toggle state.

## Accessibility

- **Touch targets** are at least 44 × 44 pt (`size-control`). Make small visuals bigger to tap with padding, not by making them bigger.
- **Focus:** every interactive element shows a 2px `border-action` ring at 2px offset on keyboard focus.
- **Contrast:** body text is 4.5:1 or more. Use `content-primary` or `content-secondary` for anything a parent needs to read. Keep `content-tertiary` and `content-quaternary` for placeholders, disabled and non-essential meta. Follow the contrast warnings in Color.
- **Color is never alone.** Status colors come with an icon or a word ("On Oliver's Dex" with a check, a missed day with a dash). Selected states change fill and outline, not only hue.
- **Reduced motion:** follow Motion. Nothing that carries meaning is shown only through animation.
- **Labels:**
  - Icon-only buttons have `aria-label`s that name the result ("Oliver's profile", "Send").
  - Toggles name what they control.
  - Decorative images have `alt=""`.
  - Dex's avatar is labelled "Dex".
- **Dynamic Type:** type styles map to iOS text styles. Layouts must grow vertically and truncate long names rather than overlap.

## Where the code disagrees with this guide

The code is the current working tree, including uncommitted edits.

**Color**

- **The page is blue-grey instead of the tokens.** [ParentApp.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ParentApp.tsx) `PAPER` overrides:
  - `--background-mid` to `#F4F8FC`, and every tab uses it as the page ground instead of `background-low`
  - Dex's bubble to `#E7EDF4` instead of `surface-agent` `#EEEFF1`
  - the parent's bubble to `#D8E8FD` instead of `brand-soft` `#F2E7FF`
  - `--border` to `#E1E7EF` instead of `#00000026`
- **The edge fades hard-code that color.** They use `rgba(244,248,252,0)` in [ParentApp.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ParentApp.tsx), [Profile.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Profile.tsx) and [Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx).
- **Off-token colors:**
  - `#34C759` for the toast check, the saved state and the dock status dot ([ParentApp.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ParentApp.tsx), [Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx), [Profile.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Profile.tsx)). White on it is 2.2:1.
  - `#D92D20` / `#B42318` for delete ([Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx))
  - `#F1EEFF` / `#5B4BC4` for break pills ([ParentApp.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ParentApp.tsx), [Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx))
  - `#E6ECF3` for the segmented track ([Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx))
  - `#F2F2F4` for the close button instead of `overlay-subtle` ([ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx))
  - `#E8E8EC` and `#D7D8DC` for borders and page dots ([Explore.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Explore.tsx), [Apps.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Apps.tsx))
  - `#ECE6FB` in the Premium gradient ([Apps.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Apps.tsx))
- **Off-palette hues:**
  - 12 profile fact tint pairs ([Profile.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Profile.tsx) `FACTS`)
  - five Explore kind colors (`#E5484D`, `#2F80ED`, `#F2711C`, `#2E9E4F`, `#E8A400`; [Explore.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Explore.tsx))
- **Hard-coded theme.** Colors are hex in `THEME` ([ParentPhone.tsx](https://github.com/danielchungf/dex-device/blob/main/components/previews/ParentPhone.tsx)). [globals.css](https://github.com/danielchungf/dex-device/blob/main/app/globals.css) forces `color-scheme: light`, so no token can switch to dark. Its `--color-border-muted` and `--color-border-strong` are `rgb(74 85 101 / …)`, not the black-alpha tokens.

**Type**

- **Sizes outside the scale:**
  - Explore and Routines titles are 24 pt ([Explore.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Explore.tsx), [Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx)).
  - The settings title and the routine name are 30/36 ([Profile.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Profile.tsx), [Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx)).
  - The app sheet title is 26/32 ([Apps.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Apps.tsx)).
  - 14 pt body text appears throughout.
- **Wrong style for the role:**
  - Sheet titles use `title-3` instead of `title-2` ([ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)).
  - The delete title is 22 at 600 instead of 700 ([Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx)).
  - Explore card titles are SF Pro 16 bold instead of `title-5` ([Explore.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Explore.tsx)).
- **Onboarding is still in Nunito.** The onboarding and family-note pieces in [components/flows/phone](https://github.com/danielchungf/dex-device/blob/main/components/flows/phone) ([ChatBar.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/phone/ChatBar.tsx), [SpeechBubble.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/phone/SpeechBubble.tsx), [LanguageSheet.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/phone/LanguageSheet.tsx), [VoiceChat.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/phone/VoiceChat.tsx), which the Family tab uses) set Nunito for body and buttons. They also use 2px `border-muted` strokes and 50 pt controls.

**Buttons**

- **Hand-built buttons don't follow Button:**
  - `AddButton` and Customize are 46/50 tall with Allo 600 labels, including on the secondary ([Apps.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Apps.tsx)).
  - DraftCard's buttons are hand-rolled, and the primary says "Send to Dex" without the child's name ([ParentApp.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ParentApp.tsx)).
  - "Try free for 7 days" is a 34 pt span styled as a button ([Apps.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Apps.tsx)).
- **Tertiary button label** uses `content-secondary`, not `content-tertiary` ([ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)).
- **Inconsistent add labels:** "Add to Dex" / "On his Dex" on the featured cards, but "Add to Oliver's Dex" in the sheet ([Apps.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Apps.tsx)).

**Shape and elevation**

- **Sheets:** radius 38, inset 12 from the screen edges, shadow `0 10px 40px rgba(0,0,0,0.16)`, `bg-black/30` scrim and no grabber, instead of `radius-sheet` 28, `shadow-sheet`, `scrim` and `sheet-handle` ([ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)).
- **Card shadow:** routine cards have a shadow `0 6px 20px rgba(20,30,60,0.10)` ([Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx)).
- **Border widths and radii:** Explore cards use 2px borders and 22 radius ([Explore.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Explore.tsx)). Other off-token radii include 18, 22 and 28 on tiles and cards ([Apps.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Apps.tsx), [Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx)).
- **Off-token sizes:**
  - Header glass buttons are 48, not 52 (`GlassButton` in [ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx)).
  - Dex's avatar is 60, not 76 ([ParentPhone.tsx](https://github.com/danielchungf/dex-device/blob/main/components/previews/ParentPhone.tsx)).
  - The parent's bubble pads 20 × 14, not 18 × 14.
- **Side margins:** Explore uses 20 pt side margins; the other tabs use 16.

**Motion and accessibility**

- **Press scales vary:** 0.9 (day buttons), 0.95, 0.96 and 0.97. None has the compressing base ([ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx), [Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx), [ParentApp.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ParentApp.tsx)).
- **Many one-off springs:** push 0.42/0.05, toast 0.35/0.25, nav 0.4/0.05 ([ParentApp.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ParentApp.tsx)).
- **No reduced-motion check** anywhere in [components/parent-app](https://github.com/danielchungf/dex-device/blob/main/components/parent-app). `ParentPhone.tsx` checks it only for its scripted scenes.
- **Targets under 44:**
  - sheet close button 36 ([ui.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/ui.tsx))
  - detach button 24 ([Profile.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Profile.tsx))
  - weekday buttons 40 ([Routines.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Routines.tsx))
  - carousel dots 5 tall ([Apps.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Apps.tsx))
- **Focus ring:** only `Button` has one. Pills, rows, cards, toggles and glass buttons have none.
- **Copy:** the profile placeholder reads "Tell something about Oliver" ([Profile.tsx](https://github.com/danielchungf/dex-device/blob/main/components/parent-app/Profile.tsx)). Prefer "Tell Dex about Oliver".

## Open questions

1. **Brand pressed violet.** Inventory #1 says `#6A12DB`. The design system's `brand-hover` is `#6A12D6`. This guide uses `#6A12D6`.
2. **Status colors.** The inventory picked:
   - green `#1F9D55` (#4)
   - red `#E5484D` (#5)
   - a gold-family warning amber (#6)
   - one UI blue `#2F7CF6` for links and info (#2)

   The design system has `action-positive` `#5B945C`, `action-negative` `#FF5755` (with `#E5484D` reserved for `record`), `action-notice` `#FF914D` and `action-text` teal for links. This guide follows the design system. Should the inventory values replace them?
3. **Destructive button.** White on `action-negative` `#FF5755` is 3.1:1, below 4.5:1 for a 16 pt label. The design system defines no destructive button. The code's `#D92D20` passes (4.8:1) but isn't a token.
4. **Radii.** Inventory #13 says 16 for cards and 24 for sheets. The design system says 20 and 28. This guide uses the design system.
5. **Card border.** Inventory #17 says to keep the 2px border. The design system's `border-muted` is a hairline. Which width?
6. **Side margin.** Inventory #12 keeps 20 as the app's side margin. The design system's `space-4` is 16. This guide uses 16.
7. **Sheet motion.** The design system says 0.32s on `cubic-bezier(.2,.8,.2,1)`. Inventory #19 says a gentle 600ms spring. The code uses a 0.45s spring.
8. **Curve and spring values.** Inventory #20 names settle, slide, exit and standard, and #19 gives springs as duration plus "a little" or "bouncy", without numbers. Exact values are needed.
9. **Light blue page.** Is it a deliberate design change? `PAPER` was introduced because the neutral grey looked muddy. If it stays, it needs to become a token in the design system.
10. **Dark mode.** The Copilot tokens (`brand-*`, `surface-agent`, tints, postcards, glass, `scrim`) have no dark values, and inventory #26 asks for dark values on every semantic token.
11. **Onboarding typeface.** Should the onboarding flows in `components/flows/phone` move from Nunito to SF Pro and Allo, matching the rest of the app?
12. **Off-palette hues.** Should the profile fact tints and Explore kind colors join the planned expanded palette (new 100–600 hue scales), or fold into the four existing tint pairs?
13. **Floating overlay shadow.** There's no token for the menu and popover shadow that inventory #17 asks for. The code uses `0 12px 40px rgba(20,30,60,0.18)`.
