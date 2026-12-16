# Esmeralda Beauty – Shopify-thema

@AGENTS.md

Lees naast dit bestand `AGENTS.md` (repo-indeling en npm-scripts) en, vóór je iets in `theme/` wijzigt, `theme/AGENTS.md` (regels van Shopify voor het thema; dat bestand niet aanpassen). **Alle thema-paden hieronder (`sections/`, `blocks/`, `assets/`, `config/`, `templates/` …) zijn relatief aan `theme/`.**

Dit repo is het Shopify-thema van **esmeraldabeauty.nl**: één website voor Esmeralda Beauty met drie onderdelen, **Salon**, **Shop** (webshop met professionele nagelproducten, vooral By Donja) en **Academy** (opleidingen, nog "coming soon").

- Basis: Shopify-thema **Horizon 4.5.0**, gedupliceerd als ontwikkelkopie ("EB - in ontwikkeling", thema-ID **214892216650**; sinds 15-12-2026 het gepubliceerde thema, zie werkregel 1).
- Winkel: `dkyuup-xt.myshopify.com` (afgeschermd met wachtwoord, nog niet live).
- Eigenaar van de winkel: Esmeralda Stegeman-Reyes. Ontwikkelaar: Chris, via een samenwerkersaccount.
- Doel: het ontwerp in `_handoff/design/` zo dicht mogelijk benaderen, **en** Esmeralda moet na oplevering alles zelf kunnen aanpassen in de thema-editor.
- Taal van de website: Nederlands. Labels in schema-instellingen ook Nederlands.

## Werkregels (altijd volgen)

1. **Nooit publiceren.** Gebruik `shopify theme publish` niet; publiceren doet Chris zelf in de admin. Push alleen met `npm run push` (die richt zich op thema 214892216650). Pas de winkel of het thema-ID in `package.json` niet aan. Twijfel je welk thema het is, vraag het.
   - **Sinds 15 december 2026 is thema 214892216650 ("EB - in ontwikkeling") het live thema**, op uitdrukkelijk verzoek van Chris, omdat de pagina-sjablonen anders niet te koppelen zijn in de admin. De winkel zit nog achter het wachtwoord ("Opening soon"), dus bezoekers zien niets. Horizon (21388319162) staat ongepubliceerd als terugvaloptie. Pushen naar 214892216650 mag daarom (de CLI vraagt dan om bevestiging: gebruik `npm run push -- --allow-live`), maar zolang de winkel achter het wachtwoord zit; haalt Chris het wachtwoord weg, vraag dan eerst opnieuw hoe we werken.
   - Vóór de echte livegang: laat Chris het thema dupliceren als nieuwe ontwikkelkopie, en richt dan de scripts in `package.json` (door Chris) op die kopie.
2. **Eerst pullen, dan pushen.** Instellingen uit de thema-editor staan in `config/settings_data.json`, `templates/*.json` en `sections/*-group.json`. Draai `npm run pull` aan het begin van elke sessie en vóór elke push, bekijk de diff en commit die eerst, anders overschrijf je wijzigingen die in de editor zijn gedaan.
3. **Standaard eerst, maatwerk alleen waar nodig.** Bekijk eerst of een bestaande Horizon-sectie of -blok het kan, met instellingen. Horizon is opgebouwd met theme blocks (map `blocks/`): volg het patroon van bestaande secties en blokken.
4. **Maatwerk heeft het voorvoegsel `eb-`** (bijv. `sections/eb-units.liquid`, `blocks/eb-trust-item.liquid`, `assets/eb.css`). Pas bestaande Horizon-bestanden zo min mogelijk aan; als het moet, houd de wijziging klein en zet er een korte Liquid-commentaarregel bij (`{%- comment -%} EB: ... {%- endcomment -%}`), zodat thema-updates later te overzien zijn.
5. **Alles bewerkbaar.** Geen vaste teksten, links of afbeeldingen in maatwerk: alles via `{% schema %}`-instellingen of blokken, met verstandige standaardwaarden (`presets`) uit het ontwerp. Afbeeldingen via `image_picker` en `image_url` + `image_tag` met `widths` en `sizes`.
6. **Toegankelijk en mobiel.** Echte `<a>`/`<button>`, alt-teksten, klikvlakken van minimaal 44 px, tekstcontrast minimaal 4,5:1. Eerst mobiel goed, dan desktop. Gebruik de breekpunten van Horizon.
7. **Geen externe JavaScript-bibliotheken of CDN's.** Kleine vanilla JS alleen als het echt nodig is, in een eigen `assets/eb-*.js`.
8. **Controleer** met `npm run check` vóór elke commit, en bekijk wijzigingen met `npm run dev`.
9. Kleine, losse commits per onderdeel, met een Nederlandse commitboodschap.

## Bronnen in dit repo

- `_handoff/design/*.dc.html` – het goedgekeurde ontwerp als HTML: `Main` (homepage desktop), `Mobile` (homepage mobiel), `Shop` (collectiepagina), `Product` (productpagina), `Over` (pagina Over Esmeralda). **Dit is de bron voor exacte maten, kleuren, teksten en volgorde.** Het zijn referentiebestanden van een ontwerptool: niet uitvoeren of kopiëren als code, alleen waarden overnemen. Afbeeldingen verwijzen naar `_handoff/beelden/`.
- `_handoff/beelden/logos/` – logo's met transparante achtergrond in champagnegoud (`logo-esmeralda-*.png`, `wordmark-*.png`, `eb-monogram-goud.png`) en het By Donja-logo.
- `_handoff/beelden/esmeralda/` – eigen foto's van Esmeralda, haar werk en haar gezin.
- `_handoff/beelden/producten/` – productfoto's van By Donja (categorie- en productbeelden).
- Beelden horen in Shopify zelf (Content › Bestanden, of bij producten/collecties), **niet** in de thema-map `assets/`. Logo's mogen in `assets/` als ze vast in het thema zitten (bijv. de monogram in de footer), maar liever via een `image_picker`.
- `_handoff/`, `CLAUDE.md` en `AGENTS.md` staan in de hoofdmap van de repo, buiten `theme/`, en gaan dus niet mee naar Shopify (de npm-scripts pushen alleen `theme/`). Zet nooit iets uit `_handoff/` in `theme/` behalve een bewust gekozen logo in `theme/assets/`.

## Huisstijl

### Kleuren

| Token | Hex | Gebruik |
|---|---|---|
| Zwart | `#111111` | Donkere secties, header, footer, primaire knoppen, tekst |
| Champagnegoud | `#D6B587` | Accent op donker: knoppen, lijnen, kleine kopjes, iconen |
| Oudroze | `#C89D98` | Achtergrond van het Academy-blok |
| Crème | `#F5EFE5` | Standaard achtergrond |
| Zand (afgeleid) | `#EFE5D6` | Afwisselende lichte secties, vertrouwensbalk |
| Donker goud (afgeleid) | `#7F6032` | Goud als **tekst** op licht (kopjes, links) – `#D6B587` op crème haalt het contrast niet |
| Lijn licht | `#D2C3AB` | Scheidingslijnen op licht |
| Lijn donker | `#2B2621` | Scheidingslijnen en randen op zwart |
| Tegel donker | `#1A1815` | Kaarten op zwart (merken) |
| Tekst gedempt | `#5E5547` / `#4A4236` | Lopende tekst op licht |
| Tekst op donker | `#C9BFB0` / `#BDB3A5` | Lopende tekst op zwart |
| Goud hover | `#E2C79F` | Hover van goudkleurige knoppen |

Zet dit in Horizon als **kleurschema's**: Crème (standaard), Zand, Zwart (tekst crème, accent goud), Oudroze (tekst zwart).

### Typografie

- Koppen: **Cormorant Garamond** (in Shopify: **Cormorant**, zie "Al gedaan"), gewicht 500, cursief (400) voor het accentwoord in goud.
- Tekst en knoppen: **Jost**, 300/400/500.
- Controleer of beide in de lettertypekeuze van Shopify staan. Zo niet: woff2 van Google Fonts (OFL-licentie) in `assets/` met `@font-face` in `assets/eb.css`, en de thema-lettertypes daarop laten wijzen.
- Schaal (desktop → mobiel): H1 72–80 → 38 px, regelhoogte ~1,02. H2 52 → 30 px, regelhoogte ~1,08. Kleine kopjes ("eyebrow"): 12 px (mobiel 10–11), hoofdletters, letterspatiëring 0,28em, gewicht 500. Lopende tekst 16–18 px (mobiel 14–15), regelhoogte 1,65–1,75.

### Vorm

- Containerbreedte max. 1280 px, zijpadding 40 px (mobiel 20 px).
- Sectiepadding verticaal 96–112 px desktop, 36–40 px mobiel.
- Knoppen: hoogte 56 px (mobiel 48), hoofdletters, 12–13 px, letterspatiëring 0,2em, gewicht 500. Varianten: goud (bg `#D6B587`, tekst zwart), zwart (bg `#111111`, tekst crème), omlijnd goud (op zwart), omlijnd zwart (op licht).
- Hoeken overwegend recht; kaarten 4 px. Portret in de opening heeft een boog bovenaan (`border-radius: 220px 220px 0 0`) met een verschoven gouden kader van 1 px (24 px naar rechtsonder).
- Geen schaduwen, geen verlopen, geen emoji. Iconen zijn dunne lijniconen (stroke 1,3–1,5) in goud of donker goud.

## Pagina's en secties

Legenda: **[S]** = standaard Horizon-sectie/blok met instellingen, **[M]** = maatwerk (`eb-`).

### Header en footer (alle pagina's)

1. Aankondigingsbalk [S]: goud, tekst zwart. "Gratis verzending vanaf € [bedrag] · Afhalen op afspraak in de salon · Persoonlijk verzonden door Esmeralda".
2. Bovenste balk op zwart: links het menu **Salon · Shop · Academy** (actief onderdeel goud onderstreept), rechts "Voor professionals" (gebouwd als `eb-topbar`).
3. Hoofdbalk zwart: zoekveld, in het midden logo (monogram + wordmark), rechts account en winkelwagen.
4. **Logo per sjabloon [M, kleine aanpassing]:** homepage en contentpagina's tonen `wordmark-beauty`, de webshop (collectie, product, zoeken, winkelwagen) `wordmark-shop`. Maak dit een instelling (twee `image_picker`s + keuze per sjabloon), geen harde code.
5. Categoriebalk onder de header: Nieuw, Merken, Gelpolish, BIAB, Gelpotjes, Primer & top, Nail art, Penselen, Apparatuur, Cadeaubonnen, Professionals (goud). Dit is het hoofdmenu uit Navigatie.
6. Footer op zwart [S]: volledig logo (`logo-esmeralda-beauty.png`, ~220 px breed); kolommen Esmeralda Beauty / Klantenservice / Contact; onderbalk met © 2026, KvK, btw, voorwaarden, privacy, betaalmethoden.

### Homepage (`templates/index.json`) – volgorde

1. **Opening + drie onderdelen [M: `eb-units`]** op zwart.
   - Links: kopje "Esmeralda Beauty", H1 "Beauty met passie, *expertise* en excellentie.", korte tekst, knoppen "Direct naar de webshop" (goud) en "Zakelijk bestellen" (omlijnd).
   - Rechts: portret met boog en gouden kader.
   - Daaronder gouden verbindingslijnen (verticaal vanuit het midden, horizontaal, en drie verticale lijntjes) naar **drie crème kaarten**: Salon, Shop, Academy. Elke kaart: foto 4:3, klein kopje "Esmeralda Beauty", titel in hoofdletters, tekst, knop. Academy heeft het label "Coming soon" en een omlijnde knop.
   - De lijnen verdwijnen onder ~1000 px breed; op mobiel worden de kaarten compacte rijen (foto links 112 px, tekst rechts).
   - Instellingen: kop, tekst, portret, twee knoppen; drie blokken "onderdeel" (foto, titel, tekst, knoptekst, link, label, stijl).
2. **Vertrouwensbalk [M: `eb-trust-bar`, met blokken]** op zand: vier items met icoon: Veilig betalen met iDEAL · Persoonlijk advies van Esmeralda · Afhalen op afspraak in Nieuwendijk · Professionele nagelproducten. Ook te gebruiken op collectie- en productpagina.
3. **Shop per categorie [S, collectielijst]**: acht tegels met foto 4:3, naam in serif en een pijl, scheidingslijn eronder.
4. **Uitgelicht in de shop [S, uitgelichte collectie "Nieuw"]**: productkaarten met label (Nieuw / Bijna uitverkocht / Uitverkocht), knop "In winkelwagen", bij uitverkocht "Meld mij bij voorraad".
5. **Voor professionals** op zwart [S, afbeelding met tekst of maatwerk-variant]: "Nagelstylist? *Shop zakelijk.*" met genummerde lijst (01–03) en knop "Zakelijk account aanvragen".
6. **Hallo, ik ben Esmeralda** op zand [S, afbeelding met tekst]: fotocollage, korte tekst, onder "Door een nagelstyliste, voor nagelstylisten" het citaat over de nageltafel, link "Lees mijn hele verhaal" naar `/pages/over-esmeralda`.
7. **Mijn nagelwerk** [S, galerij]: vier foto's 3:4, link naar Instagram.
8. **Merken waar Esmeralda voor staat** op zwart [S, logolijst of M]: vier donkere tegels (`#1A1815`, rand `#2B2621`), logo met transparante achtergrond, merknaam + pijl. Alleen By Donja is definitief.
9. **Academy** op oudroze [S, nieuwsbrief]: "Opleidingen en trainingen komen eraan", e-mail aanmelden (klanttag `academy-interesse`).
10. **Cadeaubonnen + nieuwsbrief** naast elkaar [S].
11. **Veelgestelde vragen** [S, uitklapbare rijen].

### Collectiepagina (`templates/collection.json`)

Kruimelpad, titel + introtekst, filters links (merk, categorie, beschikbaarheid, prijs – via de app Search & Discovery), sorteren, productraster 3–4 kolommen met de kaarten van hierboven, paginering. Vertrouwensbalk onder de header.

### Productpagina (`templates/product.json`)

Galerij links (hoofdfoto + 4 kleine), rechts: kopje "By Donja · categorie", titel, prijs incl. btw, voorraadstatus, korte omschrijving, aantal + "In winkelwagen" (zwart), drie zekerheden met icoon, uitklapblokken Omschrijving / Gebruik / Ingrediënten en veiligheid / Verzenden en retourneren. Daaronder "Bij dit product" (aanbevolen producten).

### Pagina Over Esmeralda (`templates/page.over.json`)

Volgorde en teksten staan in `_handoff/design/Over.dc.html`. Secties:
1. Opening op zwart: "De vrouw achter *Esmeralda Beauty*", twee alinea's, portret met kader.
2. Twee gezinsfoto's naast elkaar.
3. "Van nagelstyliste naar ondernemer" met foto, slotzin groot in donker goud.
4. "Door een nagelstyliste, voor nagelstylisten" met foto en citaat.
5. "Waarom Esmeralda Beauty Shop?" op zwart: tekst + lijst met gouden vinkjes [M: `eb-checklist`].
6. "Meer dan een webshop": drie kaarten Salon/Shop/Academy.
7. "Passion · Expertise · Excellence" met slottekst en handtekening [M: `eb-signature` of tekstsectie].
8. Afsluiter op zwart: "Elevate your craftsmanship", tekst, knop "Ontdek de webshop" [M: `eb-cta` of S].

## Vaste gegevens

- Adres: Rijksweg 238, 4255 GS Nieuwendijk · Telefoon: 06 41 42 16 69 · E-mail: info@esmeraldabeauty.nl
- KvK 86892355 · btw NL004320719B29
- Instagram: https://www.instagram.com/esmeraldabeauty.nl · TikTok: https://www.tiktok.com/@esmeraldabeauty.nl
- **Salon = alleen informatie en portfolio** (besluit Esmeralda, 16-12-2026): geen online afspraken, geen knoppen "Afspraak maken"/"Boek nu", geen links naar een boekingssysteem. Knop: "Ontdek de salon" → `/pages/salon`. Behandelingen en prijzen levert Esmeralda later.
- **Prijsbeleid By Donja:** zelfde verkoop- en actieprijzen als By Donja, niet hoger of lager. By Donja-producten nooit automatisch in eigen kortingsacties, -codes, zakelijke of VIP-kortingen; kortingen alleen op de collectie "Kortingsgeschikt". Zie `LIVEGANG.md` (4.5).
- Tagline: Passion · Expertise · Excellence

## Al gedaan in de beheeromgeving (13 december 2026)

Dit is al ingesteld in de Shopify-admin en in de thema-editor van de ontwikkelkopie. De thema-instellingen zijn al in de repo gezet (commit "Sync theme editor changes…"); collecties, menu's en pagina's staan alleen in Shopify. Maak het niet opnieuw.

**Collecties** (automatisch ingedeeld, handles):
- Op producttype: `gelpolish`, `biab`, `gelpotjes`, `base-primer-top` (type "Base, primer & top"), `nail-art`, `penselen`, `apparatuur`, `materialen`, `cadeaubonnen` (type "Cadeaubon").
- `by-donja`: verkoper is "By Donja".
- `nieuw`: tag bevat "nieuw".
- Controleer de handles met `npm run dev` of in de admin voordat je ze hard ergens gebruikt; gebruik in maatwerk liever een `collection`-instelling.

**Menu's** (handles):
- `main-menu`: Nieuw, Merken (→ By Donja), Gelpolish, BIAB, Gelpotjes, Primer & top, Nail art, Penselen, Apparatuur, Materialen, Cadeaubonnen. De header gebruikt dit menu al.
- `bovenbalk`: Salon (→ `/pages/salon`), Shop (→ `/collections/all`), Academy (→ `/pages/academy`). Wordt getoond door `eb-topbar`. (Voorheen: Horizon heeft geen tweede menu boven de header, daarom gebouwd als `eb-`maatwerk (blok of sectie in de header-groep) met een `link_list`-instelling, standaard `bovenbalk`.)
- `esmeralda-beauty`: Over Esmeralda, Academy, Contact. Voor de footer, **nog niet geplaatst**.
- `klantenservice`: Verzenden en afhalen, Contact, Zoeken. Voor de footer, **nog niet geplaatst**.
- `footer` (Voettekstmenu, alleen Zoeken) en `customer-account-main-menu` zijn standaard en ongewijzigd.

**Pagina's** (alle drie nog verborgen, sjabloon "Standaard pagina"):
- `over-esmeralda`: het volledige verhaal van Esmeralda als tekst. Zodra `templates/page.over.json` bestaat, deze pagina daaraan koppelen (Chris doet dat in de admin).
- `academy`: korte intro en "komt eraan", met oproep om het e-mailadres achter te laten.
- `verzenden-en-afhalen`: verzenden, afhalen op afspraak, retourneren, contact. Bevat `[aanvullen]`-plekken voor verzendtermijn, verzendkosten, gratis-verzendgrens en uitzonderingen bij retour: **niet zelf invullen**.
- `contact` bestond al (zichtbaar).

**Thema-instellingen in de ontwikkelkopie:**
- Kleurpalet: de vier standaardkleuren omgezet naar #F5EFE5 (crème, was wit), #111111 (was zwart), #2B2621 (was donkergrijs), #EFE5D6 (zand, was lichtgrijs); toegevoegd: #D6B587, #C89D98, #7F6032. De kleurschema's zelf zijn nog niet nagelopen: controleer per schema achtergrond, tekst, knoppen en randen tegen de huisstijl, en het contrast van goud op crème (gebruik #7F6032 voor goudkleurige tekst op licht).
- Lettertypes: Hoofdtekst en Subkop **Jost**, Kop en Accent **Cormorant**, nu gewicht Regular; het ontwerp gebruikt 500, zet dat in de thema-instellingen op Medium als die optie er is. Cormorant Garamond zit niet in Shopify's fontbibliotheek; Cormorant komt er het dichtst bij. Alleen als Chris erom vraagt overstappen op een eigen geüpload font.
- Aankondigingsbalk: "Professionele nagelproducten · Gratis afhalen op afspraak in Nieuwendijk", link naar `/pages/verzenden-en-afhalen`.
- Footer: nieuwsbriefblok vertaald ("Blijf op de hoogte" / "Ontvang als eerste nieuwe producten, acties en Academy-nieuws."). De rest van de footer (kolommen met de twee menu's, adres en KvK/btw, monogram) moet nog volgens het ontwerp.

**Nog niet gedaan:**
- Logo en favicon (Thema-instellingen › Logo en favicon; bestanden in `_handoff/beelden/logos/`).
- Social links in de footer: nu staan de standaard Horizon-icoontjes er (Facebook, YouTube, X). Alleen Instagram en TikTok tonen (zie Vaste gegevens).
- Homepage-secties: de homepage is nog de standaard (Hero "Browse our latest products" + uitgelichte collectie).
- Producten (0 in de winkel), verzend- en afhaalinstellingen, betalingen: dat doen Chris en Esmeralda zelf in de admin.

## Open punten (niet zelf invullen, vragen)

- Bedrag gratis verzending, verzendtermijn, retourvoorwaarden.
- Cormorant (in Shopify) is gekozen in plaats van Cormorant Garamond; eigen font alleen op verzoek.
- Foto's van de salon zelf en (later) van trainingen ontbreken nog.
- Merken naast By Donja (NailSkillz, MG Art Gel, STALEKS) zijn nog niet officieel: niet tonen zonder akkoord.
- Gezinsfoto's: toestemming van de ouders van de kinderen nodig vóór publicatie.
- Prijzen in het ontwerp zijn die van By Donja; Esmeralda bepaalt haar eigen prijzen.

## Volgorde van werken

1. **Fase 1 – basis:** palet, lettertypes en aankondigingsbalk zijn al gedaan (zie hierboven). Nog doen: kleurschema's nalopen, logo, social links, footer met de twee menu's, bovenbalk-menu; homepage opbouwen met alleen standaardsecties in de juiste volgorde.
2. **Fase 2 – webshop:** collectie- en productpagina in stijl (`assets/eb.css`), productkaarten, labels.
3. **Fase 3 – maatwerk:** `eb-units`, `eb-trust-bar`, logo per sjabloon, `page.over.json` met `eb-checklist`/`eb-cta`, ronde categorieën op mobiel (`eb-category-chips`).
4. **Fase 4 – apps (Chris/Esmeralda in de beheeromgeving):** Mollie, "meld mij bij voorraad", verzendlabels, B2B-prijzen voor stylisten.

Werk per onderdeel: `npm run pull` → bouwen → `npm run check` → bekijken met `npm run dev` (desktop én 390 px breed) → committen → `npm run pull` (diff bekijken) → `npm run push` naar de ontwikkelkopie → Chris laten controleren.
