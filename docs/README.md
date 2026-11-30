# CarePill documentation

Version 2026-11-25, rev. 3. These documents were rebuilt from the app in this repository (`index.html`, commit `55aede1`) and updated for the UI fixes listed in `DESIGN_SYSTEM.md` §10a and the accessibility fixes for users aged 60+ in §10b. They replace the earlier design-handoff versions, whose differences from the app are listed in `DESIGN_SYSTEM.md` §11.

| File | Content |
|---|---|
| `DESIGN_SYSTEM.md` | Layout, colours, typography, spacing, radius, elevation, motion, components, accessibility. Each value is marked R (rendered measurement), S (read from the app's CSS) or A (assumption). |
| `SCREEN_INVENTORY.md` | Every onboarding screen, app tab and overlay in the current flow, including the Meet Anna screen. |
| `tokens.css` | CSS custom properties and component recipes with the same values. |

## How the values were measured

- **Browser and states:** headless Chromium at 428×926 with the app's default props. 41 screen states were walked through in English, and in German and Russian where relevant.
- **Measurement:** `getComputedStyle` and `getBoundingClientRect` on every visible button, input, text and container.
- **Borders:** Chromium reports 1.5px borders as 1px, so border widths are taken from the CSS source.

## Open issues in the app

Fixed (see `DESIGN_SYSTEM.md` §10a and §10b): buttons rendering in Arial, compressed buttons on Medication Details, missing focus and pressed states, text below 14px, low-contrast text, small touch targets, windows closing without animation, partial reduced-motion support, keyboard focus leaving open windows and the language not being saved (§10d).

Still open (`DESIGN_SYSTEM.md` §10), waiting for a decision:

- Props vs code fallbacks for `emergencyColor` and `highContrast` (item 7).
- Onboarding track declared 6420px wide for 6848px of screens (item 9).

## Visual component library

The repository `Design-System-Care-Pill-App` has a visual library with components captured from this app (pages "Verified App Components" and "Spec Audit"). It uses the same values as these documents. Update PR: https://github.com/tkachovat1785-wq/Design-System-Care-Pill-App/pull/1
