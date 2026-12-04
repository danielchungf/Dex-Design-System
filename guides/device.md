# Dex device style guide

The Dex device is a handheld camera for children aged 3–8 who are learning a new language. Its screen is a 480 × 480 px round touchscreen. Under it are two physical buttons: the big round button (the shutter) and the small button with three lines. This guide covers everything drawn on that round screen. It does not cover the parent app or the marketing site. Those have their own guides in this folder.

- **Units.** Screen content is sized in `cqw`. The device sets `containerType: "size"` on the screen ([DexDevice.tsx](https://github.com/danielchungf/dex-device/blob/main/components/devices/DexDevice.tsx)), so 1cqw is 1% of the screen's diameter: 4.8 px on the 480 px screen. Every size in this guide is in cqw, with device px in brackets where useful.
- **Dark in practice.** The screen is black (`SCREEN_BACKGROUND` defaults to `#000`, [background.ts](https://github.com/danielchungf/dex-device/blob/main/components/screen/background.ts)). Flows sit on black, on the device's own violet sky, or on sky photos. The device's values are the dark theme.
- **Who reads it.** Mostly children who can't read yet. Pictures, motion and Dex's voice carry the meaning. Text is for the learned word and for an adult glancing at it.
- **Last updated:** 2026-12-04.
- **Status:** The 28 decisions in the [Dex UI Inventory](https://claude.ai/artifact/K78o2PPg68Pz1iznVBdtLA) were agreed on Nov 13, 2026 and are the rules here (referred to as #1–#28). The code has not been migrated to them yet. See [Where the code disagrees](#where-the-code-disagrees-with-this-guide).

**Sources and precedence.** The order is:

1. The UI Inventory decisions (#1–#28) for color, type, spacing, radius, elevation, motion, targets and progress.
2. The [Dex design system](https://claude.ai/artifact/1d6hUZXCnDgzHqAgeUcE6Z) for voice, brand colors and the logo. Its type and buttons are for the parent app, not the device.
3. The design notes in [`design/`](https://github.com/danielchungf/dex-device/blob/main/design/) for docking mode and the character rig.
4. The code shows how patterns behave today. It is not a source for values where it differs from 1–3.

## Principles

- **The screen is a circle.** Place things from the middle, never from an edge or a corner. There are no corners to put things in.
- **One thing at a time.** One task, one word, one focused item. The routine shows one task, Words learned shows one word, and the backpack carousel focuses only its centre item.
- **Big targets.** At least 15cqw for anything a child taps, and 20cqw for the main action (#27).
- **Art loud, UI quiet.** Pills, bubbles, rows and controls stay plain: white, dark glass, one accent. The color and personality come from Dex, the stickers, the collectibles and the sky (#25).
- **No numbers on progress.** Progress is something you can see fill up (the marble jar), never a count or a percentage (#23). Count badges were removed on purpose ("numbers add noise"). A clock or timer is fine "for whoever can read one", but it never carries the meaning on its own.
- **Sound and voice lead.** Every task must work from pictures, motion and Dex's voice ([dex-docking-mode.md](https://github.com/danielchungf/dex-device/blob/main/design/dex-docking-mode.md), Constraints). Text is never the only way to understand a screen.
- **Never an empty black screen.** A black disc reads as off. When nothing else is on, the device sky turns slowly behind everything ([DeviceSky.tsx](https://github.com/danielchungf/dex-device/blob/main/components/screen/DeviceSky.tsx)).

## Voice and sound

Dex is the voice of the device. The design system's voice rules apply: celebrate progress, not finished tasks; keep it short; use the child's name.

| Rule | Example from the prototypes |
|---|---|
| Greet in the language being learned, with the child's name, then say one plain thing | "Buenos días, Olivia. It's a beautiful sunny day!" ([Master.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Master.tsx)) |
| One short line per beat, about 4–5 s | Good morning: 3.6 s. Navigation talk: 5 s |
| Say what to do, concretely | "Time to pack your backpack!" (not "get ready for school") |
| Short words on screen | "Good morning!", "Bedtime!", "All done!" ([Routine.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Routine.tsx)) |
| The learned word big in the new language, the child's language small under it | manzana / apple ([Words.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Words.tsx)) |
| Sentence case. No all-caps labels | "Words learned", "Today's weather" |

- **Dex speaks once he has arrived.** He grows to full size over 0.6 s, and his speech waits 420 ms (`SPEAK_IN`, [Navigation.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/Navigation.tsx)) so he doesn't start talking from the wrong place.
- **Listening is a state, not a beat.** After he asks something, he listens (`character-listen` on) until the child does something. He doesn't fill the silence.
- **Thinking reads as work, not as a spinner.** When he's searching, the sky fills with what he's looking through ([SearchBubbles.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/SearchBubbles.tsx)), for about 6 s.
- **Every try counts.** In Say it, each press is a try and fills a third of the sticker ([SayIt.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/SayIt.tsx)).
- **Quiet where it says so.** Routines have no sound effects: the celebration and the timeout are silent (decision, 2026-11-09). While a docked routine waits for a task set for later, there's no voice and no Dex.
- **A timeout is a nudge.** The rim glows red twice, softly, and the routine moves on. How to keep it from feeling like a telling-off is still open.

## Color

The UI palette is small and fixed. Art palettes (the character, collectibles, confetti, sky) are kept apart from it and never used to signal UI state.

### UI palette (device)

| Name | Value | Use |
|---|---|---|
| `ground` | `#000000` | The screen behind every flow |
| `content-on-dark` | `#FFFFFF` | All text and glyphs on the screen |
| `brand` | `#8125F6` | Dex's violet: the device sky's wash, magic glows. The one saturated UI color (#1) |
| `brand-pressed` | `#6A12DB` | Pressed step of `brand` (#1) |
| `brand-text-on-dark` | `#AD6DFF` | Violet text on dark. `#8125F6` text on dark fails (2.66:1) (#1) |
| `gold-500` | `#FFC428` | Reward and celebration: the backpack's magic light, the current step's ring (#3) |
| `gold-600` | `#FFB300` | Deeper gold: filled try marks, gold accents (#3) |
| `success` | `#4CD964` | Done: a cleared routine step, the green check, the closing ring (#4) |
| `danger` | `#FF4848` | Timeout: the rim's red glow (#5) |
| `warning` | From the gold hue; value not set | Agreed in #6. Nothing on the device uses it yet |
| `info` | `#2F7CF6` | The one UI blue: links and info (#2). Rare on the device |
| `sticker-navy` | `rgb(30 40 80)` | Only as the sticker shadow (see [Elevation](#elevation-the-sticker-shadow)) |

Rules:

- Gold means reward or celebration. Never use it for text on a light background (#3).
- Green and red are paired with a shape or motion: the check, the ring closing, the red glow and the shrug. Never color alone.
- On the light parent app the matching steps are `#1F9D55` (green) and `#E5484D` (red). Don't use those on the device.
- `#222229` (near-black, #7) is the app's text color and the dark theme's base. On the device it's only for text on a white bubble.

### Art palettes (not UI)

| Art | Values | Where |
|---|---|---|
| Dex's skin | `#86cdff` → `#4c97f1`, shade `#2f6fd6`. Trunk `#7cc5ff` → `#4f9bf3` | [build.mjs](https://github.com/danielchungf/dex-device/blob/main/design/dex-rig/build.mjs) |
| Dex's pink, navy, neck | Pink `#ffc4e0` → `#f79ac9`. Navy `#34449f` → `#252f80`. Neck `#4a90ec` → `#3b7be0` | [build.mjs](https://github.com/danielchungf/dex-device/blob/main/design/dex-rig/build.mjs) |
| Dex's red sweater (default) | Top `#ff7474` → `#f1477a`, cuffs `#ffd95c` → `#f9b23a`, shorts `#2b378f` | [costumes.ts](https://github.com/danielchungf/dex-device/blob/main/components/dex/costumes.ts) |
| Confetti | `#ff5a5f` `#ff9f1c` `#ffd23f` `#4cc96f` `#35a7ff` `#a06cff` `#ff7ac6` | [Confetti.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Confetti.tsx) |
| Gold puff (a sticker landing) | Light `rgb(255 186 0)`, ring `rgb(255 224 80)` | [Backpack.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Backpack.tsx) `PUFF_GOLD` |
| Day sky (flow backdrop) | `#d3ecfc` → `#a9daf6` → `#7fc4ed`, sunlight `rgba(255,243,196,0.5)` at upper left | [sky.ts](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/sky.ts) |
| Device sky | Violet wash `rgb(129 37 246)` and a slow field of white stars | [DeviceSky.tsx](https://github.com/danielchungf/dex-device/blob/main/components/screen/DeviceSky.tsx) |
| Magic motes | Violet `rgba(129,37,246,0.95)`, lilac `rgba(167,99,255,0.9)`, pink `rgba(232,121,249,0.95)` | [magic.ts](https://github.com/danielchungf/dex-device/blob/main/components/screen/magic.ts) |
| Charging green (dock) | `rgb(184 230 162)`, `rgb(122 196 124)`, `rgb(64 148 92)`. Soft, never neon | [charge.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/charge.tsx) |
| Time-of-day skies (dock) | Photos: morning, day (meadow), evening, night | [Rest.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Rest.tsx) |
| Logo colors | Red `#FF5755`, blue `#2196F3`, yellow `#FAC013`: illustration and brand moments only | Design system |

## Type

**Nunito for everything on the device** (#9), set once at the root of the screen. Line height is always 1.

| Step | cqw | Device px | Job | Weight in use today |
|---|---|---|---|---|
| caption | 5 | 24 | Timer pill, small labels, the child's-language word under the learned word | 800 |
| label | 6 | 29 | Word pill | 700 |
| title | 8 | 38 | Task title, "All done!" | 900 |
| word | 11 | 53 | The learned word | 900 |
| display | 17 | 82 | The clock, the charge number | 800–900 |

- Nothing a child reads goes below caption (5cqw, 24 px) (#11).
- The five steps are the only sizes. Agreed weights for each step aren't set yet. The column above is what the code does now.
- Use `tabular-nums` for clocks, timers and the charge, so the digits don't jump.
- Long titles wrap onto balanced lines (`textWrap: "balance"`) inside a max width. The routine uses 62cqw.
- The word pill never wraps. A word longer than the pill scrolls through it (see [Word pill](#word-pill)).

### Text on sky

White text over a photo or sky needs a soft shadow tinted to the sky under it, never pure black. The code uses two sizes of shadow, one for large text and one for small:

| For | Recipe in use | Where |
|---|---|---|
| title, word, display | `0 0.6cqw 2.5cqw rgb(0 30 40 / 0.5)` | Routine task title, "All done!" |
| caption | `0 0.3cqw 1.5cqw rgb(<sky tint> / 0.5–0.7)` | Words learned, weather |

The tint follows the backdrop: `rgb(0 30 40)` on the rooms, `rgb(0 20 60)` on blue sky, `rgb(0 50 20)` on the meadow. Which recipe becomes the token isn't decided (see [Not specified yet](#not-specified-yet)).

## Layout on a round screen

- **Measure from the middle.** Place things as distances out from the centre (`ENTRY.side: 36` in [Navigation.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/Navigation.tsx)). It's the only landmark both sides can be placed against and still come out symmetrical.
- **Check the rim at every height.** At `y` cqw below or above the middle, only `sqrt(50² − y²)` cqw of half-width is left before the glass ends. Fit the outermost corner of the outermost element, with margin. The Dex FM transport sits 33cqw below the middle, and its outer corners land at about 46 of the 50 available ([DexFm.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/DexFm.tsx)).
- **Optical centre.** When there's weight along the bottom (controls, Dex), lift the main picture slightly above the true middle: 4cqw in Dex FM.
- **The bottom edge belongs to Dex.** He peeks up from it, and the backpack comes up out of it. Keep the main content a little above the centre line so the space under it is his.
- **The rim is a channel.** The routine countdown is a ring at radius 47 (of a 0–100 box), 4 wide. While a ring owns the rim, nothing else goes there. The status bar is off and the dock's charge visual stays off the rim, because two rings read as one thing.
- **Clip to the circle.** Every full-screen layer is `rounded-full overflow-hidden`.

### Spacing

One 4px scale for both surfaces (#12), converted at 4px = 0.833cqw:

| px | 4 | 8 | 12 | 16 | 20 | 24 | 32 | 40 | 48 | 64 |
|---|---|---|---|---|---|---|---|---|---|---|
| cqw | 0.833 | 1.667 | 2.5 | 3.333 | 4.167 | 5 | 6.667 | 8.333 | 10 | 13.333 |

### Radius

- **Everything is fully round:** buttons, pills, avatars, slots, shortcuts and the screen itself. Use `rounded-full`, the one radius token (#14, #15).
- A soft rectangle inside a circle looks like a mistake. Dark pills are fully round, not 2.6cqw (#14).

### Elevation: the sticker shadow

Two levels, for stickers and collectibles only (#16):

| Level | Value | When |
|---|---|---|
| Resting | `drop-shadow(0 1.6cqw 2cqw rgba(30, 40, 80, 0.35))` | A sticker sitting on the screen |
| Lifted | `drop-shadow(0 2.2cqw 2.6cqw rgba(30, 40, 80, 0.4))` | Held, picked, or the hero of a capture moment |

- Use `drop-shadow` (follows the die-cut outline), not `box-shadow`.
- UI pieces (pills, controls) don't get the sticker shadow. White bubbles get a soft navy shadow of their own.

## Motion

Motion on the device is how it answers. It should feel physical, like a toy, not like a web page fading.

### Press

**One press for everything** (#18): shrink to 0.96 while a 2px base (0.42cqw) compresses, on the snap spring, and release with a small overshoot. No opacity fades, no color swaps.

### Spring presets (#19)

Written as duration plus bounce (`type: "spring", visualDuration, bounce`).

| Preset | Duration | Bounce | For |
|---|---|---|---|
| snap | 200 ms | none | Presses |
| settle | 400 ms | a little | Most UI |
| pop | 500 ms | bouncy | Rewards, a sticker or bubble popping in |
| gentle | 600 ms | — | Sheets, large surfaces |

### Curves (#20)

| Name | Value | For |
|---|---|---|
| settle | `[0.22, 1, 0.36, 1]` | Things arriving and coming to rest |
| slide | `[0.32, 0.72, 0, 1]` | Screens and apps moving in: push and pop, the app circle growing |
| exit | `[0.4, 0, 1, 1]` | Things leaving |
| standard | `[0.4, 0, 0.2, 1]` | Two-way changes: the app circle shrinking back |

### Durations (#21)

| instant | fast | base | slow | slower |
|---|---|---|---|---|
| 100 ms | 200 ms | 300 ms | 500 ms | 700 ms |

### Patterns

- **Opening an app.** It grows out of the shortcut that opened it as a circle (`clip-path: circle()`) to radius 150%, so it covers the screen from any origin, on the slide curve ([Master.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Master.tsx)). Going back, it shrinks into the same shortcut on the standard curve and fades out over the last quarter, so it doesn't leave a coin on the shortcut. An app opened by the big button grows from the bottom edge, over the button.
- **Screen to screen.** Push slides in from the right, and back slides out to the right, on the slide curve ([FlowStage.tsx](https://github.com/danielchungf/dex-device/blob/main/components/screen/FlowStage.tsx)).
- **Popping in and out.** Bubbles and pills scale up from small on a spring. They leave with a quick swell and are gone (`UNPOP`: scale 1 → 1.08 → 0 over 300 ms, [VoiceNotes.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/VoiceNotes.tsx)), like a bubble popping, not a picture being put away.
- **Dex arrives from the bottom edge** and leaves by sliding out below it. He doesn't fade or unmount.
- **The camera to the sky.** When the screen becomes Dex's, the camera view fades out and the device sky comes up behind him.
- **Loops are slow.** Idle motion (floating thoughts, breathing stars, sticker bob) runs over seconds, so nothing idle asks to be looked at.

### Reduced motion (#28)

Every component respects the reduced-motion setting through the presets: springs become instant, or a fade. Loops stop. Content that only moves to show itself (a scrolling word pill) must still be fully readable when it doesn't move.

## Character and art

- **Dex** is a blue elephant: big ears, a trunk, glasses, a tuft. By default he wears a red sweater with yellow cuffs and navy shorts. He's drawn and moved in code ([rig.ts](https://github.com/danielchungf/dex-device/blob/main/components/dex/rig.ts), [DexCharacter.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex/DexCharacter.tsx)): every pose is reached on a spring, overshot a little and settled, and anything hanging off him (ears, tuft, trunk, arms) trails and settles.
- **Costumes** ([costumes.ts](https://github.com/danielchungf/dex-device/blob/main/components/dex/costumes.ts)) never cover his eyes, glasses, brows or trunk. His ears and his blue always stay in view.
- **How much screen he takes** is set by `character-size` ([deviceBus.ts](https://github.com/danielchungf/dex-device/blob/main/components/screen/deviceBus.ts)):
  - `rest`: peeking in at the bottom while the screen belongs to something else.
  - `near`: resting, 10% bigger.
  - `called`: listened to, but sharing the screen.
  - `big`: the screen is his.
- **Stickers, not icons.** Activities, shortcuts and routine steps are die-cut sticker illustrations, not line icons. Routine art is a set of outlined stickers ([dex-docking-mode.md](https://github.com/danielchungf/dex-device/blob/main/design/dex-docking-mode.md)).
- **Art style.** The art direction board ("Dex art styles") names a "plump vinyl matte with glossy accents" style. It's drawn for ages 3–8, mostly 5–6, and each style is checked at small size inside a circle. The rest of the board couldn't be read.
- **Collectibles** are loud on purpose: stickers that pop and fill with color, the backpack that swallows them in a puff of gold, glass memory orbs ([collectibles/](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/)). Quiet UI is what lets this art carry (#25).
- **Sky.** The device sky (violet wash and stars) when nothing is on, the day sky gradient behind flows, time-of-day photo skies on the dock, and weather effects behind and in front of Dex ([WeatherEffects.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/WeatherEffects.tsx)).
- **Sparkles** are all cut from one four-point star (`STAR_CLIP`, or the thin `SPARK_CLIP` for glints). On the black screen a spark has a white core, and the violet lives in its glow ([magic.ts](https://github.com/danielchungf/dex-device/blob/main/components/screen/magic.ts)).
- **Logo.** Use the white wordmark on the dark screen. Never recolor, outline, stretch or rebuild it. Keep clear space of at least the height of the "e" on every side.
- **Hardware.** The device comes in blue (the default since Nov 2026), red and yellow ([DexDevice.tsx](https://github.com/danielchungf/dex-device/blob/main/components/devices/DexDevice.tsx), [device3d/](https://github.com/danielchungf/dex-device/blob/main/components/device3d/)). Screen art doesn't change with the finish.

## Components and patterns

### Navigation

[Navigation.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/Navigation.tsx), [FlowStage.tsx](https://github.com/danielchungf/dex-device/blob/main/components/screen/FlowStage.tsx), [Master.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Master.tsx), [DexDevice.tsx](https://github.com/danielchungf/dex-device/blob/main/components/devices/DexDevice.tsx)

- At rest, the camera view is the wallpaper. One entry point per side, 19cqw wide, 36cqw out from the middle and a shade above the centre line.
- After 5 s untouched, Dex comes up from the bottom thinking. Tapping him (a 58 × 38cqw area over him) makes the screen his.
- **Big button:** take, open, done, or hold to talk. **Small button:** next, or back. Holding the small button for 500 ms is a long press.
- Back always returns to where you were, with the same thing still lit.

### Backpack carousel

Reference: [Rest.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Rest.tsx) (`CAROUSEL`). Today's backpack: [Backpack.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Backpack.tsx), [Spotlight.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Spotlight.tsx), [AllView.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/AllView.tsx)

- **Five items in view, with only the centre one focused** (#24). The centre item is larger, read aloud and tappable. One focused item makes it clear which one the child means.
- The neighbours are smaller and softer. The next ones out peek in at the rim, small and faded, so it's plain there are more. It wraps forever.
- The dock's shortcut carousel shows the shape: centre `x 0, scale 1, opacity 1`; next `x 25cqw, scale 0.85, opacity 0.85`; edge `x 41cqw, scale 0.62, opacity 0.4`; hidden beyond `x 55cqw`. It turns on a spring (`visualDuration 0.45, bounce 0.15`).
- It turns by drag (25cqw per item), by flick, and with the small button one step at a time.
- Items are stickers with the resting shadow. The focused item can take the lifted shadow.

### Marble jar (progress)

To build, from [MemoryJar.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/MemoryJar.tsx) and the routine's step tray in [Routine.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Routine.tsx)

- Marbles drop in and settle. The jar is always visible, and there are never any numbers (#23).
- It replaces the try dots and the progress bar on the device. The bar stays only for onboarding questionnaires in the app.
- The routine's step tray shows the states to keep: current is white with a gold ring and 1.12× larger; done is green with a check; ahead is a faint wash of white; missed is faded.

### Word pill

[SayIt.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/SayIt.tsx) `WordPill`

- Dark glass pill, fully round, white text at the label step (6cqw), Nunito, one line.
- Centred under the sticker (81% down the screen by default).
- Maximum width 46cqw. A longer word scrolls right to left through it, with faded ends, 3.2 s per pill width, and a 1.6em gap before it comes round again.
- It pops in from 0.6× on a spring and leaves in 0.18 s.

### Speech and thought bubbles

[VoiceNotes.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/VoiceNotes.tsx) `Thought`, [SayIt.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/SayIt.tsx)

- White, with one shadow cast by the whole bubble, so a lobe reads as part of the outline and not as a circle laid on top.
- A thought builds out of Dex's head (dot → lobe → bubble, 120 ms apart, on the pop spring) and unpops in reverse. It floats as one piece, 0.8cqw over 3.8 s, and sits above Dex.
- A bubble holds one thing: a word, a voice, a picture. Text inside a white bubble uses the dark text color.

### Avatars

[VoiceNotes.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/VoiceNotes.tsx), [WalkieTalkie.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/WalkieTalkie.tsx), [VoiceChat.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/VoiceChat.tsx), [VoiceNoteInbox.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/VoiceNoteInbox.tsx)

- A family member's photo in a circle with a solid white rim, plus a drop shadow.
- A tappable avatar is at least 15cqw.
- The size scale isn't set. The inventory counts seven sizes in use, among them 10.8, 11.5, 22, 44 and 50cqw, with rims from 0.65 to 1.8cqw.

### Transport controls

[DexFm.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/DexFm.tsx) `Transport`

- Back, play/pause, forward in one row, 33cqw below the middle. Play/pause sits on a white disc, with its glyph about half the disc's size. Back and forward are bare white glyphs.
- A long, weak scrim along the bottom third keeps white glyphs readable over bright photos: `transparent 58% → rgb(0 0 0 / 0.26) 80% → rgb(0 0 0 / 0.5) 100%`. Glyphs carry `drop-shadow(0 0.3cqw 0.7cqw rgba(0,0,0,0.55))`.
- Play and pause swap in place: the old glyph shrinks away as the new one grows through it.
- Play is the main action (20cqw). Back and forward are at least 15cqw.
- Play and pause glyphs come from the one system icon set (#22).

### Toasts

None exist, and there's no design for one. A pre-reader can't read a toast. Until one is designed, say it with Dex's voice and a picture.

## Accessibility

- **Touch targets:** at least 15cqw (72 px), and 20cqw (96 px) for main actions (#27), until the screen's physical size is known.
- **Color is never the only signal.** Done gets a check, the timeout gets a shrug and a glow, and the current item is bigger. Pair every status color with a shape, a size change or motion.
- **Reduced motion:** see [Motion](#reduced-motion-28).
- **Real buttons.** Anything tappable is a `<button>` with an `aria-label`, not a `div` with `onClick`.
- **Disabled** must look different, not just ignore the tap.
- **Loading** is Dex thinking (the ring of stars, or the sky filling with what he's looking through), never a bare spinner.
- **Contrast.** White on the dark screen is the text default. Violet text uses `#AD6DFF`, and gold is never text.
- **Readable from across the room** on the dock. The clock and the task use the display and title steps.

## Where the code disagrees with this guide

| Area | Code today | Guide |
|---|---|---|
| Typeface | `body` is `Arial, Helvetica, sans-serif` ([globals.css](https://github.com/danielchungf/dex-device/blob/main/app/globals.css) line 39). Nothing sets Nunito at the screen root. Only six device files set `var(--font-nunito)`: [SayIt.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/SayIt.tsx) and five in [docking/](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/) | Nunito at the screen root (#9) |
| Type sizes | Off-scale: 5.8 and 5.4cqw ([SayIt.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/SayIt.tsx)), 5.4 ([Words.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Words.tsx)), 15 and 3.6 ([Weather.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Weather.tsx)), 18 ([Rest.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Rest.tsx)), 9, 12 and 5.5 ([DemoNav.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/DemoNav.tsx)) | 5 / 6 / 8 / 11 / 17 only |
| Word pill radius | `rounded-[2.6cqw]` ([SayIt.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/SayIt.tsx) line 116) | Fully round (#14) |
| Golds | `255 196 30` ([Magic.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Magic.tsx) line 34), `255 205 64` ([Routine.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Routine.tsx) line 194), `#ffd76a` ([Confetti.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Confetti.tsx) line 12) | `#FFC428` / `#FFB300` (#3). Only [Backpack.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Backpack.tsx) matches |
| Sticker shadow | Off-preset: `1.4cqw 2cqw /.35` ([Charm.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Charm.tsx)); `1.6cqw 2cqw /.3` and `0.5cqw 0.6cqw /.25` ([Album.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Album.tsx)); `1.4cqw 1.8cqw /.4` ([Spotlight.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Spotlight.tsx), [Open.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Open.tsx)); `1.2cqw 1.6cqw /.3` ([Open.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/Open.tsx)); `rgba(0,0,20,.35)` ([MagicBall.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/MagicBall.tsx)) | Resting and lifted only (#16) |
| Press | `whileTap` scale 0.86 and 0.9 ([DexFm.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/DexFm.tsx)), 0.92 ([VoiceChat.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/VoiceChat.tsx), [WalkieTalkie.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/WalkieTalkie.tsx), [VoiceNotesFamily.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/VoiceNotesFamily.tsx)), 0.95 ([VoiceChat.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/VoiceChat.tsx)), 0.97 ([NavCoverflow2.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/NavCoverflow2.tsx)). The hardware buttons use `active:scale-95` ([DexDevice.tsx](https://github.com/danielchungf/dex-device/blob/main/components/devices/DexDevice.tsx)) | 0.96 with a 2px base, on snap (#18) |
| Springs | About 45 one-off settings, e.g. `0.35/0.3` (Rest `LIGHT`), `0.42/0.34` (VoiceNotes `POP`), `0.3/0.3` (WordPill), and 39 stiffness/damping pairs | Four presets (#19) |
| Curves | slide defined three times under two names: `OPEN_EASE` ([Master.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Master.tsx)), `SLIDE_EASE` ([Words.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Words.tsx), [Routine.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Routine.tsx)), plus inline in [FlowStage.tsx](https://github.com/danielchungf/dex-device/blob/main/components/screen/FlowStage.tsx). Near-copies like `[0.55, 0, 0.8, 0.3]` and `[0.16, 1, 0.3, 1]` | Four named curves (#20) |
| Durations | App open and close 0.6 s ([Master.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Master.tsx)), camera-to-sky 0.55 s ([Navigation.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/Navigation.tsx)), push/pop 0.4 s ([FlowStage.tsx](https://github.com/danielchungf/dex-device/blob/main/components/screen/FlowStage.tsx)), pill exit 0.18 s | 100 / 200 / 300 / 500 / 700 (#21) |
| Touch targets | Dex FM back/forward 10cqw and play disc 17cqw ([DexFm.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/DexFm.tsx)). Voice note avatar 10.8cqw ([VoiceChat.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/VoiceChat.tsx)). Back arrow is a 9cqw text glyph ([DemoNav.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/DemoNav.tsx)). Spotlight items 13cqw | 15cqw minimum, 20cqw main (#27) |
| Real buttons | Dock shortcuts are a `motion.div` with `onClick` ([Rest.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Rest.tsx) line 542) | `<button>` |
| Reduced motion | 28 of 69 animated files in `flows/dex`, `screen` and `dex` never check it, including [Navigation.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/Navigation.tsx), [Master.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Master.tsx), [AllView.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/AllView.tsx), [VoiceNotes.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/VoiceNotes.tsx) and [FlowStage.tsx](https://github.com/danielchungf/dex-device/blob/main/components/screen/FlowStage.tsx) | All of them (#28) |
| Word pill, reduced motion | A word longer than 46cqw stops scrolling and is cut off at the pill's edge | Fully readable without motion |
| Color only | Say it try dots: `#ffb300` filled vs `#d9dee8` empty, with no other difference ([SayIt.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/SayIt.tsx) line 224) | Shape or motion as well. Marble jar (#23) |
| Off-palette text | Say it bubble word in `#1b2a5e` ([SayIt.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/collectibles/SayIt.tsx) line 211) | `#222229` on white (#7) |
| Text-on-sky shadows | Five recipes across [Routine.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Routine.tsx), [Words.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Words.tsx), [Weather.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Weather.tsx), [Rest.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Rest.tsx), [charge.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/charge.tsx) | One large and one small recipe |
| Backpack layout | No 5-item carousel. The backpack uses Spotlight sticker layouts and the AllView honeycomb | Centre-focused carousel (#24) |
| Carousel taps | The dock carousel turns a tapped side item to the middle ([Rest.tsx](https://github.com/danielchungf/dex-device/blob/main/components/flows/dex/docking/Rest.tsx)) | Only the centre item is tappable (#24). Confirm before reusing that behaviour |
| Progress | No marble jar. The precursors are the try dots, the routine tray and MemoryJar | Marble jar (#23) |
| States | Disabled looks the same as enabled. No loading state anywhere. No focus styles | Visible disabled state, Dex-thinking loading |

## Open questions

From the UI Inventory, still unanswered:

1. Figma links for Design System 2.0 and the device files, so the dark values can come from the Figma tokens instead of being derived.
2. What are the round screen's physical diameter and pixel density? This sets the real touch-target minimum in #27.

Two of the inventory's questions are now answered:

- The marketing sites live in [components/dex-pro-site](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site) (Dex Pro) and the `dex-website-lite-shopify` Shopify theme (Dex Lite). See [marketing-site.md](marketing-site.md).
- The parent app uses the iPhone's system font for body text and Allo for headings, not Nunito. See [parent-app.md](parent-app.md). Nunito stays the device's typeface.

### Not specified yet

The decisions leave these values open. Don't make them up per screen: add them here once decided.

- The warning amber's exact value, and its darker text step (#6).
- The dark text step for success green (#4).
- Bounce values for settle and pop, and gentle's bounce (#19).
- Which text-on-sky shadow recipe becomes the token.
- The dark pill fill. Today it's `rgb(38 36 31 / 0.65)` (word pill) and `rgb(0 30 40 / 0.28)` (timer pill).
- The weight for each type step.
- The avatar size scale.
- Bubble corner radius (the Say it bubble uses 5cqw).
- The icon stroke width on the device, at cqw sizes.
- From [dex-docking-mode.md](https://github.com/danielchungf/dex-device/blob/main/design/dex-docking-mode.md): how the red timeout can be a nudge rather than a telling-off, and whether the docked screen takes touch.
