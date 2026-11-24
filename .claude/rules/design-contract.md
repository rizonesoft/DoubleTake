---
trigger: always_on
---
# Design Contract Rule

## Contract
- Authoritative UI contract: `design/SPEC.md`, `design/README.md`, and Darkroom mockups in `design/mockups/darkroom/Scan.dc.html` and `design/mockups/darkroom/Review.dc.html`.

## Tokens and icons
- Token source: `design/tokens.json`.
- Brand icon masters live in `design/brand/icon.svg` and `resources/brand/icon-256.png`.

## Never
- Never add raw `#RRGGBB` or `0xRRGGBB`, hardcoded `rgb()` or `ColorF`, or literal spacing, radius, or font size where a token in `design/tokens.json` exists.
- Never add an inline unmanaged SVG, an emoji as an icon, or an unapproved backdrop.
- Never change visual look or copy without updating `design/SPEC.md` and the Darkroom mockup in the same commit range.

## Static lint
- Run `python scripts/design-lint.py` (`strict` mode, `.conclave/design-lint.json`, enforced by `scripts/hooks/pre-commit`).

## Rendered check
- No built-app render command exists today; each surface section must build or name its own rendered check.
- Planned built-app capture harness: `D02 T01 §10` in `todo/02-app/TODO-01-application-shell.md` and `D03 T03 §11` in `todo/03-screens/TODO-03-history-settings.md`.
