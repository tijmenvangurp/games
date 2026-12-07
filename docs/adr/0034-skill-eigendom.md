# ADR 0034: Eén eigenaar per skill-ID

- **Status:** Accepted (partially superseded by [ADR 0035](0035-apm-owns-opencode-mcp.md))
- **Datum:** 2026-12-07
- **Vervangt deels:** [ADR 0029](0029-agent-harness.md)

## Context

ADR 0029 liet APM upstream-skills uit `mattpocock/skills` en
`cloudflare/skills` in de repo deployen. Sindsdien draait dezelfde set in de
globale harness van de maintainer. Daardoor bestond elke skill-ID twee keer: één
globale kopie en één repo-kopie. De repo-kopie liep achter, want de globale set
wordt vaker bijgewerkt.

OpenCode laadt skills in deze volgorde, waarbij een latere map wint:

`.claude/skills` < `.agents/skills` < `~/.config/opencode/skills` < `.opencode/skills`

Een repo-kopie in `.claude/skills` of `.agents/skills` verliest dus altijd van de
globale set. Zo'n kopie is dood gewicht, of erger: een onzichtbare override
waardoor een bug lijkt te komen van een skill die nooit draait.

Als alternatief is overwogen om de repo-kopieën bij te werken en te houden. Dat
legt het eigendom bij twee plekken en vraagt elke keer een handmatige sync. Dat
is de dubbele bron die dit probleem juist veroorzaakt.

## Beslissing

1. **Eén skill-ID heeft precies één eigenaar:** de globale harness of deze repo,
   nooit allebei.
2. **De globale harness bezit de gedeelde skills.** De bron is
   `tijmenvangurp/harness`. APM deployt ze naar `~/.config/opencode/skills`
   (89 skills), `~/.claude/skills` en `~/.agents/skills`. Deze repo vendort ze
   niet.
3. **Deze repo bezit alleen projectskills.** De bron is
   `.apm/skills/<id>/SKILL.md`. Dat zijn `spellen-adr`, `spellen-audio`,
   `spellen-deps`, `spellen-game`, `spellen-quality`, `spellen-review`,
   `spellen-ui` en `research-game`.
4. **De APM-uitvoer is build-output en per client.** `apm install
   --legacy-skill-paths` schrijft naar `.opencode/skills/` (OpenCode),
   `.claude/skills/` (Claude Code) en `.codex/skills/` plus `.agents/skills/`
   (Codex). Die mappen staan in `.gitignore` en worden niet gecommit. Zonder de
   flag schrijft APM 0.39 alle skills naar de gedeelde `.agents/skills/`-map.
   OpenCode leest die map, maar hij rankt onder `~/.config/opencode/skills`; een
   gedeelde skill zou dan de projectversie overschrijven. Daarom staat de flag in
   `package.json` en in de README.
5. **`apm.yml` declareert geen upstream-skills meer.** Alleen de MCP's blijven:
   `nx`, `context7` en `firecrawl-hosted`.
6. **De drie doelen blijven.** `targets` staat op `opencode`, `claude` en
   `codex`, zodat iedere contributor de projectskills krijgt.
7. **De Fallow-MCP vervalt.** De globale `fallow`-skill stuurt de CLI aan; de
   MCP-server voegde daar niets aan toe. De CLI blijft in `package.json` voor
   `pnpm run fallow` en `pnpm run boundaries`.

## Gevolgen

- Een contributor installeert eerst de globale harness en daarna
  `corepack pnpm run harness:install` voor de projectskills.
- De repo onderhoudt alleen `.apm/skills/`; een upstream-update raakt de repo
  niet meer.
- De deploy-mappen staan lokaal maar niet in git. Een verse clone maakt ze met
  `corepack pnpm run harness:install`.
- De lockfile bevat alleen de MCP-afhankelijkheden.
- APM's OpenCode-MCP-adapter schrijft de V1-vorm zolang `opencode.json` nog geen
  `mcp.servers` heeft. Zie [ADR 0035](0035-apm-owns-opencode-mcp.md): sindsdien
  is `opencode.json` de bron en staat dat bestand in git.
- Een gedeelde skill uit de repo verwijderen kan niets breken, want de globale
  set is de enige eigenaar van die ID.
- De bestaande `LICENSES/mattpocock-skills-MIT.txt` en
  `LICENSES/cloudflare-skills-Apache-2.0.txt` blijven staan voor de herkomst van
  de globale set.

## Bronnen

- [OpenCode skills](https://opencode.ai/v2/docs/skills)
- [Agent Package Manager](https://microsoft.github.io/apm/)
- [ADR 0029](0029-agent-harness.md)
