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

## 3. To-do (algemeen)

Eigenaar: **E** = Esmeralda, **C** = Chris, **K** = Claude (in de repo).

### Thema (K, na akkoord van Chris)
- [ ] Footer volgens ontwerp: kolommen met menu's `esmeralda-beauty` en `klantenservice`, adres/KvK/btw, monogram; alleen Instagram en TikTok als social links (nu standaard Facebook/YouTube/X). Controleer eerst in de repo of dit al gedaan is.
- [x] Bovenbalk-menu: bestaat als `sections/eb-topbar.liquid` (sectie `eb_topbar` in `header-group.json`). De knop "Afspraak maken" daarin moet weg of "Ontdek de salon" worden, zie 4.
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
- [x] Boekingslink: vervalt. Esmeralda wil geen online afspraken via de site, zie 4.

### Producten (C/E, admin)
- [ ] Producten aanmaken (denk aan de kortingsregels in 4.5) met **producttype** (`Gelpolish`, `BIAB`, `Gelpotjes`, `Base, primer & top`, `Nail art`, `Penselen`, `Apparatuur`, `Materialen`, `Cadeaubon`), **verkoper** (`By Donja`) en tag `nieuw` waar van toepassing; de automatische collecties (`gelpolish`, `biab`, `gelpotjes`, `base-primer-top`, `nail-art`, `penselen`, `apparatuur`, `materialen`, `cadeaubonnen`, `by-donja`, `nieuw`) vullen zich daaruit.
- [ ] Testproducten verwijderen of verbergen. Op 17-12-2026 staat op de homepage nog "D Polish Red Romance" (`/products/test-d-polish-red-romance`).
- [ ] Nakijken dat de ronde categoriefoto's (`eb-category-chips`) en de homepage-categorietegels afbeeldingen krijgen (collectie-afbeelding of eerste product).

### Betalen, verzenden, apps (C, admin)
- [ ] Betalingen: Shopify Payments (iDEAL) of Mollie. Mollie en andere externe providers kunnen een extra Shopify-transactiekost geven, afhankelijk van het abonnement. **PayPal uitzetten** (Instellingen › Betalingen); de PayPal-snelknop komt van Shopify en is niet uit het thema te halen.
- [ ] Verzendzones en tarieven, afhalen op afspraak (Nieuwendijk) als leveringsoptie.
- [ ] App voor verzendlabels.
- [ ] App "meld mij bij voorraad" (productkaarten tonen al de knop bij uitverkocht).
- [ ] Zakelijke accounts (zonder prijzen/kortingen), zie 4.
- [ ] Academy-aanmelding: controleren dat het nieuwsbriefformulier klanten de tag `academy-interesse` geeft.
- [ ] Beleidspagina's (privacy, voorwaarden, verzending, retour) in Instellingen › Beleid; footer verwijst ernaar.

### Livegang
- [ ] Domein `esmeraldabeauty.nl` koppelen.
- [ ] Thema dupliceren als nieuwe ontwikkelkopie; Chris richt dan `package.json`-scripts op die kopie; `CLAUDE.md` bijwerken (werkregel 1 en basisregel).
- [ ] Testbestelling doen (betaling, verzendkosten, afhalen, bevestigingsmail).
- [ ] Wachtwoord van de winkel weghalen. **Vanaf dat moment is pushen naar het live thema niet meer zonder overleg**: Claude vraagt dan eerst hoe er gewerkt wordt.

## 4. Wensen van Esmeralda (mail van 16-12-2026)

De volledige teksten staan in `_handoff/teksten-esmeralda-2026-12-16.md` (daar overnemen, niet uit het hoofd). Let op: zinnen in die mail die een opdracht aan Chris zijn ("De definitieve verwerkingstermijn lever ik later aan", "Graag een klikbare verwijzing toevoegen") komen **niet** op de site.

Uitgangspunten: Salon = alleen informatie en portfolio, geen boeking. Geen automatische zakelijke kortingen, geen vaste stylistenprijzen, geen VIP-programma. Luxe huisstijl behouden. Geen extra betaald abonnement of betaalde app zonder overleg: eerst kosten voorleggen aan Esmeralda.

### 4.1 Salon is alleen informatief (K)
- [x] Alle boekingslinks weghalen: `templates/index.json` (unit-kaart Salon, knop "Afspraak maken", ~regel 21–22), `templates/page.over.json` (kaart Salon in sectie `meer`, ~regel 557), menu `bovenbalk` in de admin (Salon wijst nu naar de boekingssite, opent extern) en de knop "Afspraak maken" in `sections/eb-topbar.liquid` (setting + standaardwaarde). Ook de schema-defaults "Afspraak maken" in `eb-units.liquid` (regel ~703, ~732) en `eb-topbar.liquid` (~137) aanpassen.
- [x] Knoptekst op de homepage en in de bovenbalk: **"Ontdek de salon"** → `shopify://pages/salon`.
- [x] `CLAUDE.md` bijwerken: de boekingslink bij "Vaste gegevens" en "Afspraken salon" vervalt.
- [x] Controle na afloop (gedaan 16-12: geen boekingslink meer in thema; pagina `salon` en menu `bovenbalk` aangemaakt/aangepast in de admin, gepusht naar thema): `grep -rn "1beautyafspraak" theme/` moet leeg zijn (ook in admin-menu's en footer).

### 4.2 Salonpagina (K bouwt, E levert inhoud)
- [x] Nieuwe pagina `salon` in de admin + sjabloon `templates/page.salon.json` (nieuw bestand: let op de pull-valkuil uit 2). Sectievolgorde: intro (tekst uit de mail; `eb-cta`/tekstsectie), foto's salon, specialisaties/behandelingen, eigen nagelwerk (standaard galerij), prijslijst, Instagram `@esmeraldabeauty.nl` (https://www.instagram.com/esmeraldabeauty.nl), afsluiter met "PASSION • EXPERTISE • EXCELLENCE". Geen wenkbrauw- of voetbehandelingen.
- [x] Prijslijst door Esmeralda zelf aan te passen: nieuwe sectie `sections/eb-pricelist.liquid` met blocks (groepskop en regel met naam, korte omschrijving, prijs, optioneel duur). Alles via schema-instellingen, mobiel eerst.
- [x] Aan de Over-pagina en homepage: de kaart Salon verwijst naar `/pages/salon` (zelfde tab).
- [ ] E: behandelingen en prijzen (komen later), foto's van de salon (ontbreken nog), definitieve specialisaties.
- [x] Menu `bovenbalk` Salon → `/pages/salon` (gedaan). Pagina `salon` bestaat (zichtbaar, sjabloon "Standaard pagina", introtekst erin); sjabloon `page.salon.json` volgt.
- [ ] C: in de admin pagina `salon` het sjabloon `salon` geven (Sjabloon-menu; het sjabloon staat op het live thema). Daarna werkt `/pages/salon` met de nieuwe indeling. De introtekst in de pagina-inhoud in de admin wordt dan niet meer getoond: de tekst staat in de thema-editor (sectie "opening"/"fundering").
- [ ] E: salonfoto's (nu staat `werk-penseel.jpg` in de opening als tijdelijke foto), definitieve specialisaties, behandelingen en prijzen (sectie "Behandelingen en prijzen": groepen en regels toevoegen in de editor).

### 4.3 Homepage "Voor professionals" (K)
- [x] Teksten in `templates/index.json` sectie `professionals` vervangen door die uit de mail (koptekst, intro, knop "Zakelijk account aanvragen", drie punten 01 Exclusieve voordelen, 02 Snel opnieuw bestellen, 03 Persoonlijk contact). Vormgeving en indeling ongewijzigd. Geen woorden als korting, stylistenprijs of VIP.
- [ ] Knop en eventuele "Zakelijk bestellen" in `eb-units` wijzen naar de aanvraagpagina (4.4); controleer of `shopify://pages/professionals` de juiste pagina is. Gecontroleerd op 17-12-2026: de pagina bestaat en is zichtbaar, maar toont alleen "Nog in te vullen" (standaardsjabloon). Bovenbalk, homepage-knop en FAQ-link verwijzen ernaartoe. Vullen kan pas na 4.4.
- [ ] Let op voor 4.6: de FAQ-rij "Ik ben nagelstylist, kan ik zakelijk bestellen?" belooft nog "professionele prijzen" en moet mee veranderen.

### 4.4 Zakelijk account: eerst bespreken met Esmeralda (C), daarna eventueel bouwen
**Status:** nog niet besproken met Esmeralda (16-12). Het voelt als een "shop in een shop"; voorlopig niets uitbreiden. Wat ze vroeg (zie tekstbestand): gratis aanvraag, persoonlijke goedkeuring, bevestigingsmails, zakelijke klanten apart beheren, bestelgeschiedenis, facturen met bedrijfsgegevens, geen automatische korting, geen vaste stylistenprijzen.

Echte B2B van Shopify (bedrijfsaccounts, prijslijsten, catalogi, betaling op rekening) was lange tijd alleen voor Plus; **controleren in de admin of het huidige abonnement het ondersteunt**. Niet aannemen. Door het By Donja-prijsbeleid (4.5) is het voordeel van aparte zakelijke prijzen nu toch klein.

Afgeslankt startpunt (geen app, geen extra kosten):
- [ ] C bespreekt met E: wil ze dit nu, wat doet ze met aanvragen, komen er ooit eigen zakelijke prijzen?
- [ ] Aanvraagpagina (nu wijst "Zakelijk account aanvragen" naar `/pages/professionals`; die pagina bestaat nog niet of is verborgen: controleren) met een standaard Shopify-formulier met de velden uit de mail (voor- en achternaam, bedrijfsnaam, e-mail, telefoon, land, KvK/ondernemingsnummer, btw-nummer, website en Instagram optioneel) en de teksten uit `_handoff/teksten-esmeralda-2026-12-16.md`. Esmeralda ontvangt de aanvraag per e-mail.
- [ ] Goedkeuren = in de admin de tag `zakelijk` bij de klant zetten (apart te filteren via een klantsegment). Bevestigingsmail na goedkeuring handmatig, of later via Shopify Flow.
- [ ] Bestelgeschiedenis: elke klant met een account heeft die al (klantaccounts aan laten staan).
- [ ] Facturen met bedrijfsgegevens: later uitzoeken (checkout-instellingen voor bedrijfsnaam; factuur-app zou kosten geven, dan eerst overleg).
- [ ] Geen automatische zakelijke korting en geen toezeggingen over prijzen op de site.

### 4.5 Prijsbeleid By Donja: per merk en product kortingen in- of uitsluiten (C, admin; K controleert in thema)
By Donja eist dezelfde verkoop- en actieprijzen als zijzelf, niet hoger en niet lager. Producten van By Donja mogen dus niet in eigen kortingsacties, kortingscodes, zakelijke korting of VIP-korting vallen.
Korting moet breed én specifiek inzetbaar blijven. Drie niveaus, allemaal native in Shopify (Kortingen), geen app:
- **Specifiek:** bij de korting "Specifieke producten" kiezen (één of enkele producten van een ander merk of eigen product).
- **Groep:** "Specifieke collecties" kiezen, bijvoorbeeld een categorie (penselen) of een handmatige collectie "Actie".
- **Breed:** de collectie **"Kortingsgeschikt"** kiezen (smartcollectie met voorwaarden *verkoper is niet gelijk aan By Donja* en *tag is niet gelijk aan `korting-uitgesloten`*). Bedoeld voor zakelijke of VIP-korting en brede acties. Die collectie is bijna leeg zolang By Donja het enige merk is; ze vult zich met andere merken en eigen producten.
- [ ] Regel: kortingen (codes en automatische) altijd op producten of collecties zetten, **nooit als korting op de hele bestelling** ("10% op alles") en nooit op "alle producten": dan telt By Donja mee en is uitsluiten niet mogelijk. Gratis verzending of een klantgroep (segment) kan los hiervan.
- [ ] Shopify blokkeert niet dat per ongeluk een By Donja-product wordt gekozen bij "Specifieke producten": dit blijft een afspraak. Producten die uit alle brede acties moeten blijven: tag `korting-uitgesloten`.
- [x] Smartcollectie "Kortingsgeschikt" aangemaakt op 17-12-2026 (via de Chrome-extensie, daarna gecontroleerd): handle `kortingsgeschikt`, alle voorwaarden (verkoper is niet By Donja, tag is niet `korting-uitgesloten`), niet beschikbaar op het kanaal Webshop. Bevat nu 0 producten, omdat alle 4 de producten van By Donja zijn. De kanalen Shop en Point of Sale staan nog aan (geen risico, de collectie heeft geen eigen pagina).
- [ ] Testbestelling: kan pas met een product van een andere verkoper (bijv. een tijdelijk testproduct, daarna weer verwijderen). Controleren dat een kortingscode op de collectie een mix in het winkelwagentje goed verwerkt (By Donja-regel krijgt geen korting) en dat een product met de tag `korting-uitgesloten` uit de collectie valt (de tag bestaat nog niet in de winkel).
- [ ] Actieprijzen van By Donja zet Esmeralda zelf over (verkoopprijs en doorgestreepte prijs handmatig volgens By Donja); niet automatisch.
- [ ] Uitleg aan Esmeralda: hoe ze per product/merk bepaalt of het meedoet (tag of verkoper), en dat een korting altijd op producten of collecties staat (breed: "Kortingsgeschikt"), nooit op de hele bestelling.
- [ ] `CLAUDE.md` aanvullen met dit prijsbeleid, zodat het niet vergeten wordt bij kortingsfuncties in het thema (bijv. geen "zakelijke korting"-teksten).

### 4.6 Veelgestelde vragen op de homepage (K)
- [x] In `templates/index.json` sectie `faq` de vier bestaande rijen (`_accordion-row`) vervangen door de vier vragen uit de mail: verzending (zonder verwerkingstermijn invullen), afhalen (gratis, op afspraak), retourneren (14 dagen bedenktijd + link naar het retourbeleid), zakelijk bestellen (link naar het aanvraagformulier).
- [ ] Retourlink (staat erin; op 17-12-2026 op de live winkel gecontroleerd: `/policies/refund-policy` geeft 404; de pagina geeft nu 404 in de dev-server, dus het beleid ontbreekt of is leeg): `/policies/refund-policy` (Instellingen › Beleid; tekst van het retourbeleid moet er dan staan, anders 404-achtig; E levert de voorwaarden).
- [x] Controleren dat Esmeralda rijen kan toevoegen (blok `accordion` accepteert `_accordion-row`, elke rij accepteert tekstblokken; visueel testen in de editor blijft aan Chris), wijzigen en verwijderen; de zes toekomstige vragen (verzendkosten, landen, betaalmethoden, productadvies, beschadigd/onvolledig, opleidingen) **niet** publiceren tot de antwoorden er zijn.
- [ ] Zakelijke FAQ-link wijst naar `/pages/professionals`; wijzigen zodra 4.4 is besloten.

### 4.7 Zelfstandig beheer (K controleert, C legt uit)
- [ ] Alles bewerkbaar in de editor: salontekst, behandelingen en prijzen (4.2), foto's nagelwerk (galerij), FAQ (4.6), teksten over zakelijke voordelen (4.3).
- [ ] Zakelijke aanvragen beoordelen, klanten goedkeuren, klantgroepen (segmenten) en kortingen: stappenlijst voor Esmeralda schrijven zodra 4.4 en 4.5 gekozen zijn.
- [ ] Voor elke app of upgrade: kosten per maand aan Esmeralda voorleggen vóór installatie (zij vroeg hier uitdrukkelijk om).
- [ ] Alle knoppen, formulieren en links testen (desktop en 390 px); alle klantteksten in correct Nederlands.

## 5. Handleiding voor Esmeralda: wat past ze waar aan (concept voor de overdracht)

Een uitgewerkt concept staat in `HANDLEIDING-ESMERALDA.md` (menunamen en knoppen gecontroleerd op 17-12-2026; open plekken staan daar tussen **[ ]**). Dit is de samenvatting.

### Zelf doen in de thema-editor (Online winkel › Thema's › Aanpassen)
- Teksten, koppen, knoppen, links en foto's van elke sectie op de homepage, de pagina Over en de salonpagina: sectie aanklikken in de linkerkolom, veld aanpassen, opslaan.
- Veelgestelde vragen: rijen toevoegen, aanpassen en verwijderen (testen in de editor vóór overdracht, zie 4.6).
- Prijslijst salon: blokken in de sectie `eb-pricelist` (zie 4.2).
- Foto's nagelwerk in de galerij vervangen of toevoegen.
- Alt-teksten: horen bij het bestand in Content › Bestanden, niet bij de sectie.
- Gouden cursieve woorden in een kop: tekst selecteren en cursief maken.

### Zelf doen in de admin
- Producten: titel, omschrijving, Gebruik en Ingrediënten, foto's, prijs, voorraad.
- Menu's: Content › Menu's. Pagina's: Online winkel › Pagina's. Beleid (retour, privacy, voorwaarden): Instellingen › Beleid.
- E-mailmeldingen (orderbevestiging enz.): Instellingen › Meldingen.
- Teksten op de afrekenpagina: afrekeneditor (Thema-editor › Checkout), apart van het thema.
- Knoppen en labels uit het thema ("In winkelwagen", "Bijna uitverkocht"): thema-editor › Standaardtekst bewerken.

### Alleen met uitleg van Chris
- Zakelijke aanvragen beoordelen en klanten goedkeuren (werkwijze volgt uit 4.4).
- Kortingen en acties: altijd op de collectie "Kortingsgeschikt" zetten, nooit op alle producten (By Donja-prijsbeleid, zie 4.5). Per product uitsluiten met tag `korting-uitgesloten`.
- By Donja-prijzen en actieprijzen: handmatig gelijk aan By Donja houden.
- Apps installeren of een duurder abonnement: eerst overleggen (kosten).

### Aan Chris laten
- Wijzigingen aan code, nieuwe secties of pagina-sjablonen, domein, betalingen, verzendinstellingen, thema-updates.
- Dingen die bij het bewerken "kapot" lijken: niets verwijderen, Chris bellen; het thema kan teruggezet worden.

### Nog te doen voor deze handleiding
- [x] Vaste teksten: bereikbaar via ⋯-menu van de editor › "Standaard themacontent bewerken" (tabblad Themacontent); "In winkelwagen" is daar een gewoon tekstveld (gecontroleerd 17-12-2026, niet gewijzigd).
- [x] FAQ-rijen toevoegen kan zonder code: knop "Blok toevoegen" op het blok Accordion biedt "Accordion-rij" (gecontroleerd 17-12-2026). Chris bevestigt: het kan met het plusje dat verschijnt als je over de vragen beweegt. Nog te testen: een tekstblok in een nieuwe rij zetten.
- [ ] Beleid (Instellingen › Beleid): retourbeleid staat op "Beleid beoordelen" (dus nog niet gepubliceerd, vandaar 404), verzendbeleid, servicevoorwaarden, contactgegevens ("Vereist") en wettelijke kennisgeving zijn leeg.
- [ ] Na keuze in 4.4 en 4.5 de stappen voor zakelijke goedkeuring en kortingen met schermafbeeldingen aanvullen.
