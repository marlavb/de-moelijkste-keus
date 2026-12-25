# Podiumagenda

Eén agenda voor de theaters waar je met de [Podiumpas](https://www.podiumpas.nl/)
terechtkunt. Elke nacht halen we de agenda's van de theaters op. De app
toont ze als één doorzoekbare agenda op je telefoon.

- Live: <https://marlavb.github.io/de-moelijkste-keus/>
- Over de scraper, voor theaters: [bot.html](https://marlavb.github.io/de-moelijkste-keus/bot.html)
  (wat we ophalen, hoe vaak, en hoe je bezwaar maakt)

Repo: `de-moelijkste-keus`. De blokken tussen `AUTO`-markers hieronder
worden automatisch bijgewerkt (zie [Automatisch bijgewerkt](#automatisch-bijgewerkt)).

<!-- AUTO:aantallen:start -->
- Theaters: **81** (43 ok, 23 terugval, 14 gepauzeerd, 1 leeg)
- Voorstellingen (titel per theater): **5504**
- Speeldata: **7648**
- Laatste refresh: **25 december 2026, 05:29** (Amsterdamse tijd)
<!-- AUTO:aantallen:end -->

## Functies

- **Agenda**: alle komende voorstellingen per dag, zoeken in alles wat je
  ziet (titel met maker, de titel van het theater, maker, theater en stad;
  zonder accenten, `public/js/zoeken.js`; een zoekterm van hooguit drie
  tekens, zoals "NDT" of "ITA", vanaf het begin van een woord). De kop
  toont vast "N actieve theaters in M steden": alle theaters met
  voorstellingen, los van Mijn theaters, filters en zoeken. Standaard de
  komende 30 dagen ("Toon … verder in de toekomst").
- **Filters**: "Wanneer" (snelkeuze Vandaag, Morgen, Dit weekend (vr–zo),
  Deze week (t/m zondag), Volgende week (ma–zo), Deze maand; of eigen datums
  van–tot; plus weekdagen, combineerbaar; in Amsterdamse tijd, logica in
  `public/js/wanneer.js`; een datumbereik heft de 30-dagengrens op), stad,
  theater, genre, alleen Podiumpas (ook "Podiumpas?":
  nog niet bekend of de pas geldt), alleen watchlist,
  "Verberg volle voorstellingen" (uitverkocht, wachtlijst, afgelast) en
  "Verberg gezien". De keuze wordt onthouden; de kop van een filtergroep
  vat hem samen ("Dit weekend · za", "Utrecht +2"), ook ingeklapt.
- **Detailscherm**: info, reserveren, Podiumpas per speeldatum ("Podiumpas:
  nog niet bekend" met de toelichting als dat zo is), andere data en
  "Ook te zien bij" (theaters op hun eerstvolgende speeldatum; volle data grijs en doorgestreept), in je agenda zetten.
- **Theaters per provincie**: theaters aan of uit, per theater, per stad of per
  provincie (vinkje met aan/uit/deels). Gepauzeerde theaters staan er met een
  melding. Met "Lijst | Kaart" ook op een kaart (Leaflet en OpenStreetMap,
  pas geladen als je de kaart opent): een speldje per theater, aan/uit in de
  popup. De coördinaten staan vast in `src/lib/config.js` (`locatie`, met
  bron); de app en de nachtrun geocoderen niet.
- **Watchlist**: voorstellingen die je wilt zien, één regel per voorstelling,
  met de eerstvolgende datum en de stand: "Afgelast", "2 van 5 data afgelast" of "Niet meer in de
  agenda". Elk item heeft een eigen knop om het weg te halen; een item dat niet
  meer in de agenda staat opent een eenvoudig scherm (titel, maker, genre) met
  de bladwijzer.
- **Gepland**: een speeldatum die je wilt bezoeken, met of zonder kaarten. Na de
  speeldag (Amsterdamse tijd) gaat hij vanzelf naar Gezien; afgelast of
  verplaatst gaat stil uit de planning.
- **Gezien met sterren**: je bezoekgeschiedenis, 1 tot 5 sterren in halve
  stappen, sorteren op laatste bezoek of beoordeling. Een item zonder maker
  of genre (bv. zelf aangevinkt) wordt aangevuld zodra de voorstelling in de
  agenda staat; een bestaande maker blijft staan. Komt een voorstelling op
  Gezien (zelf aangevinkt, of vanuit Gepland na de speeldag), dan gaat hij
  van de watchlist ("Ook van je watchlist gehaald · Ongedaan maken"); zet je
  hem daarna opnieuw op de watchlist, dan blijft hij staan. Wat op beide
  stond van vóór je laatste bezoek, wordt bij het laden opgeruimd.
- **Profiel** (na inloggen met Google): een kaart met avatar, naam en
  @gebruikersnaam, de kaart Vrienden (aantal vrienden, badge bij nieuwe
  verzoeken) en je lijsten. Rechts in de kop twee knoppen: Berichten (met
  het aantal ongelezen) en Instellingen. Alles hierboven werkt ook zonder
  inloggen (alleen op dat apparaat); ingelogd synchroniseert het tussen je
  apparaten.
- **Instellingen** (Profiel → tandwiel, `#/profiel/instellingen`): Account
  (gebruikersnaam en naam wijzigen), Privacy (Vindbaar op naam, Wat vrienden
  zien), Meldingen (Mail), en onderaan Uitloggen en Account verwijderen.
- **Vrienden**: zoeken op gebruikersnaam of op volledige naam (exact; alleen
  wie "Vindbaar op naam" aan heeft: standaard uit, te kiezen bij het maken
  van je profiel en te wijzigen in Instellingen), verzoeken, eenmalige
  uitnodigingslink, blokkeren.
- **Delen**: je Gezien (met sterren) en Watchlist voor vrienden, per onderdeel
  aan of uit.
- **Uitnodigen**: een vriend uitnodigen voor een geplande voorstelling; zij
  gaan mee of kunnen niet, en je ziet wie er kaarten heeft.
- **Berichten**: uitnodigingen en reacties, met een teller op de knop in de
  kop van Profiel en op het tabje Profiel.
- **Mail**: een korte mail bij een nieuwe uitnodiging (uit te zetten in
  Instellingen → Mail). Je adres is nooit zichtbaar voor anderen.
- **Account verwijderen** (Instellingen, onderaan): na een bevestiging en opnieuw
  inloggen gaat alles van je account weg, ook bij je vrienden (vriendschappen,
  plannen, berichten); je gebruikersnaam is daarna weer vrij. Op het apparaat
  kun je je lijsten laten staan of ook wissen.

Privacy: [privacy.html](https://marlavb.github.io/de-moelijkste-keus/privacy.html).

## Hoe het werkt

- **Scraper** (`src/`, Node 20 + Playwright): haalt per theater de agenda op,
  netjes (robots.txt, crawl-delay, eigen user-agent met link naar `bot.html`)
  en schrijft `public/data/shows.json`, `scrape-status.json` en
  `theaters.json`. Faalt een theater, dan valt het terug op de vorige data van
  dat theater; een netwerkfout (DNS, verbinding) krijgt eerst één herpoging
  na een minuut. Is robots.txt onbereikbaar (5xx, time-out of netwerkfout,
  ook na één herpoging), dan geldt volgens RFC 9309 "alles verboden": het
  theater wordt die nacht overgeslagen, de vorige data blijft staan en de
  nachtrun meldt "robots.txt niet bereikbaar (HTTP 500)". Een 404 betekent
  "geen regels". Theaters, steden, provincies en Podiumpas staan in
  `src/lib/config.js` (met bron en datum); een theater dat ons weert staat daar
  op `gepauzeerd` en krijgt geen enkel verzoek. Gedeelde modules per platform:
  `peppered.js` (Peppered), `wpTheatre.js` (Theater for WordPress),
  `cre8ion.js` (The Cre8ion.Lab) en `xcom.js` (X-com met Itix: het
  JSON-endpoint `/shows.php`, bij Rabo Theater De Meenthe en De Reggehof). Bellevue en Frascati lezen alle speeldata
  van de agendapagina's zelf (een verborgen paneel per productie), zonder
  detailpagina's: bij Bellevue ~25 verzoeken (~2 min) in plaats van ~205.
  Orpheus (Apeldoorn) en Agnietenhof (Tiel) werken net zo; bij Agnietenhof
  krijgt alleen een kaart met meer speeldata (knop "Speeldata", zonder
  paneel) een detailpagina, en films vallen weg. Bij Aan de Slinger
  (Houten) vallen films (tag "Film", "Vroege Film: …") ook weg. Bij Podium
  Mozaïek (Amsterdam) vallen workshops en cursussen ("Workshop: …") weg;
  gesprekken en talks blijven.
  Daarnaast laat de centrale nabewerking (`src/lib/geenVoorstelling.js`) bij
  alle theaters weg: titels die beginnen met Workshop, Cursus of Masterclass
  (ook "SoundLAB workshop …"; "Workshopvoorstelling" blijft), samengestelde
  woorden en meervouden ergens in de titel ("Circusworkshop", "Danscursus",
  "verschillende workshops"; "Workshoporkest" blijft), het genre "Workshop"
  als enige soort, voorstellingen met de tag Film zonder enige podiumtag
  ("Film", "Drama, film", "Horror, film", "Film, Festival") en
  filmvertoningen op titel (Cinekid Festival, Underground Cinema, European
  Outdoor Film Tour, Diner Zin in Film, "Filmvertoning: …", "… film:" of
  "… film (AL)"; filmmuziek en filmorkesten blijven), rondleidingen
  ("rondleiding", "guided tour", "public tour", "Kijkje achter de schermen";
  niet "tour" alleen of "Theatertour") en quizzen (een
  woord dat op "quiz" eindigt: Pubquiz, Jaarquiz; niet "Quizmaster"). Film als extra tag
  naast een podiumgenre (Bijlmer Parktheater) blijft. De log telt per
  theater wat er wegvalt.
  Karavaan (Theater de Drukkerij, Alkmaar) haalt elke nacht alle ~10
  detailpagina's op voor de aanvangstijd en "uitverkocht" (geen detailcache).
  Carré leest de agenda (titels, producties) en per productie de JSON van
  `/api/render/voorstelling/<slug>`, die de site zelf ook gebruikt: elke
  speeldatum met tijd, status (wachtlijst, uitverkocht, afgelast, "bel ons")
  en de Ticketmatic-link, met een detailcache (`cache/detail/carre.json`;
  binnen 7 dagen elke nacht, de rest wekelijks).
  Van Huis Oostpool (Arnhem) nemen we uit de agenda van Theater Oostpool
  alleen de speeldata in het eigen huis; de tournee staat al bij de andere
  theaters.
  TAR (Arnhem) leest de agendapagina en daarna het eigen lijst-endpoint van
  de site (zoals de knop "meer laden"); Happy Hour, residenties en workshops
  laten we weg.
  Overijssel (okt 2026): De Meenthe (Steenwijk) geeft per speeldatum zaal,
  genre en Itix-status in JSON; regionale voorstellingen, de evenementenhal en
  een paar reeksen krijgen geen Podiumpas, kerkconcerten staan erin met een
  locatie en Podiumpas onbekend (`null`: de pagina zegt "in het theater"). De Reggehof (Goor) geeft HTML-blokken in JSON, genre via de
  genrefilters van de site; "zitten" en "staan" worden één voorstelling, en
  een uitverkocht-status is er niet (robots.txt van de Itix-host verbiedt
  die); Podiumpas bij alle voorstellingen (eigen Podiumpas-pagina, 12 okt
  2026), met een melding dat verhuringen en kaartverkoop door derden niet
  meetellen (niet te herkennen in de data). Schouwburg Hengelo leest de lijstpagina's (één tegel per speeldatum);
  de Podiumpas geldt alleen in de Middenzaal en Rabozaal, tot €50 (de lijst
  heeft geen prijs: true met een melding; boven €50 false), "Regionaal" is
  onbekend (`null`), en welke regel de voorstelling
  is en welke de artiest, volgt uit de URL. Een tegel met een periode ("t/m")
  krijgt de speeldata van de detailpagina. Zwolse Theaters (Schouwburg Odeon
  en Theater de Spiegel) haalt de lijst via de eigen API van de site (per 10)
  en per productie de detailpagina (datum, tijd, prijs en status per
  speeldatum; samengevoegde speeldata worden zo per dag gesplitst), via de
  detailcache met een grens van 150 per nacht. MIMIK (Deventer, zelfde
  platform als Munttheater; de agenda via /mvc/ verbiedt robots.txt) leest
  sitemap.xml en de productiepagina's via de detailcache: hooguit 80 per
  nacht (opbouw over 3 nachten), daarna nieuwe adressen meteen, producties
  in de komende 7 dagen dagelijks en de rest wekelijks. Alleen de
  categorieën uit MIMIK's eigen theaterfilter komen erin (Cabaret, Dans,
  Fysiek theater, Junior, Muziektheater, Special, Theater, Theaterconcert,
  Woordkunst); films, filmreeksen (Cinekid, Royal Ballet and Opera, …) en
  speeldata in een filmzaal vallen weg, en een onbekende nieuwe categorie
  valt ook weg met een waarschuwing in de log. Podiumpas bij die
  theatercategorieën; "Te gast" (gastvoorstellingen) komt erin, maar alleen
  in de theaterzaal en met Podiumpas onbekend (`null`, met een noot).
  Reserveren alleen via hun formulier.
  De Tamboer (Hoogeveen) is een Phoenix LiveView-site: `?resultaten=30` in
  de URL geeft alle speeldata in één verzoek (de knop "Bekijk meer" werkt
  via een websocket); een Cloudflare-challenge of 403 geldt als blokkade.
  De Muze (Noordwijk) leest de WordPress-lijstpagina's; films en besloten
  voorstellingen vallen weg, de prijs staat op elke kaart (Podiumpas tot
  €50, reserveren alleen via kassa, mail of telefoon); bij de categorie
  "Verenigingen & Organisaties" is de Podiumpas onbekend (`null`). Grand Theatre
  (Groningen) staat op één pagina; verhuur en voorstellingen met een
  ticketlink buiten de eigen kaartverkoop krijgen geen Podiumpas
  (reserveren alleen per mail). Zijn robots.txt gaf op 8 en 9 okt 2026
  HTTP 500, en dan slaat de run hem over.
  Waar zaal, uitsluitingen of speeldata alleen op een detailpagina staan
  (Musis Arnhem; Schaffelaartheater, waar robots.txt de agenda-API verbiedt
  en we de productie-adressen uit sitemap.xml halen, hooguit 120 nieuwe
  pagina's per nacht; Zwolse Theaters; Schouwburg Hengelo, alleen periodes),
  komen die uit een cache tussen runs (`detailCache.js`, bestand
  `cache/detail/<theater>.json`, door de nachtelijke run gecommit): een nieuwe
  productie meteen, een bekende hooguit één keer per week, verspreid over de
  week; die gegevens kunnen dus tot een week achterlopen. Dubbele speeldata gaan eruit binnen een
  theater en tussen vaste paren theaters met één agenda-overlap
  (`dedupe.js`). Titels: waar een theater per genre een vaste volgorde van
  maker en titel heeft, wordt dat "Titel – Maker"; content warnings,
  "met o.a. …", leeftijden en ondertitels als "reprise", "20 jaar …" of
"In Concert" worden nooit maker maar beschrijving; een cast in het
  makerveld ook niet ("Mark Rietman e.a.", "Soy Kroon als …", een rij van
  drie namen of meer): die gaat vóór de beschrijving. Een slogan als maker
  ("… !", "… de Musical", een hele zin; `isSloganOfCast`) is soms de
  voorstellingsnaam bij een omgedraaide titel: staat de titel elders als
  maker en de "maker" elders als titel, dan wordt het "Voorstelling – Maker"
  ("Johnny de Mol" / "Goed dat jij bestaat!" → "Goed dat jij bestaat! –
  Johnny de Mol"); anders blijft hij staan, maar telt hij niet mee in de
  makermeerderheid (`makerOmdraaien.js`); "(try-out)", "(reprise)",
  "(première)" en "(voorpremière)" gaan overal uit de titel naar de
  beschrijving, bij elk theater, ook als los titeldeel ("Baby Reindeer –
  première") (de titel mét label blijft als `titelBron`,
  zodat oude watchlist-, Gezien- en plansleutels en die van vrienden
  meegaan); een reeksnaam vooraan de titel ("Herfststukjes: …", "November
  Music: …", per theater in `config.js` als `reeksVoorvoegsels`) gaat op
  dezelfde manier naar de beschrijving; een statuswoord als los titeldeel
  ("… – UITVERKOCHT", "… (laatste kaarten)") gaat uit de titel en wordt de
  status als het theater nog geen status gaf (een titel die alleen uit zo'n
  woord bestaat, zoals de voorstelling "Laatste Kaarten", blijft); een paar titels waar
  een theater artiest en voorstelling omgedraaid heeft of alleen de artiest
  noemt, staan per theater in `OMGEDRAAID` en `VOORSTELLING_BIJ_ARTIEST`
  (`titels.js`); watchlist en Gezien gaan dan mee naar de nieuwe titel
  (`titelMapping.js`). Dezelfde productie onder verschillende titels krijgt
  via de aliaslijst (`config/aliassen.json`, `aliassen.js`; uit de
  afvinkpagina) bij elk theater één titel, ook in behouden data; de titel van
  daarvoor blijft als `titelVoorAlias`, zodat ook sleutels van na eerdere
  titelrondes meegaan, en productie-samenvoegen kort zo'n titel niet weer in.
  Wordt een titel pas door samenvoegen of meerderheid een bron uit de lijst,
  dan gaat de alias alsnog mee; de log meldt elke bron die daarna nog los in
  de data staat ("Aliasbron nog los"). Heeft R1 een omgedraaide titel
  samengesteld, dan telt ook de brontitel als bron, als het doel in die titel
  staat. Een oude sleutel die naar twee doelen gaat (die zet de app niet om),
  geeft een waarschuwing in de run (`sleutelsMetMeerDoelen`).
  Dezelfde productie (zelfde
  watchlist-sleutel) krijgt bij elk theater dezelfde weergavetitel, hetzelfde
  genre en dezelfde maker: die van de meeste theaters
  (`weergaveMeerderheid.js`, `genreMeerderheid.js`, `makerMeerderheid.js`);
  de bronwaarde blijft bewaard. Dezelfde voorstelling met een langere titel
  bij het ene theater ("KING ME – 250 years of Donald Trump – Greg Shapiro")
  en een kortere bij het andere ("KING ME – Greg Shapiro") wordt één
  productie met de kortere titel; ook een titel die alleen de artiest is,
  met de voorstelling in de beschrijving ("Greg Shapiro", "KING ME | …").
  Niet bij een generiek begin ("Oudejaars", "Best of", jaartallen)
  (`productieSamenvoegen.js`); watchlist, Gezien en planning gaan mee naar
  de samengevoegde productie. Verschillen de makers alleen in wat ná " / "
  staat en is dat een gezelschap of producent (en de kern ervóór niet), dan
  wordt het de kern ("Nina van Tongeren / Theater Bellevue" en "… / Bellevue
  Producties" → "Nina van Tongeren"; "Theater Rotterdam / Glen Faria" blijft
  heel). Twee makers met evenveel theaters: dan blijft de maker zoals hij
  was. Een maker van maar één theater gaat alleen naar de andere als hij
  elders ook maker is en niet verdacht (cijfers, kleine letter vooraan,
  titel van een andere productie, nooit-maker). Een agendapagina die niet laadt, krijgt
  bij sommige theaters (ITA, Theater aan de Parade) één herpoging na een
  minuut; mislukt die ook, dan geldt de vorige data. Sommige bronnen dienen
  meer theaters tegelijk (één scrape per run): Het Cenakel (De Link,
  S.M.E.T.), Theater aan het Vrijthof (ook AINSI, via de zoekindex van de
  site), PLT (Heerlen, Kerkrade, Sittard), Musis en Stadstheater Arnhem
  (één API; het Stadstheater is tot 2028 dicht en heeft een melding) en
  Zwolse Theaters (Schouwburg Odeon en Theater de Spiegel; andere plekken in
  Zwolle bij Odeon, met locatie). Theaters zonder Podiumpas staan
  er ook in, met `podiumpas: false` (ITA, de Limburgse theaters behalve De
  Maaspoort en DOK6); waar de voorwaarden niet vast te stellen zijn, staat
  `podiumpas: null` (nog niet bekend; per voorstelling eventueel met
  `podiumpasNoot`); de nieuwste theaters draaien achteraan in de run, elk
  met een eigen tijdbudget. Besloten verhuur (zonder kaartverkoop) laten we
  weg, openbare verhuur blijft als Overig. Een genre kan per theater anders
  gekoppeld zijn (`GENRE_PER_THEATER` in `genre.js`: Komedie is Toneel bij De
  Oranjerie en het Munttheater, behalve stand-up; elders Cabaret).
- **Nachtelijke run**: `.github/workflows/refresh-data.yml` scrapet, commit de
  data naar `main` en start de deploy. De Cloud Function `startNachtrun` start
  hem elke dag om 05:00 (Amsterdam); de cron van GitHub (03:17 UTC) blijft als
  vangnet. Is de data die dag al ververst, dan stopt een tweede run meteen
  (handmatig toch draaien: "Run workflow" met `forceer`; alleen een paar
  theaters opnieuw, bv. na een terugval: `alleen` met hun id's, de rest houdt
  zijn data).
  De run wordt alleen rood als er iets te doen is: een theater twee nachten
  op rij teruggevallen (`terugvalReeks` in `scrape-status.json`), meer dan
  drie theaters in één nacht, een scherpe daling bij hetzelfde theater twee
  nachten op rij (`dalingReeks`), een gefaalde stap of een scrape van meer dan
  80 minuten. Mislukt de datapush, dan staat bovenaan een eigen fout "Data
  niet gepubliceerd" (live blijft de vorige data), los van de
  scraperesultaten. Eén nacht terugval bij hooguit drie theaters, of één nacht een
  scherpe daling, geeft een waarschuwing. Elke run heeft een samenvatting (looptijd,
  aantallen, per teruggevallen theater de fout en de reeks). Bij rood komt
  die in één GitHub-issue "Nachtrun: aandacht nodig" (label `nachtrun`); een
  groene run zonder terugval sluit het issue weer (`nachtrunSignalen.js`).
- **App** (`public/`): een PWA zonder build-stap (HTML, CSS, JavaScript-modules,
  service worker). Gehost op **GitHub Pages** via `.github/workflows/deploy.yml`
  bij elke push naar `main`.
- **Firebase** (project `de-moeilijkste-keus`):
  - **Auth**: inloggen met Google.
  - **Firestore**: watchlist, planning, Gezien, theaterkeuze, profiel,
    vrienden, delen, plannen en berichten. Toegang via `firestore.rules`.
  - **Functions** (2nd gen, Node 22, **europe-west4**, map `functions/`):
    `uitnodigingsmail` (mail bij een uitnodiging), `stopFacturering` (stopt de
    facturering bij overschrijding van het budget van €5; sinds 12 okt 2026 echt, `DRY_RUN=false`) en
    `startNachtrun` (Cloud Scheduler, start de nachtelijke run via de GitHub
    API), `zoekOpNaam` (callable: vrienden zoeken op volledige naam, 20 keer
    per dag, hooguit 10 treffers, alleen gebruikersnaam en naam terug) en
    `verwijderAccount` (callable: je eigen account en alles erover weg, met
    de admin SDK; alleen kort na opnieuw inloggen, 5 pogingen per dag; zie
    `functions/accountVerwijderen.js`; twee indexen op collectiegroepen in
    `firestore.indexes.json`), `naamIndexProfiel`/`naamIndexVoorkeur` (houden de zoekindex
    `naamIndex/{hash van de naam}` bij na een wijziging van het profiel of
    van `naamvoorkeur`; clients kunnen de index niet lezen). Bestaande
    profielen zijn eenmalig in de index gezet met
    `functions/scripts/naamindex-vullen.js` (Admin SDK; zonder `--echt`
    alleen een telling). Geheimen staan
    in Secret Manager, nooit in de repo.

## Lokaal ontwikkelen

Vereist Node.js 20+ (Functions: Node 22) en, voor de emulators, Java 21.

```sh
npm ci
npx playwright install chromium
npm --prefix firebase ci          # Firebase CLI en emulators
npm --prefix functions ci         # alleen voor de Functions
brew install openjdk@21           # emulators; zet openjdk@21/bin in je PATH
```

- App bekijken: `npx serve public` (of `python3 -m http.server 8080 --directory public`).
  Met `?emulator=1` praat de app met lokale emulators in plaats van Firebase.
- Eén theater scrapen tijdens het bouwen, uit de lokale cache:
  `SCRAPE_CACHE=1 node src/index.js --only=<id>`; met `SCRAPE_OFFLINE=1`
  erbij gaat er niets naar de site dat niet al in de cache staat (ook niet
  een API-verzoek dat geen paginanavigatie is: `metDevCache`, en ook
  robots.txt niet: die komt uit de cache, of telt als "geen regels" met een
  waarschuwing in de log). Houd
  testverkeer naar theatersites klein (zie `CLAUDE.md`).
- Aliaslijst bijwerken: `npm run alias-voorstel-maken` maakt het voorstel
  (`debug/alias-voorstel.json`, logica in `src/lib/aliasGroepen.js`) uit de
  huidige data; `npm run alias-afvinkpagina` maakt daarvan
  `debug/alias-afvinken.html` (groepen die al in `config/aliassen.json`
  staan, tellen als beoordeeld); de export daarvan gaat erin met
  `npm run alias-importeren -- <alias-keuzes-….json>` (eerst eventueel met
  `--droog`): nieuwe keuzes erbij, een opnieuw beoordeelde groep vervangt de
  oude, met een overzicht van wat er verandert. `npm run alias-voorstel`
  zet daarnaast R2 (ontbrekende maker: "Nienke Plas" → "Appeltje Eitje –
  Nienke Plas") en R3 (maker uit de titel: "Theater Oostpool – The Drama" →
  "The Drama") uit de voorstellen zonder twijfel in de lijst; alleen als de
  titeldelen kloppen en de maker een bekende maker is, nooit voor "niet
  samenvoegen", en een afgevinkte keuze gaat altijd voor.

### Testen

| Commando | Wat |
|---|---|
| `npm test` | unit-tests en UI-tests (Playwright, nep-Firebase, geen netwerk) |
| `npm run test:rules` | `firestore.rules` tegen de Firestore-emulator |
| `npm run test:e2e` | de app end-to-end met Auth- en Firestore-emulators en de echte rules; daarna een ronde met de Functions-emulator (`test-e2e/functies/`, zoeken op naam) |
| `npm run test:functions` | de Cloud Functions met emulators, een nep-SMTP-server en een nep-GitHub-API |

De emulators gebruiken altijd het project `demo-podiumagenda`, nooit het echte.

## Uitrollen

- **App**: merge naar `main` en push met `npm run safe-push`; de deploy-workflow
  zet `public/` op GitHub Pages. Hoog bij wijzigingen in de app de versie in
  `public/sw.js` op.
- **Rules**: na groene `test:rules`, vóór de app-code die ze nodig heeft:
  `npm run firebase -- deploy --only firestore:rules`.
- **Functions**: na groene `test:functions`:
  `npm run firebase -- deploy --only functions`.
- Pushen naar `main` altijd via `npm run safe-push`: die weigert zolang de
  nachtelijke run loopt of wacht, en zolang een van de testsuites faalt
  (`scripts/testpoort.js`; ook in de pre-push-hook). De suites draaien in
  drie banen tegelijk (unit · rules+functions op een tweede set
  emulatorpoorten · e2e), met een label per regel uitvoer; faalt er één, dan
  stopt alles (`PODIUM_TESTPOORT_SERIEEL=1`: na elkaar). Is precies dezelfde
  code al groen getest en is de werkboom schoon, dan slaat de poort de tests
  over (`.testpoort-groen`, `scripts/testpoortGroen.js`); elke wijziging, ook
  een niet-gecommitte, test alles opnieuw, en `PODIUM_TESTPOORT_VOLLEDIG=1`
  test altijd alles. Op macOS blijft de Mac intussen wakker (`caffeinate -i`,
  alleen als dat bestaat).
- Vóór elke commit (pre-commit-hook, `scripts/precommit.js`): geen
  conflictmarkeringen in gestagede bestanden, en de snelle unit-tests (zonder
  UI-tests). De hooks staan in `.githooks/`; `npm install` zet
  `core.hooksPath` (`scripts/hooks-installeren.js`), behalve in CI: daar
  staan de hooks uit, zodat de workflows zelf kunnen pushen. Alleen in
  noodgevallen overslaan:
  `PODIUM_GEEN_PRECOMMIT=1 git commit …`.
- Stappen in de Firebase- en Google Cloud-console staan in [`docs/`](docs/):
  mail bij uitnodigingen, budgetmelding en de billing-stop
  ([`docs/mail-en-billing-stop.md`](docs/mail-en-billing-stop.md)), het
  GitHub-token en Cloud Scheduler voor de nachtrun om 05:00
  ([`docs/nachtrun-scheduler.md`](docs/nachtrun-scheduler.md)), en het ontwerp
  van vrienden, delen en plannen met de rules
  ([`docs/vrienden-ontwerp.md`](docs/vrienden-ontwerp.md)).

## Werkafspraken

Zie [`CLAUDE.md`](CLAUDE.md): git en pushen, testverkeer naar theatersites,
botblokkades (nooit omzeilen), Podiumpas-dekking verifiëren, scrapers,
watchlist-sleutels en de README bijwerken bij nieuwe functies.

## Licentie

Alle rechten voorbehouden – zie LICENSE.

## Automatisch bijgewerkt

De blokken hieronder (en het blok met aantallen bovenaan) maakt
`scripts/readme.js`; `.github/workflows/readme.yml` draait dat na elke push
naar `main` en na de nachtelijke run, en commit alleen als er iets verandert.
Pas de tekst tussen de markers dus niet met de hand aan.

<!-- AUTO:sw:start -->
Service worker: `podiumagenda-v57`
<!-- AUTO:sw:end -->

### Theaters

Status uit de laatste refresh: `ok`, `leeg` (geen komende voorstellingen) of
`gepauzeerd` (het theater weert ons; we omzeilen dat niet). Podiumpas per
voorstelling, zoals in de app: `ja` (alle), `deels` (een deel), `nee` (geen),
`onbekend` (bij geen enkele zeker, bij een deel nog niet bekend) of `–` (geen
voorstellingen in de data). De app toont `ja` en `deels` als "Podiumpas",
`onbekend` als "Podiumpas?".

<!-- AUTO:theaters:start -->
**Noord-Holland** (25)

| Theater | Stad | Podiumpas | Status |
|---|---|---|---|
| Karavaan - Theater de Drukkerij | Alkmaar | ja | terugval |
| Bostheater | Amstelveen | nee | ok |
| De Landing | Amstelveen | deels | ok |
| Schouwburg Amstelveen | Amstelveen | ja | ok |
| Amsterdams Marionetten Theater | Amsterdam | ja | terugval |
| Bijlmer Parktheater | Amsterdam | ja | terugval |
| CC Amstel | Amsterdam | ja | ok |
| De Kleine Komedie | Amsterdam | nee | terugval |
| DeLaMar | Amsterdam | ja | ok |
| Frascati | Amsterdam | ja | terugval |
| Koninklijk Theater Carré | Amsterdam | nee | ok |
| Muziekgebouw aan 't IJ | Amsterdam | ja | terugval |
| Plein Theater | Amsterdam | nee | terugval |
| Podium Mozaïek | Amsterdam | ja | ok |
| Scala Theater | Amsterdam | ja | ok |
| Stadsschouwburg Amsterdam | Amsterdam | nee | ok |
| Theater Bellevue | Amsterdam | ja | terugval |
| Theater De Krakeling | Amsterdam | ja | ok |
| Theater de Meervaart | Amsterdam | ja | ok |
| VU Griffioen | Amsterdam | ja | ok |
| Kennemer Theater | Beverwijk | – | gepauzeerd sinds 2026-10-01 |
| Theater de Omval | Diemen | ja | terugval |
| Schuur | Haarlem | ja | ok |
| Cpunt | Hoofddorp | nee | ok |
| Zaantheater | Zaandam | ja | terugval |

**Zuid-Holland** (13)

| Theater | Stad | Podiumpas | Status |
|---|---|---|---|
| Theater het Kruispunt | Barendrecht | – | gepauzeerd sinds 2026-09-28 |
| Isala theater | Capelle aan den IJssel | – | gepauzeerd sinds 2026-09-28 |
| Koninklijke Schouwburg | Den Haag | – | gepauzeerd sinds 2026-11-07 |
| Theater aan het Spui | Den Haag | – | gepauzeerd sinds 2026-11-07 |
| Zaal 3 | Den Haag | – | gepauzeerd sinds 2026-11-07 |
| Theater Ins Blau | Leiden | ja | ok |
| Theater Koningshof | Maassluis | ja | terugval |
| De Muze | Noordwijk | deels | terugval |
| Maas theater en dans | Rotterdam | ja | ok |
| Theater Rotterdam (TR25 Schouwburg) | Rotterdam | – | gepauzeerd sinds 2026-10-14 |
| Theater Rotterdam (TR8 William Boothlaan) | Rotterdam | – | gepauzeerd sinds 2026-10-14 |
| Theater de Stoep | Spijkenisse | deels | ok |
| Stadsgehoorzaal | Vlaardingen | deels | ok |

**Utrecht** (5)

| Theater | Stad | Podiumpas | Status |
|---|---|---|---|
| Flint | Amersfoort | deels | ok |
| Aan de Slinger | Houten | deels | ok |
| Podium Hoge Woerd | Utrecht | ja | ok |
| Stadsschouwburg Utrecht | Utrecht | ja | ok |
| Theater Kikker | Utrecht | ja | ok |

**Flevoland** (2)

| Theater | Stad | Podiumpas | Status |
|---|---|---|---|
| Corrosia | Almere | ja | terugval |
| Kunstlinie | Almere | deels | ok |

**Limburg** (9)

| Theater | Stad | Podiumpas | Status |
|---|---|---|---|
| Theater Heerlen | Heerlen | nee | terugval |
| Theater Kerkrade | Kerkrade | nee | terugval |
| AINSI | Maastricht | nee | ok |
| Theater aan het Vrijthof | Maastricht | nee | ok |
| DOK6 | Panningen | deels | ok |
| Theater De Oranjerie | Roermond | nee | ok |
| Toon Hermans Theater Sittard | Sittard | nee | terugval |
| De Maaspoort Theater & Events | Venlo | deels | ok |
| Munttheater | Weert | nee | ok |

**Noord-Brabant** (12)

| Theater | Stad | Podiumpas | Status |
|---|---|---|---|
| Theater aan de Parade | 's-Hertogenbosch | deels | ok |
| Toonzaal Willem Twee | 's-Hertogenbosch | deels | ok |
| Kattendans | Bergeijk | deels | terugval |
| Parktheater Eindhoven | Eindhoven | – | gepauzeerd sinds 2026-10-06 |
| Het Speelhuis | Helmond | onbekend | ok |
| De Link | Tilburg | ja | terugval |
| Paradox | Tilburg | deels | ok |
| S.M.E.T. | Tilburg | ja | terugval |
| Schouwburg Concertzaal | Tilburg | onbekend | ok |
| Theater De Nieuwe Vorst | Tilburg | ja | ok |
| Markant Theater Maashorst | Uden | deels | terugval |
| Theater de Hofnar | Valkenswaard | deels | ok |

**Drenthe** (1)

| Theater | Stad | Podiumpas | Status |
|---|---|---|---|
| De Tamboer | Hoogeveen | – | gepauzeerd sinds 2026-10-09 |

**Gelderland** (7)

| Theater | Stad | Podiumpas | Status |
|---|---|---|---|
| Theater Orpheus | Apeldoorn | – | gepauzeerd sinds 2026-11-12 |
| Huis Oostpool | Arnhem | ja | terugval |
| Musis Arnhem | Arnhem | deels | ok |
| Stadstheater Arnhem | Arnhem | – | leeg |
| TAR | Arnhem | – | gepauzeerd sinds 2026-10-08 |
| Schaffelaartheater | Barneveld | deels | ok |
| Schouwburg Agnietenhof | Tiel | – | gepauzeerd sinds 2026-10-07 |

**Groningen** (1)

| Theater | Stad | Podiumpas | Status |
|---|---|---|---|
| Grand Theatre | Groningen | – | gepauzeerd sinds 2026-10-08 |

**Overijssel** (6)

| Theater | Stad | Podiumpas | Status |
|---|---|---|---|
| MIMIK | Deventer | ja | ok |
| De Reggehof | Goor | ja | ok |
| Schouwburg Hengelo | Hengelo | deels | terugval |
| Rabo Theater De Meenthe | Steenwijk | deels | terugval |
| Schouwburg Odeon | Zwolle | deels | ok |
| Theater de Spiegel | Zwolle | deels | ok |
<!-- AUTO:theaters:end -->
