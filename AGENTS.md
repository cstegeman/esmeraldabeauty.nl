# esmeraldabeauty.nl

Shopify theme for esmeraldabeauty.nl. The storefront is in Dutch.

## Layout

- `theme/`: the Shopify theme source. Theme authoring rules are in
  `theme/AGENTS.md`, which comes from Shopify's base theme. Read it before
  editing anything in `theme/`, and do not edit it.
- `package.json`: npm scripts wrapping Shopify CLI. Everything runs from the
  repo root.

## Commands

- `npm run dev`: local preview with a temporary development theme.
- `npm run pull`: pull the remote theme into `theme/`.
- `npm run push`: push `theme/` to the remote theme.
- `npm run check`: run Theme Check on `theme/`.

The scripts target store `dkyuup-xt` and theme `214892216650`
("EB - in ontwikkeling").

## Working with the remote theme

- Merchants also edit the theme in the Shopify theme editor, which changes
  `theme/config/settings_data.json`, `theme/templates/*.json` and the
  `theme/sections/*-group.json` files. Run `npm run pull` before starting work
  and commit what comes back, so editor changes are not overwritten.
- `npm run push` overwrites the remote theme. Pull and review the diff first.
- Keep Dutch copy in the theme and locale files consistent with the existing
  wording.

## Conventions

- Run `npm run check` after changing theme files. New errors should be fixed.
  The existing warnings are inherited from the base theme.
- Do not commit `node_modules/`.
