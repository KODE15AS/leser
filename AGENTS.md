# AGENTS.md — leser

Fasit for hvordan vi jobber er RAVEN-normene i `KODE15AS/raven-platform`
(README «RAVEN-normer»). Følg dem; ikke gjenta dem her.

## Denne tjenesten

Leser er KODE15s felles tjeneste for lesing og konvertering av
dokumenter på RAVEN: PDF, Word-dokumenter og bilder inn, tekst i
Markdown ut. Én drengr: ett repo, én container (norm «container»).

Drengen er ikke bygget ennå. Det finnes ingen kode og ingen container.

## To flater

Denne fila leses både i Ravnkodr (Zoo Code) og i Cursor. Leser bygges som
Prosjekt i Ravnkodr.

- **I Ravnkodr:** reglene kommer fra Ravnkodr. Containeren bygges med
  verktøyet `bygg`, når den finnes.
- **I Cursor:** reglene er `~/AGENTS.md` og `~/.cursor/rules/`.

## Handover, Sigma og planer

Start med `handover/HANDOVER.md` (målbildet). Tilstanden står i den
nyeste Σ-en i `docs/sigma-historikk/`, eller i siste daterte fil i
`handover/` når den er nyere.

Reglene for Σ og planer står i `docs/sigma-og-planer.md` i
`KODE15AS/ravnkodr`. En overlevering i `handover/` skrives bare når
brukeren ber om det.
