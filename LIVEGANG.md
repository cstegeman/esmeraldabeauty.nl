# Status en livegang – technisch overzicht (voor Chris en Claude)

Bijgewerkt: 16 december 2026. Staat in de repo-root, gaat niet mee naar Shopify. Aanvulling op `CLAUDE.md` (regels en ontwerp); dit bestand is de actuele stand en de to-do.

## 1. Stand van zaken

- Store `dkyuup-xt`, thema **214892216650** ("EB - in ontwikkeling") is sinds 15-12-2026 **live** thema; winkel nog achter het wachtwoord. Horizon (21388319162) is ongepubliceerd en dient als terugval.
- Push naar het live thema: `npm run push -- --allow-live` (zonder die vlag faalt de CLI non-interactief). Nooit `shopify theme publish`. Mag alleen zolang het wachtwoord aan staat.
- Fase 1 t/m 3 klaar. Fase 4 (apps/betalingen) is admin-werk.
- `main` loopt gelijk met origin (laatste commit bij het schrijven: fd62bb0).

### Maatwerk in het thema

| Bestand | Doel | Waar gebruikt |
|---|---|---|
| `sections/eb-units.liquid` | Opening op zwart + 1–4 unit-kaarten, gouden verbindingslijnen (≥ 1000 px, instelling `show_lines`) | `templates/index.json` sectie `opening` |
| `sections/eb-trust-bar.liquid` | Vertrouwensbalk, ≤ 6 items met icoon | `index.json`, `collection.json` (sectie `vertrouwen`) |
| `sections/eb-checklist.liquid` | Kop + tekst + lijst met gouden vinkjes | `page.over.json` sectie `waarom` |
| `sections/eb-cta.liquid` | Afsluiter met knop (`button_link`) | `page.over.json` sectie `afsluiter` |
| `sections/eb-category-chips.liquid` | Ronde categoriefoto's, alleen < 750 px; schemanaam "EB Categorie-rondjes" (max. 25 tekens) | `sections/header-group.json` sectie `eb_chips`, 8 blocks |
| `templates/page.over.json` | Pagina Over; volgorde: opening, verhaal, nagelstyliste, waarom, meer, passion, afsluiter | admin: pagina `over-esmeralda` → sjabloon `over` |
| `assets/eb.css` | Stijl voor shop/product/kaarten (o.a. mobiele "In winkelwagen"-knop gecentreerd, icoon verborgen ≤ 749 px) | thema-breed |

Logo per sjabloon (wordmark-beauty vs. wordmark-shop) is eerder gedaan.

### Afbeeldingen
- Verwijzing in JSON: `shopify://shop_images/<bestandsnaam>`; map in Shopify Files (`esmeralda`, `logos`) doet er niet toe, bestandsnamen moeten uniek blijven.
- Alt-teksten komen uit Shopify Files en zijn ingevuld/gecontroleerd (homepage 12, Over 3).
- **Niet uploaden of gebruiken:** `_handoff/beelden/esmeralda/gezin-auto.jpg` en `gezin-achterruit.jpg` (kinderen). De Over-pagina heeft bewust geen gezinssectie.
- Geüpload maar ongebruikt: `portret-telefoon.jpg`, `portret-zw.jpg`.

## 2. Werkwijze en valkuilen

Volgorde per onderdeel: `npm run pull` → bouwen → `npm run check` (nu 0 errors, 50 geërfde warnings) → `npm run dev` bekijken (1440 px en 390 px) → commit (NL, met `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`) → `npm run pull`, diff bekijken → `git checkout HEAD -- theme` → `npm run push -- --allow-live` → Chris controleert.

- **`npm run pull` verwijdert bestanden die gecommit maar nog niet gepusht zijn** (nieuwe bestanden), en de dev-server synct die verwijdering (daarna 500 "Sectietype … verwijst niet naar een bestaand sectiebestand"). Bij NIEUWE bestanden: committen, eigen dev-server stoppen (`pkill -f "shopify theme dev"` alleen als Claude hem zelf startte), pull, `git checkout HEAD -- theme`, push, dev-server herstarten (`npm run dev` op de achtergrond, ~30 s wachten). Bij wijzigingen in bestaande bestanden kan pull/restore/push zonder de dev-server te stoppen.
- Templates/groepen/`settings_data.json` beginnen met een `/* … */`-commentaar: strippen vóór JSON-parse, ongewijzigd terugschrijven. Shopify herformatteert `index.json` en `page.over.json` na een push; vergelijk dus semantisch (lege `block_order`/`blocks` negeren).
- Schemalimieten: schemanaam ≤ 25 tekens; padding-instellingen max. 100 (niet 104); `url`-instellingen alleen pad-defaults; `link_list` zonder default; geen dynamische bron `closest.product.type`.
- Preview van de Over-pagina lokaal: `http://127.0.0.1:9292/pages/contact?view=over` (verborgen pagina's geven 404). Het sjabloonmenu in de admin toont alleen sjablonen van het live thema.
- Dev-server: `http://127.0.0.1:9292`; de pagina scrollt in een container (gebruik `scrollIntoView`).
- Het wachtwoord van de winkel (ooit in een log gelekt) niet gebruiken of herhalen. Chris logt zelf in.
- Generatorscripts van Claude staan in de scratchpad (niet in de repo) en zijn deels verouderd: `over.py` bevat nog de verwijderde sectie `gezin`; `build.py` loopt achter op `index.json`. Niet opnieuw draaien zonder diff.

## 3. To-do

Eigenaar: **E** = Esmeralda, **C** = Chris, **K** = Claude (in de repo).

### Thema (K, na akkoord van Chris)
- [ ] Footer volgens ontwerp: kolommen met menu's `esmeralda-beauty` en `klantenservice`, adres/KvK/btw, monogram; alleen Instagram en TikTok als social links (nu standaard Facebook/YouTube/X). Controleer eerst in de repo of dit al gedaan is.
- [ ] Bovenbalk-menu `bovenbalk` (Salon · Shop · Academy) tonen: Horizon heeft geen tweede menu boven de header, dus `eb-` blok/sectie in `header-group.json` met `link_list`-instelling (default `bovenbalk`). Controleer eerst of dit al bestaat.
- [ ] Kleurschema's/palet nalopen en contrast (goud op crème → `#7F6032` voor tekst).
- [ ] Lettergewicht Cormorant/Jost op Medium waar het ontwerp 500 heeft.
- [ ] Optioneel: gouden kader om portret op Over, "Esmeralda Beauty" goud in de Over-H1; paginabreedte en H1/H2-maten naast `_handoff/design/*.dc.html` leggen; sticky header beslissen.
- [ ] Voor het publiceren: `npm run pull` + diff, `npm run check`, controle op 390 px.

### Inhoud (E levert, C/K zet online)
- [ ] E: bedrag gratis verzending, verzendkosten, verzendtermijn, retourvoorwaarden → invullen op pagina `verzenden-en-afhalen` (`[aanvullen]`-plekken, nooit zelf invullen) en in de aankondigingsbalk (nu "Gratis afhalen op afspraak in Nieuwendijk").
- [ ] E: eigen verkoopprijzen; teksten Gebruik/Ingrediënten per By Donja-product.
- [ ] E: keuze merken naast By Donja (NailSkillz, MG Art Gel, STALEKS) – tot akkoord niet tonen.
- [ ] E: foto voor categorie BIAB (collectie `biab` heeft geen afbeelding; het rondje in `eb-category-chips` is leeg). Daarna in collectie zetten of op het block `eb_chips` instellen.
- [ ] E: foto's van de salon en later van trainingen.
- [ ] C: boekingslink van de salon (https://1beautyafspraak.nl/en/salons/esmeralda-beauty-salon-nieuwendijk-nb) geeft een fout; bevestigen en aanpassen in menu `bovenbalk`, `eb-units` (Salon-kaart) en de `meer`-sectie op Over.

### Producten (C/E, admin)
- [ ] Producten aanmaken met **producttype** (`Gelpolish`, `BIAB`, `Gelpotjes`, `Base, primer & top`, `Nail art`, `Penselen`, `Apparatuur`, `Materialen`, `Cadeaubon`), **verkoper** (`By Donja`) en tag `nieuw` waar van toepassing; de automatische collecties (`gelpolish`, `biab`, `gelpotjes`, `base-primer-top`, `nail-art`, `penselen`, `apparatuur`, `materialen`, `cadeaubonnen`, `by-donja`, `nieuw`) vullen zich daaruit.
- [ ] Testproducten verwijderen.
- [ ] Nakijken dat de ronde categoriefoto's (`eb-category-chips`) en de homepage-categorietegels afbeeldingen krijgen (collectie-afbeelding of eerste product).

### Betalen, verzenden, apps (C, admin)
- [ ] Betalingen: Shopify Payments (iDEAL) of Mollie. Mollie en andere externe providers kunnen een extra Shopify-transactiekost geven, afhankelijk van het abonnement. **PayPal uitzetten** (Instellingen › Betalingen); de PayPal-snelknop komt van Shopify en is niet uit het thema te halen.
- [ ] Verzendzones en tarieven, afhalen op afspraak (Nieuwendijk) als leveringsoptie.
- [ ] App voor verzendlabels.
- [ ] App "meld mij bij voorraad" (productkaarten tonen al de knop bij uitverkocht).
- [ ] B2B-prijzen voor nagelstylisten (pagina `professionals` en knop "Zakelijk bestellen" wijzen daarheen).
- [ ] Academy-aanmelding: controleren dat het nieuwsbriefformulier klanten de tag `academy-interesse` geeft.
- [ ] Beleidspagina's (privacy, voorwaarden, verzending, retour) in Instellingen › Beleid; footer verwijst ernaar.

### Livegang
- [ ] Domein `esmeraldabeauty.nl` koppelen.
- [ ] Thema dupliceren als nieuwe ontwikkelkopie; Chris richt dan `package.json`-scripts op die kopie; `CLAUDE.md` bijwerken (werkregel 1 en basisregel).
- [ ] Testbestelling doen (betaling, verzendkosten, afhalen, bevestigingsmail).
- [ ] Wachtwoord van de winkel weghalen. **Vanaf dat moment is pushen naar het live thema niet meer zonder overleg**: Claude vraagt dan eerst hoe er gewerkt wordt.
