# ADR 0035: APM beheert de OpenCode-MCP-configuratie

- **Status:** Accepted
- **Datum:** 2026-12-07
- **Vervangt deels:** [ADR 0029](0029-agent-harness.md), [ADR 0034](0034-skill-eigendom.md)

## Context

ADR 0029 hield de OpenCode-MCP's handmatig in `opencode.jsonc`, omdat APM de
V1-vorm naar `opencode.json` schreef en OpenCode V2 `mcp.servers` leest. Daardoor
stond dezelfde configuratie op twee plekken: `apm.yml` voor Claude Code en Codex,
en `opencode.jsonc` voor OpenCode.

APM 0.39.4 schrijft de V2-vorm zodra het doelbestand al een `mcp.servers`-object
heeft. Dat is opgelost in APM 0.36.0 via microsoft/apm#3112 en PR #3414. Een
tweede bestand is dan niet meer nodig.

## Beslissing

1. `opencode.json` is de enige OpenCode-configuratie en staat in git. Het bestand
   bevat `$schema`, `permissions` en `mcp.servers`.
2. `apm.yml` is de bron voor de MCP-servers. APM schrijft `opencode.json`,
   `.mcp.json` en `.codex/config.toml`.
3. `opencode.jsonc` vervalt.
4. `corepack pnpm run harness:install` is één commando:
   `apm install --legacy-skill-paths --no-policy`.
5. Bewerk het MCP-blok niet met de hand. APM neemt het over en laat de
   permissieregels staan.

## Gevolgen

- Eén bron voor MCP's. De V1/V2-opsplitsing en de
  `--only mcp --target claude,codex`-workaround verdwijnen.
- `opencode.json` staat in git en verandert alleen als `apm.yml` verandert.
- Een verse clone heeft na `harness:install` geen handmatige stap meer nodig.
- APM schrijft geen velden die alleen OpenCode kent, zoals `pool`. Wie zo'n veld
  toevoegt, moet dat hier vastleggen, want APM laat het staan maar beheert het
  niet.

## Bronnen

- microsoft/apm#3112 en PR #3414.
- OpenCode MCP-documentatie: `mcp.servers`, `disabled`, `codemode`.
