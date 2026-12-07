# Documentatie

Begin bij `../README.md` voor wat de app is, de scripts en deployment. Deze map
bevat de afspraken, beslissingen en het onderzoek.

## Samenwerken en tooling

- `../CONTRIBUTING.md` — setup, branch/PR-flow, commit-scopes en definition of done.
- `../AGENTS.md` — de harde regels en werkwijze voor mens en agent.
- `../GLOSSARY.md` — de domeintaal van Spellen.
- `../VENDORED.md` — de 1:1 overgenomen MIT-code: bron, commit, licentie, lokale patches en updateprocedure.
- `tooling.md` — Nx-daemon, cache, Fallow, TTS, Varlock en de bijbehorende permission-regels.
- `design-system.md` — de visuele basis, gedeelde componenten en spraak.
- `thumbnails.md` — de stijlafspraken en prompts voor de spelthumbnails, plus het script dat ze bouwt en controleert.
- `agents/issue-tracker.md` — GitHub Issues via `gh`.
- `agents/triage-labels.md` — de labels voor de triage-skills.
- `agents/domain.md` — hoe de skills `GLOSSARY.md` en de ADR's lezen.

## Beslissingen

- `adr/README.md` — de volledige, genummerde ADR-index (0001–0034).
- `adr/template.md` — het template voor een nieuwe ADR.
- `adr/0001-publieke-statische-spellen-app.md` — waarom een aparte publieke, statische repository.
- `adr/0002-kwaliteitsgate.md` — dezelfde kwaliteitscontroles als `homelab-control`, inclusief de afwijking rond pnpm `minimumReleaseAge`.
- `adr/0003-originele-spelassets.md` — waarom de games originele personages gebruiken en geen beschermde of externe assets.
- `adr/0004-nx-monorepo.md` — de Nx-monorepo, FSD-grenzen en lokale cache.
- `adr/0005-pokemon-assets.md` — lokale Pokémon-assets en de CSP-afweging.
- `adr/0006-schaaktutorial.md` — de eerste schaaktutorial met chess.js en react-chessboard.
- `adr/0007-schaaktutorial-uitbreiding.md` — waarom de schaaktutorial alle stukken en de eerste speciale regels dekt.
- `adr/0008-schaakpuzzels.md` — de lokale Lichess-puzzelsselectie en de puzzelrunner.
- `adr/0009-woordzoeker.md` — de woordzoeker, de generator-bibliotheek, de formaten en de zoomstand.
- `adr/0010-tafel-topper.md` — de reken trainer, de niveaus, sterren en lokale beste scores.
- `adr/0011-woordzoeker-richtingen.md` — de eigen generator en de richtingniveaus van de woordzoeker.
- `adr/0012-optionele-accounts-en-sync.md` — optionele ouderaccounts, kindprofielen en sync zonder loginmuur.
- `adr/0013-privacy-optionele-accounts.md` — dataminimalisatie, toestemming, bewaartermijnen en verwerkers.
- `adr/0014-schaaktutorial-een-opdracht-per-scherm.md` — minder tekst, een coachbubbel en een visuele hint in de schaaktutorial.
- `adr/0015-schaakpuzzels-uitbreiding.md` — 90 extra Lichess-puzzels, mat-in-twee, tactieken en meer stukvariatie.
- `adr/0016-schaakpuzzeloverzicht.md` — het puzzeloverzicht en lokaal bewaarde opgeloste puzzels.
- `adr/0017-letterklanken-en-audio.md` — de klank-letterkoppeling, de Nathalie-stem en de prototype-woordaudio.
- `adr/0018-vlaggenspel.md` — lokale vlaggen, landennamen, continenten en de licentieketen.
- `adr/0019-wereldkaart.md` — de wereldkaart met d3-geo en Natural Earth.
- `adr/0020-kaartpuzzel.md` — de kaartpuzzel als tweede speelwijze van Vlaggenreis.
- `adr/0021-provinciegeometrie.md` — de provinciegeometrie uit Natural Earth.
- `adr/0022-schaakbord-tikken-is-kijken.md` — tikken is kijken, slepen is zetten.
- `adr/0023-voorlezen-met-tts.md` — de gedeelde spraakspeler, Nathalie-audio, catalogusontdekking en de coverage-poort voor nieuwe games.
- `adr/0024-schaakpartij-en-lokale-stockfish.md` — de schaakhub, pass-and-play, de lokale Stockfish-wasm, de CSP-uitbreiding en lokale opslag.
- `adr/0025-vier-op-een-rij.md` — twee bordgroottes, pure regels, een eerlijke starter, de kleuren van de spelers en de computer als tegenstander.
- `adr/0026-adaptief-niveaumodel.md` — adaptieve niveaus per spel, de 70–85%-regel, hinttrap, herhaalqueue en foutvriendelijke feedback.
- `adr/0027-schaakcoordinaten-buiten-het-bord.md` — de coördinaten buiten het bord, meedraaiend met de bordstand en een compactere paginakop tijdens een partij.
- `adr/0028-ganzenbord.md` — de klassieke regels, de pure beurtengine, de hergebruikte publiek-domeinkaart en de keuze voor 2,5D in plaats van Three.js.
- `adr/0029-agent-harness.md` — APM, gedeelde skills en MCP's, wat lokaal blijft en welke data de machine verlaat.
- `adr/0030-typepret.md` — react-simple-keyboard als toetsenbord, eigen invoerlogica, acht lessen met een foutvriendelijke ronde van 20 toetsen en de ontgrendelregel.
- `adr/0031-vendored-murdoku-engine.md` — de 1:1 MIT-overname, het formatter- en lintbeleid, de coverage- en Fallow-grens en de onderhoudsafspraak.
- `adr/0032-draaiwerk.md` — Draaiwerk als deterministische tandwielpuzzel, de MIT-port van de involute generator, 33 levels in acht hoofdstukken, de starre as en de landscape-tabletlayout.
- `adr/0033-meertaligheid-nl-en.md` — i18next met Nederlands als standaard en Engels als keuze, `defineTexts` per slice, de taalknop en waarom voorlezen in het Engels zwijgt.
- `adr/0034-skill-eigendom.md` — één eigenaar per skill-ID, gedeelde skills uit de globale harness, projectskills in `.apm/skills/` en de APM-uitvoer als build-output.

## Onderzoek

- `research/2026-10-17-game-stack-dependencies.md` — drag-and-drop, animatie en geluid binnen de statische/CSP-regels.
- `research/2026-10-17-arrows-puzzle-escape.md` — mechanica, levelvorm en implementatiemodel voor de echte _Arrows – Puzzle Escape_-lijnenmaze.
- `research/2026-10-18-opensource-webgames.md` — open-source webgames als inspiratie voor wereldoriëntatie en nieuwe spellen.
- `research/2026-10-18-woordzoeker-libraries.md` — vergelijking van woordzoeker-bibliotheken en de keuze voor `@aydee-app/word-search`.
- `research/2026-10-18-frans-luisterspel.md` — bestaande content, TTS-stemmen en spelconcept voor een Frans luisterspel met flipcards en sorteren.
- `research/2026-10-18-letters-leren-basisschool.md` — methodiek voor letters leren in groep 1–3, de lettervolgordes van VLL en Lijn 3, en ontwerpimplicaties voor een letter-spel.
- `research/2026-10-18-letterdidactiek-en-spelletjes.md` — didactische principes, klassenspelletjes, digitale letter-apps en concrete spelmodi voor een letter-spel.
- `research/2026-10-18-auth-backend-betterauth.md` — onderzoek naar Better Auth, een Workers/D1-backend en gefaseerde sync van voortgang binnen de statische/CSP-regels.
- `research/2026-10-19-mengelmoes-assets.md` — spritebronnen, dnd-kit en visuele richting voor een Little Alchemy-achtig combinatiespel.
- `research/2026-10-19-voorlezen-met-tts.md` — onderzoek naar vooraf gegenereerde Nederlandse TTS met de bestaande Nathalie-stem, leesafhankelijkheid per game en ontwerpprincipes voor audiofeedback.
- `research/2026-10-20-boardgame-io.md` — of boardgame.io Vier op een Rij en latere bordspellen simpeler maakt: React 19-test, bundelmeting en herzieningsmomenten.
- `research/2026-10-21-mengelmoes-audio-en-sfeer.md` — audio, sfeer en feedback voor Mengelmoes.
- `research/2026-11-05-ganzenbord-libraries.md` — bibliotheken en bronnen voor Ganzenbord: dobbelsteen-componenten, spellogica, bordopbouw, iconen, historische borden en de regelvarianten.
- `research/2026-11-07-typepret-libraries.md` — welke library Typepret kan gebruiken: react-simple-keyboard voor het toetsenbord, en waarom er voor de typelogica geen bruikbare library is.
- `research/2026-11-14-draaiwerk.md` — Draaiwerk: onderzoek naar 24 levels met elk een nieuw ingrediënt, liggende en compacte as, riem, ketting, rupsband, tandheugel, generator en lift, met echte involute tandwielen uit een MIT-generator. De eerste release bouwt de eerste 16 levels.
- `research/2026-11-15-draaiwerk-riem-en-ketting.md` — waarom de riem en ketting in Draaiwerk nog niet als materiaal lezen, wat Beltz en mechanism-lab daar al aan oplossen, en welke SVG-animatie of library daarna nodig is.
- `research/2026-11-15-murdoku.md` — regels, aanwijzingensemantiek, een MIT-engine en procedurele art, spritebronnen en een afgebakende eerste versie voor een Murdoku-achtig logicamysterie.
- `research/2026-11-21-geheime-code.md` — het werkbladtype met een symbolenlegenda, de keuze voor D met A’s serif en B’s kleur, en een afgebakende eerste versie van Geheime Code.
- `research/verrijkingsmaterialen/README.md` — de SLO-leermiddelenlijst (hoog)begaafden uit 2011, per leerjaar geëxtraheerd, met aanknopingspunten voor de spellen.
- `research/verrijkingsmaterialen/bronnen.md` — herkomst van de SLO-PDF en een index van de 70 unieke bron-URL's.
- `research/verrijkingsmaterialen/slo-leermiddelenlijst-hoogbegaafden-2011.pdf` — de bron-PDF van de SLO-lijst.
- `research/actuele-bronnen/README.md` — zelfstandige ontsluiting van zes bronnen over verrijkingsmaterialen: SLO, Project Talent, De Verrijking, KlasCement, Briljant en HBwebshop.

## Plannen en ideeën

- `plans/2026-10-18-franse-lessen.md` — plan om de Franse lessen schaalbaar te maken met een curriculum, validator, dynamische route en audio-check.
- `plans/2026-10-19-voorlezen-in-alle-games.md` — plan voor een gedeelde spraakspeler, een catalogus met teksthashes en gefaseerde audio in de Nederlandse games.
- `ideas/sudoku-speelser.md` — backlog met kindvriendelijke sudoku-ideeën en de gekozen eerste stap.
- `ideas/letter-spelletjes.md` — spelconcepten voor een letter-spel: de Letterronde, zes engines en een gefaseerde roadmap.
- `ideas/spelideeen.md` — verzamelde educatieve spelideeën, prioriteiten en aandachtspunten.
- `prototype/README.md` — het klankprototype en de bijbehorende tar.

Nieuwe architectuur-, privacy-, routing- of deploymentbeslissingen krijgen een
eigen ADR in `adr/`. Werk bij het toevoegen zowel `adr/README.md` als deze
index bij.
