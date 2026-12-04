# Marketing sites style guide

Covers Dex's two consumer sites. Dex is a handheld camera that helps kids aged 3–8 learn a new language; parents follow along in the Dex app. The sites sell Dex to those parents (and to grandparents and gift buyers).

| Site | Status | Where it lives | Where to see it |
| --- | --- | --- | --- |
| Dex Pro | In exploration. Pieces to pick from, not a finished site | [components/dex-pro-site](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site) in this repo | `/previews/dex-pro-site`, each piece full screen at `/previews/dex-pro-site/<piece>` |
| Dex Lite | Live | Shopify theme, private repo `Worldexlab/dex-website-lite-shopify` | The store's home page (`templates/index.json` → one `dex-preview-v2` section) |

- **How they relate.** Same brand (logo, logo colors, voice, press, families), separate builds. Dex Pro is Next.js and React; Dex Lite is Liquid, CSS and plain JS. Nothing is shared in code: when a piece moves from one to the other, it is rebuilt.
- **Pages that share the Dex Pro kit.** What's new on Dex ([HowDexWorks.tsx](https://github.com/danielchungf/dex-device/blob/main/components/previews/HowDexWorks.tsx), `/guest/whats-new-on-dex`), the creator brief ([CreatorBrief.tsx](https://github.com/danielchungf/dex-device/blob/main/components/previews/CreatorBrief.tsx), `/guest/creator-brief`), and the media and internal briefs ([MediaBrief.tsx](https://github.com/danielchungf/dex-device/blob/main/components/previews/MediaBrief.tsx), [InternalBrief.tsx](https://github.com/danielchungf/dex-device/blob/main/components/previews/InternalBrief.tsx)). They use the same page color, finish inks and Allo.
- **Sources.** Dex Pro code as of Dec 4, 2026; the Dex Lite theme at commit `395ac9b` (Nov 25, 2026); the [Dex design system](https://claude.ai/artifact/1d6hUZXCnDgzHqAgeUcE6Z) for brand colors and logo rules; the team's Dec 1, 2026 brief for direction.

Last updated 2026-12-04.

## Principles

### Dex Pro (from the Dec 1 brief)

1. **Playful and premium, not a generic tech page.** It should feel connected to real family life. Bold color, things to tap, small surprises.
2. **Real, warm, candid family visuals.** Kids using Dex outdoors and at home, with family around them. No studio-only product shots up top.
3. **Loosen type and color.** Less heavy black text, and never black text on the blue. Use brand-color accents. Handwriting-like details are welcome, for example the hand-drawn underline in the family hero.
4. **Approachable for everyday buyers.** Write for parents and grandparents, not tech insiders. Explain by showing.
5. **Strong visuals, minimal opening copy.** The first view gets one line and one button. Playful details carry the rest.
6. **The hero is video-led,** on the new family footage.
7. **The product card keeps the interactive 3D model** and adds photos or video of Dex in use.
8. **Show, don't tell.** Every feature is demonstrated, not described (the library's own rule, [DexProSite.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/DexProSite.tsx)).
9. **For now, light only and blue only.** As of Dec 1 the site has no dark theme and shows Dex Pro in blue only. The code keeps dark stages and the red and yellow finishes, but they are not shown.
10. **Copy is a team job.** Words in the prototypes are placeholders until the team writes them.

### Shared with Dex Lite

- The logo, its three colors, and the rule never to recolor, outline, stretch or rebuild the wordmark.
- Real family footage and photos in the hero, under one big line.
- A press band right under the hero, with the same eight outlets: WIRED, Good Morning America, TechCrunch, Fast Company, The Strategist, Stuff, Yahoo, Techlicious.
- Hand-drawn or handwritten accents on a key word in a headline.
- Pill-shaped main buttons, one main action per view.
- Animation turns off with reduced motion.

## Voice and copy

Follow the Dex design system's voice: short, direct, conversational; talk to the parent as "you"; celebrate what the child does ("Mia said 12 new words this week"), not tasks done.

### Headlines

- A few words, as big as the space lets them be. One idea per headline.
- Sentence case, always.
- Say what Dex does for the family, in plain words.
- Good examples from the code: "Discover the world in Spanish", "Dex speaks your family's language", "Point Dex at something", "Mornings, in four taps.", "What should we do today?", "Four ideas. Pick one.", "Everyday moments build a love of languages".
- Use a period only when a headline is a set of short beats ("Four ideas. Pick one."). Otherwise leave it off.

### Ledes

- One sentence, two at most, under the headline ([kit.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/kit.tsx) `Lede`).
- Tell the reader what to do or what they'll see: "Move Dex over the meadow and click to take a photo. Dex says what it is, in the language you pick."
- Concrete beats general: "Tell Dex. It makes a plan, and puts it on your child's Dex."

### Calls to action

- A short verb that names the outcome: "Get Dex Pro", "Pre-order", "Turn on sound", "Make it", "Next".
- One main button per view. Put the price in the button only on the product card or a buy-led hero ("Pre-order for $279").
- After an action, confirm it in the button itself ("In your bag").
- Small helper lines are friendly and specific: "Drag to turn", "Nothing there. Try the apple, the guitar or the butterfly", "You found all three!", "1 of 3 found".

### Numbers and claims

- Lead with the number, then what it means: "12%: Lighter in small hands." "90%: Less background noise, with the new microphone."
- Every number and claim must be confirmed by the team before launch. Price ($279) and ship date ("Ships December 8") are in the prototypes; treat them as unconfirmed.
- Reviews are real and attributed. The review cards in [proof.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/proof.tsx) are samples and must be replaced before anything ships. Dex Lite uses real, named reviews.

### Avoid

- Naming outside design references in on-page copy. **On-page copy never names other companies, products or websites used as design references.** Describe what Dex does instead. Code comments may say where an idea came from; titles, idea lines, captions, notes and headings may not.
- Title Case ("Meet Dex — The Language Learning Camera", "Turn Curiosity into Lifelong Memories").
- All-caps labels.
- Tech jargon and spec lists in the first views.
- Long paragraphs. If a section needs more than two sentences, show it instead.

## Color

### Brand colors (from the design system)

| Token | Value | Use on the sites |
| --- | --- | --- |
| `brand-red` (red-400) | `#FF5755` | Logo "d". Accents, stickers, celebration |
| `brand-blue` (blue-400) | `#2196F3` | Logo "e". Accents, stickers |
| `brand-yellow` | `#FAC013` | Logo "x". Fills only, with dark text (`#222229`, 9.5:1). Never text or icons on light grounds (1.7:1 on white) |
| `action-primary` (purple-400) | `#8125F6` | The app's action color. Not a Dex Pro site color |
| Primary Black (gray-1000) | `#222229` | The design system's body text color |

Brand colors are for brand moments and accents, never to show state.

### Dex Pro stages

A stage is what a section sits on ([kit.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/kit.tsx)).

| Stage | Background | Text | Use |
| --- | --- | --- | --- |
| `paper` | `#fbfaf7` (`PAPER`) | `#171717` | The site's warm white. Default for sections |
| `white` | `#ffffff` | `#171717` | A section that is a card on the page, or full-bleed media |
| `dark` | `#0e0e10` (`NIGHT`) | `#f5f5f4` | The device lit up. Not used while the site is light only |
| `ink` | `var(--ink)` | `var(--on-ink)` | A statement band in the finish color |

- **Page:** `#f7f5f0` (`PAGE`), for the library page, What's new and the briefs. `PAGE_DARK` `#18181b` is the library page in the dark, not used now.
- **Sunk surfaces:** `#f3f2ee` and `#ebe9e3` (`--dps-sunk`, `--dps-sunk-2`), for tiles and the product card's model well.
- **Finish ink (blue, the only one shown):** `--ink` `#0d45d2`, `--on-ink` `#ffffff` (7.5:1), `--text-ink` `#0d45d2` (6.9:1 on `PAGE`).
- **Other finishes (in code, not shown):** red `#f2484d` / text `#d6363b`; yellow `#f7d330` / on-ink `#3d3200` / text `#8a6a00`.
- **3D model bodies:** blue `#0d45d2`, red `#d6585b`, yellow `#e2d86c` ([viewer.ts](https://github.com/danielchungf/dex-device/blob/main/components/device3d/viewer.ts)).

### Dex Pro accent colors in the video hero

From [videoHero.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/videoHero.tsx):

| Element | Value |
| --- | --- |
| Top bar | cream `#f8ede6` (first hero), `#ffffff` (family heroes); text `#2b1d16` |
| Hero frame behind the video | `#1d1a16` |
| Shade over the video | warm brown `rgba(20,14,8, 0.18–0.45)`, darkest where the words sit and at the bottom |
| Language stickers | red `#ff5b5b`, blue `#2496f3`, yellow `#fbc02d`, green `#2fb35f`, purple `#8b5cf6`, all with white text |
| Main button | red `#f2484d`, raised edge `#b92a2f`, white text |
| Hand-drawn underline | `#fbc02d` |
| Press band | `#fbc02d`, label `rgb(43 33 0 / 0.7)` |

### Text colors (Dex Pro)

- Headlines: `#171717` on light stages, white over footage.
- Ledes: Tailwind `neutral-600` (`#525252`, 7.5:1 on paper); `opacity-70` on dark.
- Muted helper text: `neutral-500` (`#737373`, 4.5:1 on paper). Don't go lighter for anything people need to read.
- Words over footage: white with `text-shadow: 0 2px 24px rgba(0,0,0,0.25)` and the shade gradient behind.
- On the blue: white only. Black on `#0d45d2` is 2.8:1 and fails.

### Dex Lite palette

From `assets/dex-preview-v2.css` and `dex-preview-v2-production-style.css` (the home page):

| Variable | Value | Use |
| --- | --- | --- |
| `--dex-cream` | `#fdf8f1` | Page background |
| `--dex-ink` | `#383838` | Headings and strong text (11.1:1 on cream) |
| `--dex-body` | `#655f57` | Body text (6.0:1) |
| `--dex-yellow` | `#f1c65d` | Main button fill (gold) |
| `--dex-yellow-border` | `#e7bb4f` | Main button's 4px edge |
| `--dex-red` | `#ff5755`, overridden to `#f1c65d` | Was the button red; the production look turns it gold |
| `--dex-logo-yellow` | `#fac013` | Logo yellow |
| `--dex-blue`, `--dex-coral`, `--dex-peach`, `--dex-green-deep`, `--dex-purple` | `#6cb2ec`, `#d94c38`, `#fa886d`, `#6e9b2f`, `#8125f6` | Highlight words |
| Highlight yellow, green | `#eecf7d`, `#bcd48d` | Highlight words over the hero video |
| `--dex-blue-tint`, `--dex-yellow-tint` | `#eaf3fc`, `#fbf0d4` | Tinted section grounds |
| Press band | `#eecf7d` | "Featured in" band |
| Footer | `#f8f1e7` | Footer ground |
| Focus ring | `#106b9c`, 3px, offset 4px | All interactive elements |

Other Dex Lite pages use Shopify's color schemes in `config/settings_data.json` (scheme-1 `#ffffff` / `#121212`, scheme-2 `#f3f3f3`, scheme-3 `#242833`, scheme-4 `#121212`, scheme-5 `#334fb4`, and two custom schemes `#4a3aff` and `#8125f6`).

## Type

### Families

| Site | Headings | Body | Accent |
| --- | --- | --- | --- |
| Dex Pro | Allo (`--font-allo`, via Tailwind `font-ui`) | Allo | Hand-drawn SVG underline, no handwriting font |
| Dex Lite home | DM Sans | DM Sans | Gochi Hand for highlight words |

- Allo is loaded once in [app/layout.tsx](https://github.com/danielchungf/dex-device/blob/main/app/layout.tsx): `AlloVariableFriendly.woff2`, weights 100–900, upright only. [globals.css](https://github.com/danielchungf/dex-device/blob/main/app/globals.css) maps `--font-ui` to it.
- Headings use Allo. The design system names a different display face; in this project Allo replaces it at the same size and weight.
- Allo is variable: use in-between weights where a headline needs it (760 for the 3D hero, 850 for the video heroes).

### Dex Pro styles

| Style | Size | Weight | Line height | Tracking | Notes |
| --- | --- | --- | --- | --- | --- |
| Video hero line | `clamp(2.3rem, 6.7vw, 6.8rem)` | 850 | 0.95 (0.98 family hero) | -0.035em | `text-balance`, soft shadow |
| 3D hero line | `clamp(3rem, 7vw, 8rem)` | 760 | 1.02 | -0.035em | Overrides Display |
| `Display` | `clamp(2.1rem, 5vw, 3.9rem)` | 700 | 1.02 | -0.035em | Section headline, `text-balance`, `h3` by default; pass `as="h1"` or `"h2"` |
| `Title` | `clamp(1.6rem, 3.2vw, 2.4rem)` | 700 | 1.06 | -0.03em | A headline inside a section |
| Big stat (What's new) | `clamp(2rem, 3.6vw, 2.75rem)` | 700 | 1 | -0.03em | In `--text-ink` |
| `Lede` | 17px, 19px from 761px | 500 | relaxed (1.625) | — | Max width 34rem |
| Review quote | 21px, 23px from 761px | 600 | 1.3 | -0.02em | |
| `Cta` label | 16px | 600 | — | -0.01em | |
| `Choice` label | 15px | 600 | — | -0.01em | |
| Sticker and pill text | 12–16px on stickers, or sized to the headline | 850 | 1 | -0.01em | |
| Helper text | 13–15px | 600 | — | — | |
| `Eyebrow` | 13px | 600 | — | 0.12em | Currently all caps; see mismatches |

### Handwriting accent

- Dex Pro: a marker underline under one word ("language"), two strokes in `#fbc02d`, drawn left to right as the hero comes in. Hidden on phones (≤760px).
- Dex Lite: highlight words (`<em>` in `h1` and `h2`) set in Gochi Hand, weight 400, at 1.3125em of the heading.
- Use one accent per headline, on the word that matters.

### Dex Lite sizes

- Hero `h1`: 64px / 80px from 1200px; 48px / 66px at 761–1199px; 36px / 48px at ≤760px; 32px at ≤374px.
- Section `h2`: 52px from 1200px, 44px at 761–1199px, 30px at ≤760px, line height 1.12. Reviews heading one step smaller (40px, 36px, 26px).
- FAQ question 18px (16px on phones); answer 17px.
- Main button 18px, 17px on phones.

## Layout

### Dex Pro

- **Breakpoints:** phone ≤760px, wide from 761px (`min-[761px]`). Two-column sections switch at 900px. Others: 520px and 1100px (library chrome), 700px (point-and-shoot meadow goes from 4:5 to 16:9).
- **Max widths:** 84rem for heroes and point and shoot; 72rem for general content; 60rem for the product card; 44rem for a centered heading block; 48rem for a paragraph under a centered headline; 34rem for a lede.
- **Gutters:** 20px on phones, 48px from 761px (`px-5`, `px-12`).
- **Section rhythm:** 40px top and bottom on phones, 64px from 761px for a standard stage; 64px and 96px for a feature section such as point and shoot.
- **Video hero:** `min(54rem, 92dvh)` tall inside the library, the full `100dvh` on its own. Bar 64px tall, 80px from 761px. Button sits 8% from the bottom.
- **Full bleed:** heroes, point and shoot, and photo sections run edge to edge (`bleed`). The 28px rounded frame around each piece is library chrome, not the site.
- **Corners:** cards 24px, the meadow 28px, buttons and chips fully round.

Mobile behavior:

- The bar's "Get Dex Pro" button hides on phones; the menu button shows instead.
- Family hero stickers: four on the word on a wide window; on a phone, up to eight in a two-by-two grid above and below the line.
- Press band: one row on a wide window; the label over wrapped logos on a phone. Logo height `min(18px, (100vw − 104px) / 16)` on phones, `min(34px, 2.4vw)` from 761px.
- Point and shoot: no pointer to follow on a phone. A tap moves Dex there and takes the photo, and the page still scrolls (`touch-pan-y`).
- Review cards: a horizontal snap row of cards 82% wide with arrow buttons on phones; a two-column wall from 761px.

### Dex Lite

- **Breakpoints:** 760/761px, 1000px, 1200px, 1600px; small-phone tweaks at 374px and 360px.
- **Gutter:** `clamp(24px, 5vw, 72px)`.
- **Section padding:** `clamp(44px, 5vw, 72px)` top and bottom, doubled around the discovery and reviews sections.
- **Hero:** `56.25vw` tall, min 720px, max 1000px; 800px on phones.
- **Header:** a white floating card inside the hero, 20px from the top, 80px min height, 20px corners (64px tall, 16px in from the edges on phones).
- **Purchase:** two columns, `610fr / 590fr`, 48px gap; stacked on phones.
- **Corners:** buttons 99px; review posters 24px (22px on phones), 4:5; "what's included" box 16px.

## Imagery and video

- **Family footage first.** The Dex Pro hero uses `public/dex-pro-site/video/hero-family.mp4` with `hero-family.jpg` as the poster: an 18-second cut of the Dec 1 selects, lightly warmed. It is a placeholder until the graded cut arrives. Check the launch-ready cut before building around it.
- **What the footage shows:** kids using Dex in the real world (a sunny garden, the stables, an apple), candid and warm. No posed studio shots in the hero.
- **Photos:** real families with Dex, cropped with `object-position` to keep faces and the device in frame. Example alts: "A boy points his yellow Dex at a guitar", "Two children at an aquarium hold up Dex to the jellyfish".
- **Product:** the live 3D model ([DexModel.tsx](https://github.com/danielchungf/dex-device/blob/main/components/device3d/DexModel.tsx)) in blue, with a real screen recording or capture on its face. Use it where people can turn it (3D hero, product card) or where it follows a story (point and shoot, scroll reveal).
- **Flags:** SVG at 3:2 with rounded corners and a white ring on stickers. Each language cycles through the countries where it's spoken.
- **Press logos:** SVG, drawn black (`brightness-0`), except Good Morning America and Techlicious, which keep their own colors. Each links to its article and opens in a new tab.
- **Logo:** the color logo (`/phone/dex-logo.png`) on the cream or white bar only, never on footage or a color band. Height 1.575rem on phones, 1.8rem from 761px. Clear space at least the height of the "e".

### Video hero rules

1. One line and one button over the footage. Nothing else in the first view.
2. Muted, looping, inline, decorative (`aria-hidden`). Never autoplay sound.
3. Always put the warm shade behind the words, so they read over a bright sky and a dark stable alike.
4. The bar (logo, buy button, menu) sits above the footage, not over it.
5. With reduced motion, show the poster frame and don't play.
6. Any video with speech needs captions. The hero has none because it has no sound.

## Motion and interaction

Dex Pro uses Framer Motion.

| What | Values |
| --- | --- |
| Default ease | `cubic-bezier(0.23, 1, 0.32, 1)` |
| Button press | `scale(0.97)`, 150ms; the raised red key moves down 4px on press, up 2px on hover, in 100ms |
| Stickers in | spring, bounce 0.35–0.45, 0.5s, from 0.4–0.6 scale with a turn |
| Language change in the first hero | every 1900ms; a tap changes it now |
| Underline draw | 0.55s per stroke, starting at 0.5s, second stroke 0.4s later |
| Word wiggle | 0.7s, first at 1.8s, then every 2.6s until first tapped |
| Camera flash | white, 0.75 → 0 opacity in 0.45s |
| Sound toggle | fades and scales from 0.92 in 0.3s |
| In-view loading | 3D models mount only within 300px of the viewport; recordings play only while on screen |

- **Scroll-driven pieces** (scroll reveal, every side) pin a stage and move the 3D model with the scroll, one detail at a time. They hold on each detail for the first and last 30% of its scroll.
- **3D:** draggable where it's the subject, with a "Drag to turn" hint that fades in after 1.2s and goes once touched.
- **Sound:** silent to start. One big "Turn on sound" button at the bottom of a demo; once on, a small mute button in the corner with moving bars. Only one demo plays sound at a time.
- **Reduced motion:** every piece checks `useReducedMotion`. Videos stop on their first frame, stickers and pills fade instead of bouncing, the underline appears without drawing, the flash is skipped, scroll-pinned sections become static, and smooth scrolling turns off.

Dex Lite: buttons transition in 0.16s on `cubic-bezier(.23,1,.32,1)`. Under `prefers-reduced-motion: reduce`, all transitions and animations in `.dex-v2` are switched off.

## Components and sections

The library shows four pieces for now (the three video heroes and point and shoot). The rest are kept in [pieces.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/pieces.tsx) and come back by adding their ids to `SHOWING`.

### Dex Pro

| Section | File | Rules |
| --- | --- | --- |
| Full-bleed video hero | [videoHero.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/videoHero.tsx) `VideoHero` | "Discover the world in [language]", the language on a sticker that changes in the logo's colors; one raised red button |
| Video hero, family | `VideoHeroFamily` | "Dex speaks your family's language", "language" underlined by hand; a tap adds language stickers; flat red button, 10% bigger from 761px |
| Video hero, falling languages | `VideoHeroDrop` | Same line; a tap drops a language pill that piles up at the bottom. Tap a pill to pop it. Clears when the pile reaches the bar |
| Press band | `PressBand` in [videoHero.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/videoHero.tsx) | Directly under the hero. "Featured in" and eight linked logos on yellow |
| Point and shoot | [pointShoot.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/pointShoot.tsx) | After the hero. Five languages to pick, a sound button, a meadow with an apple, a guitar and a butterfly; Dex's screen is the viewfinder. Shows the word and "apple in Spanish"; counts finds |
| Interactive 3D hero | [hero.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/hero.tsx) `ThreeDHero` | Kept, not shown. Blue Dex Pro, draggable, with headline, lede, price button and ship date |
| Scroll reveal, every side, what comes with Dex, in motion | [hero.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/hero.tsx) | Kept, not shown. One detail of the hardware per scroll step or list item |
| What's new on Dex Pro | `HardwareUpgrades` in [hero.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/hero.tsx) | Dex docks and its screen comes on; three big stats in the blue |
| Product card (`pdp-card`) | `PdpCard` in [hero.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/hero.tsx) | Max width 60rem, 24px corners, white. Model left (square on phones), details right: "Kids 3–8 · 16 languages", name, one line, price, ship date, full-width Pre-order, what's in the box |
| Demos: one word in every language, routine builder, what should we do today, choose an activity | [demos.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/demos.tsx) | Each feature shown working, a few taps each |
| Parent app pieces | [app.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/app.tsx) | Made on the parent's phone, then playing on Dex |
| Review cards | [proof.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/proof.tsx) | Quote large, the feature it's about playing on a round screen in the blue ring |
| Kit: `Display`, `Title`, `Lede`, `Eyebrow`, `Cta`, `Choice`, `SoundToggle`, `TeamNote` | [kit.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/kit.tsx) | Use these instead of one-off styles. `TeamNote` (dashed) is for the team only and never ships |
| Library and full screen | [DexProSite.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/DexProSite.tsx), [FullScreen.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/FullScreen.tsx), [piecesMenu.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/piecesMenu.tsx) | Review chrome, not the site. ← and → step between pieces, Esc goes back |

Product card rules (from the brief):

- Keep the draggable 3D model and add photos or video of Dex in use beside it.
- Make it feel as premium as the product. The three tiles under the button read unfinished; replace or redesign them.
- One button. Price, ship date and what's in the box sit next to it.

### Dex Lite

Home page (`sections/dex-preview-v2.liquid`), top to bottom:

1. **Hero:** video with poster, floating header with "Shop Dex", the line "Real Play. Real Language. Real Connection." with each "Real" as a highlight word, and the sub line from settings.
2. **Early proof:** "Featured in" press band.
3. **Discovery:** "The hands-on way to learn a language naturally", the snap → learn → speak demo.
4. **Family:** "Dex speaks your family's language", the language pair picker, the family film.
5. **Everyday:** "Make learning part of your family's day", scenes to swipe.
6. **Story:** the personalized story demo (Mia's First Campout).
7. **Reviews:** "Loved by 15,000+ families around the world." with rating and review posters.
8. **Purchase:** product gallery, color, quantity, price, express pay, returns and warranty, what's included.
9. **FAQ**, newsletter, footer.

Product page (`templates/product.json`) section types: `main-product`, `dex-awards`, `dex-kol-slide`, `pr-carousel`, `apps`, `dex-feature-flow`, `dex-multiple-language`, `dex-media-text`, `dex-image-masonry`, `dex-media-grid`, `dex-media-tabs`, `dex-feature-grid`, `dex-review`, `dex-spec`, `dex-faq` (`proof` and `dex-family-learning` are disabled). The header group uses `dex-header`.

Dex Lite buttons: gold `#f1c65d` pill, 4px `#e7bb4f` edge, `#2d1d12` label, weight 600, 56px min height. Secondary actions (Amazon, more reviews, more FAQs) are underlined links or plain pills.

## Accessibility

- **Contrast.** Body text at least 4.5:1, large text (24px, or 18.66px bold) at least 3:1. Check every pair against its real ground.
  - White on the blue `#0d45d2`: 7.5:1. Black on it: 2.8:1, so never use black or near-black text on the blue.
  - White on the red button `#f2484d`: 3.6:1. Passes only for large bold labels. At 16–17px it fails.
  - White on the yellow sticker `#fbc02d`: 1.7:1, fails. Put `#222229` on yellow (9.5:1).
  - White on the green sticker `#2fb35f`: 2.7:1, fails. White on red `#ff5b5b` and blue `#2496f3`: about 3.0–3.1:1, large text only.
  - Dex Lite highlight colors on the cream fail as text: `#6cb2ec` 2.2:1, `#fa886d` 2.3:1, `#bcd48d` 1.5:1, `#eecf7d` 1.4:1. Use them only over the dark hero video, or darken them.
- **Over video.** Keep the shade gradient and text shadow under every word on footage.
- **Video controls.** Any video that plays longer than 5 seconds by itself needs a visible pause control. Reduced motion alone is not enough.
- **Captions.** Every film with speech gets captions (a `<track>` or burned-in text). Spoken words in demos also show on screen, as the word pill in point and shoot does.
- **Sound.** Never autoplay sound. Sound starts only from "Turn on sound".
- **Keyboard.** Every tap target is a real button or link, reachable by keyboard, with a visible focus ring. Playful extras (stickers, pills) must not trap focus. Each interactive demo needs a keyboard path to its main result.
- **Reduced motion.** Respect `prefers-reduced-motion` everywhere (see Motion).
- **Alt text.** Describe who is doing what with Dex ("A girl holding Dex points at fruit on the kitchen counter, her grandmother and father beside her"). Decorative video, shades and flags next to a language name get empty alt or `aria-hidden`. Press logos use the outlet's name.
- **Targets.** At least 44px for buttons; `Cta` is 48px, `Choice` 40px min (raise to 44px).
- **Headings.** One `h1` per page (the hero line), then `h2` per section.

## Differences, mismatches and open questions

### Dex Pro vs Dex Lite

| | Dex Pro | Dex Lite |
| --- | --- | --- |
| Build | Next.js, React, Tailwind, Framer Motion | Shopify Liquid, CSS, plain JS |
| Type | Allo throughout | DM Sans, Gochi Hand highlights |
| Page | `#fbfaf7` paper, white | `#fdf8f1` cream |
| Main button | Red `#f2484d`, white label | Gold `#f1c65d`, dark brown label |
| Press band | `#fbc02d` | `#eecf7d` |
| Hero | Video, cream or white bar above it, one line, one button | Video, floating white header card, three-line headline and sub line |
| Product | Live 3D model | Photos and product gallery |
| Header CTA | "Get Dex Pro" | "Shop Dex" |

### Where the code differs from this guide

1. `Eyebrow` in [kit.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/kit.tsx) is all caps with 0.12em tracking; so are "Starts at", "Tasks" and day labels in [demos.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/demos.tsx). The brand says no all-caps labels.
2. The scroll reveal's first beat is Title Case: "Meet Dex — The Language Learning Camera" ([hero.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/hero.tsx) `BEATS`). Dex Lite also has Title Case: "Turn Curiosity into Lifelong Memories", "Creative Hour", "Outdoor Adventures".
3. Sticker, press band and underline colors are close to the logo colors but not the tokens: `#ff5b5b`, `#2496f3`, `#fbc02d` instead of `#FF5755`, `#2196F3`, `#FAC013`.
4. Yellow and green stickers use white text (1.7:1 and 2.7:1). The design system says yellow is a fill with dark text.
5. The red buttons' white 16–17px labels are 3.6:1.
6. Two hero buttons exist: a raised red key (`HeroButton`) and a flat red pill (`BarButton`). Pick one.
7. The product card is 3D only, with no photos or video, and still has the three tiles the brief called unfinished.
8. The video heroes have no visible pause control. Dex Lite hides its hero pause button unless it has keyboard focus.
9. The falling-language pills are `tabIndex={-1}`, and the point-and-shoot meadow responds only to pointer and touch, with no keyboard path.
10. Dex Pro text uses Tailwind's neutrals (`#171717`, `#525252`) rather than the design system's grays (`#222229`, `#5f616c`).
11. The library still carries dark stages, the theme switcher's logic and the red and yellow finishes, though the site is light and blue only.
12. [kit.tsx](https://github.com/danielchungf/dex-device/blob/main/components/dex-pro-site/kit.tsx) still frames the product direction as being "for early adopters"; the brief now asks for everyday buyers. The preview registry's description (updated Nov 25) still describes both directions side by side.
13. The Dex Lite home loads Roundo and Hanken Grotesk, then overrides both with DM Sans and Gochi Hand, so two font downloads go unused. Its headings are not in Allo.
14. No `<track>` captions in the Dex Lite home section, which includes a family film.
15. The Dex Lite theme calls itself a "Lite test theme" for an A/B test of the home page. Every other page uses the original theme's fonts and Shopify color schemes.

### Open questions

1. Which hero wins? Three video variants are in the library; the outcome of the Dec 3 review isn't recorded here. The 3D hero's "Point. Snap. Say it." was felt to be too restrained.
2. When does the graded footage arrive, and will the app be composited in as planned?
3. Handwriting: keep it to drawn marks (the underline), or add a handwriting face like Dex Lite's?
4. Does Dex Pro keep Allo for body text, or add a separate reading face?
5. One red for buttons: `#f2484d`, `brand-red` `#FF5755`, or something darker that passes 4.5:1 with white?
6. Are $279, "Ships December 8", "16 languages" and the hardware stats (12% lighter, 90% less noise) final?
7. Will Dex Lite move to Allo and the Dex Pro kit, or stay a separate look?
8. When do the dark theme and the red and yellow finishes come back, if at all?
9. Who replaces the sample reviews with real ones, and from which source?

### Couldn't verify

- Whether the Dex Lite repo's `main` is exactly what the live store has published.
- The final family footage, the copy, and the Dec 3 review decisions.
