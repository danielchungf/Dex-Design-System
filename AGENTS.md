# Dex Design System: notes for agents

Building or reviewing anything for Dex? Read the guide for the surface you're working on before you write any UI or copy. The paths below are relative to this file.

| You're working on | Read |
| --- | --- |
| The Dex Pro site, the Dex Lite store theme, or any marketing or press page | `guides/marketing-site.md` |
| The parent app (Copilot): any iPhone screen, chat, sheet or component | `guides/parent-app.md` and `tokens/tokens.json` |
| The device's round screen: flows, the character, collectibles, docking | `guides/device.md` |

Rules for every surface:

- Use the values in the guides and `tokens/tokens.json`. Don't make up new colors, sizes, radii, shadows or springs. If a value is missing, check the guide's "Not specified yet" or "Open questions" section and ask the person you're working with.
- Each guide has a section called "Where the code disagrees". It lists code that doesn't follow the guide yet. Don't copy those patterns into new work.
- Headings use Allo in the parent app and on the Dex Pro site. Never add Roundo. The device uses Nunito.
- Use sentence case everywhere. No all-caps labels.
- Copy never names outside design references (other companies, products or sites). Describe what Dex does.
- The logos are in `logos/`. Use them as they are. Never redraw the wordmark.
