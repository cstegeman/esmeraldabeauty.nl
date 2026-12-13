# Overdracht Esmeralda Beauty

Bedoeld voor de repo `cstegeman/esmeraldabeauty.nl`.

1. Pak deze zip uit in de **hoofdmap** van de repo (naast `AGENTS.md`, `package.json` en `theme/`), niet in `theme/`.
   Je krijgt dan `CLAUDE.md` en de map `_handoff/`. Die blijven buiten `theme/` en gaan dus nooit mee naar Shopify.
2. Draai `npm run pull` en commit wat er eventueel nog terugkomt uit de thema-editor.
3. Commit `CLAUDE.md` en `_handoff/` (samen ongeveer 6 MB aan ontwerpbestanden en beelden).
   Wil je de beelden niet in git, zet dan `_handoff/beelden/` in `.gitignore` en bewaar ze apart.
4. Start Claude Code in de hoofdmap. Het leest `CLAUDE.md`, en via de verwijzing daarin ook `AGENTS.md`.
5. Upload de beelden uit `_handoff/beelden/` naar Shopify (Content › Bestanden, of bij producten en collecties).

`_handoff/design/` bevat het ontwerp als HTML-bestanden: referentie, geen thema-code.
Nooit `shopify theme publish` gebruiken: het live thema blijft onaangeroerd tot Esmeralda en Chris akkoord geven.
