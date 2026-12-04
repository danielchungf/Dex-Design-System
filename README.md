# Dex Design System

How Dex looks, sounds and behaves on each surface. Designers, engineers and AI agents building anything for Dex start here.

Dex is a handheld camera that helps kids aged 3–8 learn a new language. Parents follow along in the Dex app.

## The guides

| Surface | Guide | What it covers |
| --- | --- | --- |
| Marketing sites | [guides/marketing-site.md](guides/marketing-site.md) | The Dex Pro site (in exploration) and Dex Lite (a test theme for the store's home page) |
| Parent app (Copilot) | [guides/parent-app.md](guides/parent-app.md) | The iPhone app parents use, 402 × 874 pt |
| Device | [guides/device.md](guides/device.md) | Dex's 480 × 480 round touchscreen, sized in `cqw` |

Each guide covers voice, color, type, layout, motion, imagery, components and accessibility. Each also lists where today's code differs from the guide, and the questions that are still open.

## Also in this repo

- [tokens/tokens.json](tokens/tokens.json): every design token from the Dex design system, with values for light and dark and a usage note on each. The parent app is built from these.
- [logos/](logos): the wordmark in color ([dex-logo-color.svg](logos/dex-logo-color.svg)) and white ([dex-logo-white.svg](logos/dex-logo-white.svg)).

## Shared across all surfaces

- **Brand.** The logo and its three colors: red `#FF5755`, blue `#2196F3`, yellow `#FAC013`. Use the color logo on white or light grounds. Use the white logo on dark grounds, purple fills and photography. Never recolor, outline, stretch or rebuild the wordmark. Keep clear space of at least the height of the "e" on every side.
- **Typefaces differ by surface.** In the parent app and on the Dex Pro site, headings use Allo. The design system names Roundo, and Allo replaces it at the same size and weight. Parent app body text is the iPhone's system font. The device uses Nunito for everything.
- **Sentence case** everywhere. No all-caps labels.
- **Celebrate the child's progress, by name.** Write "Mia said 12 new words this week", not "3 activities completed".
- **Page copy never names outside design references.** Describe what Dex does.

## Using it from another project

**Read it on GitHub.** The guides are plain Markdown.

**Point Claude Code at it.** Clone this repo next to your project:

```bash
git clone https://github.com/danielchungf/Dex-Design-System.git
```

Then add this line to your project's `CLAUDE.md`:

```
@../Dex-Design-System/AGENTS.md
```

[AGENTS.md](AGENTS.md) tells the agent which guide to read for which surface.

**Keep a pinned copy in a repo.** Add it as a submodule:

```bash
git submodule add https://github.com/danielchungf/Dex-Design-System.git design-system
```

## Sources and status

- **Parent app tokens** come from the Dex design system on claude.ai, last changed Oct 15, 2026. `tokens/tokens.json` is a copy, taken Dec 4, 2026.
- **Device rules** come from the Dex UI Inventory. All 28 of its decisions were agreed on Nov 13, 2026. Most device code hasn't been moved onto them yet.
- **Marketing rules** come from the Dex Pro site code, the Dex Lite theme (`Worldexlab/dex-website-lite-shopify`) and the team's Dec 1, 2026 brief.
- **Code links** go to `danielchungf/dex-device`, where the prototypes live. You need access to that repo to open them.

Last updated Dec 4, 2026.
