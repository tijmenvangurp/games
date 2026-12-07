# Spellen

Publieke, statische spelletjes-app voor kinderen. De app is een Nx-monorepo met een Vite/React-frontend en Feature-Sliced Design.

## Status

[![Quality + e2e](https://github.com/tijmenvangurp/games/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/tijmenvangurp/games/actions/workflows/quality.yml)

Productie: [games.tijmenvangurp.nl](https://games.tijmenvangurp.nl/)

## Structuur

```text
apps/games/          Vite-app: index.html, public/, router, styles
libs/pages/*         schermen die lagen samenstellen
libs/widgets/*       samengestelde UI-blokken
libs/features/*      spellogica en UX per feature
libs/entities/*      domeinmodellen en pure regels
libs/shared/lib      herbruikbare helpers
libs/shared/ui       UI-primitives en iconen
libs/shared/i18n     vertalingen (Nederlands en Engels) en taalkeuze
tests/               gedeelde Vitest-suites
```

Elke slice is een eigen Nx-project met een `project.json`, `tsconfig.json` en een public API (`index.ts`). De app importeert via de aliassen `@app/...`, `@pages/...`, `@widgets/...`, `@features/...`, `@entities/...` en `@shared/...`.

## Skills

Een skill-ID heeft precies één eigenaar: de globale harness of deze repo, nooit allebei. Zo overschrijft een oude kopie nooit de actuele skill.

- **Gedeelde skills** komen uit de globale harness. APM deployt ze naar `~/.config/opencode/skills` (89 skills), `~/.claude/skills` en `~/.agents/skills`. De bron is de repo [`tijmenvangurp/harness`](https://github.com/tijmenvangurp/harness). Vendor ze niet in deze repo; werk ze daar bij.
- **Projectskills** staan in `.apm/skills/<id>/SKILL.md` en zijn eigendom van deze repo: `spellen-adr`, `spellen-audio`, `spellen-deps`, `spellen-game`, `spellen-quality`, `spellen-review`, `spellen-ui` en `research-game`.
- **Uitvoer is build-output.** Installeer met `apm install --legacy-skill-paths`. Die flag schrijft per client: `.opencode/skills/` voor OpenCode, `.claude/skills/` voor Claude Code en `.codex/skills/` plus `.agents/skills/` voor Codex. Zonder de flag leggen alle doelen hun skills in de gedeelde `.agents/skills/`; OpenCode leest die map wel, maar hij rankt onder `~/.config/opencode/skills`. Een gedeelde skill zou dan de projectversie overschrijven. Die mappen staan in `.gitignore`; commit alleen de bron in `.apm/skills/`. `corepack pnpm run harness:install` gebruikt de flag al.
- **Volgorde in OpenCode**, van zwak naar sterk: `.claude/skills` < `.agents/skills` < `~/.config/opencode/skills` < `.opencode/skills`. Een gecommitte kopie van een gedeelde skill in `.claude` of `.agents` verliest dus van de globale set: dood gewicht of een onzichtbare override. Daarom zijn die mappen hier build-output.

Een nieuwe projectskill maak je in `.apm/skills/<id>/SKILL.md` en daarna draai je `corepack pnpm run harness:install`.

## Commando's

`harness:install` vereist de [APM CLI](https://microsoft.github.io/apm/getting-started/installation/); op Debian 12 werkt `uv tool install apm-cli==0.39.4`.

```sh
corepack pnpm install
corepack pnpm harness:install  # projectskills + MCP's
corepack pnpm env:check        # valideer .env.schema
corepack pnpm dev              # nx run games:serve
corepack pnpm build            # output: apps/games/dist
corepack pnpm test:run         # Vitest zonder coverage
corepack pnpm test:coverage    # Vitest met coverage-drempel
corepack pnpm typecheck        # web- en node-config
corepack pnpm lint             # alle Nx-projecten
corepack pnpm fsd              # Steiger op libs en app
corepack pnpm elements         # element-SVG's eenmalig verversen
corepack pnpm quality          # volledige kwaliteitsgate
corepack pnpm graph            # Nx-projectgraaf
corepack pnpm affected         # gerichte checks voor de huidige branch
```

Nx gebruikt alleen een lokale cache (`.nx/`). Er is geen Nx Cloud en de app doet geen externe requests.

## Bijdragen

- [CONTRIBUTING.md](CONTRIBUTING.md) — setup, branch/PR-flow en definition of done.
- [AGENTS.md](AGENTS.md) — de harde regels en werkwijze.
- [GLOSSARY.md](GLOSSARY.md) — de domeintaal.
- [docs/README.md](docs/README.md) — de documentatie-index.

## Pokémon-assets

De memory en de quiz **Wie is deze Pokémon?** gebruiken de 151 Pokémon uit Generatie 1. Artwork en animated sprites staan lokaal in `apps/games/public/pokemon/`, zodat de app geen runtime-API of CDN nodig heeft. De geluiden komen uit de gesynthetiseerde `playSound`-set van de app. Herkomst, bronlinks en de auteursrechtelijke afweging staan in [ADR 0005](docs/adr/0005-pokemon-assets.md).

## Element-assets

**Mengelmoes** gebruikt lokale SVG's uit [Microsoft Fluent Emoji](https://github.com/microsoft/fluentui-emoji) (Flat). Die vallen onder de MIT-licentie; de volledige tekst staat in [`LICENSES/fluent-emoji-MIT.txt`](LICENSES/fluent-emoji-MIT.txt). Ontbreekt een emoji, dan valt het element terug op [Phosphor Icons](https://github.com/phosphor-icons/core) (MIT, [`LICENSES/phosphor-MIT.txt`](LICENSES/phosphor-MIT.txt)) of op een handgemaakte SVG in dezelfde platte stijl. De bestanden staan in `apps/games/public/elements/` en worden niet tijdens het spelen bij een externe host opgehaald.

## Wie was het?

**Wie was het?** gebruikt de MIT-engine uit [LifeValuable/murdoku](https://github.com/LifeValuable/murdoku), 1:1 overgenomen in `libs/entities/murdoku/model/engine`, en de bijbehorende canvas-renderlaag in `libs/features/murdoku-game/lib/vendored`. De engine is pure TypeScript: model, aanwijzingen, solver, level-io en generator. De map `model` heet in de kopie `domain`, omdat Steiger een geneste `model`-map afkeurt; de code en bestandsnamen zijn verder ongewijzigd. Upstream-commit, licentie, lokale patches en de updateprocedure staan in [`VENDORED.md`](VENDORED.md); de afweging staat in [ADR 0031](docs/adr/0031-vendored-murdoku-engine.md). De volledige MIT-tekst staat in [`LICENSES/murdoku-MIT.txt`](LICENSES/murdoku-MIT.txt). De levelbestanden, namen en teksten uit die repository zijn niet overgenomen; de zaken van het spel zijn eigen werk. De generator draait build-time en gaat niet mee de client in. De enige bitmap uit de bron, `armchair.png`, staat lokaal in `libs/features/murdoku-game/ui/assets` en wordt via Vite gebundeld. Het niveau groeit per zaak mee: de zaken zijn geordend op bordgrootte en aanwijzingsdichtheid, en het begrensde pogingenlog blijft lokaal op het toestel (ADR 0026).

## Audio

Audio is lokaal en vooraf gegenereerd; de app doet tijdens het spelen geen TTS-aanroep. Frans gebruikt de Piper-stem Tom. Nederlands gebruikt de Piper-stem **Nathalie** (`nl_BE-nathalie-medium`, CC0) voor Letterpret en voor de gesproken uitleg in Schaakles, Schaakpuzzels, Rekenen en Woordzoeker. Zie [ADR 0017](docs/adr/0017-letterklanken-en-audio.md) en [ADR 0023](docs/adr/0023-voorlezen-met-tts.md). Zo draai je de TTS-server lokaal: [docs/tooling.md](docs/tooling.md#tts-lokaal-draaien).

## Deployment

De app draait als Cloudflare Worker met static assets (`wrangler.jsonc`, workernaam `games`). **Cloudflare Workers Builds** bouwt en deployt bij elke push naar `main`; er zijn geen GitHub-secrets of API-tokens nodig.

Eenmalig in Cloudflare instellen via **Workers & Pages → `games` → Settings → Build**:

| Instelling                    | Waarde                   |
| ----------------------------- | ------------------------ |
| Git-repository                | `tijmenvangurp/games`    |
| Productiebranch               | `main`                   |
| Root directory                | `/`                      |
| Build command                 | `pnpm run build`         |
| Deploy command                | `npx wrangler deploy`    |
| Buildvariabele `NODE_VERSION` | `24`                     |
| Buildvariabele `PNPM_VERSION` | `12.16.1`                |
| Custom domain                 | `games.tijmenvangurp.nl` |

De workernaam in het dashboard moet exact `games` zijn, anders weigert de build. Na een geslaagde build staat de nieuwste versie op <https://games.tijmenvangurp.nl/>. De `workers.dev`-URL blijft als technische fallback beschikbaar.

GitHub Actions draait de Quality-gate; de deploy-workflow is verwijderd zodat er één deploypad is. `pnpm deploy` blijft beschikbaar voor een handmatige deploy vanaf een machine met Cloudflare-toegang.
