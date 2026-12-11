# HANDOVER — leser

Levende spesifikasjon (norm «handover»). Hvert punkt hukes av når det er
levert og prøvd. Tilstanden ved oppstart står i
`2026-12-11-handover-0-til-1.md`.

## Hva dette er

Leser er KODE15s felles tjeneste for lesing og konvertering av
dokumenter på RAVEN. Andre drengr sender inn PDF, Word-dokumenter og
bilder, og får tilbake tekst i Markdown, side for side, med bilder av
sidene som mangler tekstlag.

Grunnen er at PDF i dag leses fem steder på raven, på fire måter
(se overleveringen). Hver av dem har egne grenser, frister og
feilmeldinger.

## Beslutninger (ikke re-diskuter uten grunn)

Fra Jørn 11.12.2026:

1. **Lesing og konvertering av dokumenter blir en egen drengr,** som
   alle drengr kan bruke ved behov.
2. **Drengen heter `leser`:** repoet `KODE15AS/leser`, arbeidskopien
   `~/dev/leser` og containeren `leser` (norm «container»).
3. **Retningslinjene for dokumentlesing står i RAVEN-normene,** i
   `raven-platform/README.md`. Drengene viser til normen og kopierer
   den aldri. Det som bare gjelder tjenesten (API, grenser, drift),
   står i `README.md` her.
4. **Repoet er offentlig hos GitHub** (bekreftet i chat 1). Alt som
   committes her, kan leses av alle.

## Ikke besluttet

Dette må Jørn avgjøre før det bygges. Forslagene fra chat 0 står i
overleveringen, og er forslag.

- [ ] **Normen:** navnet på den, teksten, og når den går inn i
      `raven-platform`.
- [ ] **Grensesnittet:** HTTP, MCP eller begge, og hva et svar
      inneholder (tekst per side, sidebilder, ord med posisjon,
      metadata).
- [ ] **Lagring:** om tjenesten lagrer noe, eller om dokumentene bare
      bor hos drengen som kaller.
- [ ] **OCR:** fast, valgfritt per kall, eller ikke i det hele tatt.
- [ ] **Formatene i første utgave,** og hva som avvises.
- [ ] **Språket:** Rust eller Python (norm «stack» åpner for begge).
- [ ] **Nettet, porten og web-UI-et** (norm «container»: hver drengr
      skal primært ha et web-UI på `https://<drengr>.kode15.app`).
- [ ] **Rekkefølgen drengene flyttes over i.**

### Merknader fra chat 1

Skrevet 11.12.2026 etter lesing av overleveringen og RAVEN-normene.
Dette er merknader til punktene over, ikke beslutninger. Det
overleveringen sier om de andre repoene, er ikke kontrollert, bortsett
fra at Cadifai kjører tesseract som kommando (`cdfy_dok/ocr.py`).

- **Språket:** norm «stack» sier Rust primært, og Python der modne
  Python-biblioteker trengs. Lesingen går gjennom kommandoer (poppler,
  pandoc, tesseract), ikke biblioteker, og `innboks.rs` i Ravnkodr er
  allerede prøvd. Det taler for Rust.
- **Normen:** utkastet navngir verktøy og kommandoer. De andre normene
  er generelle, og lar detaljene bo i repoet som eier dem. Når Leser er
  i drift, kan normen trolig krympe til «bruk `leser`», med resten i
  `README.md` her. Overgangsregelen gir avvik fra første dag i de to
  `raven-project`-repoene, som overleveringen selv påpeker.
- **Nettet:** norm «container» sier at `enhetsnett` er drengenes felles
  møteplass. Skal Leser nås på `drengr-nett`, er det en endring i
  normen og ikke et valg i dette repoet.
- **Journalføring:** overleveringen nevner ikke norm «journalføring».
  Kall til Leser krysser en drengr-grense. Det må avgjøres om de
  journalføres, eller regnes som telemetri.

## Punkter

Skrives når beslutningene over er tatt. Mønsteret er
`postgres/handover/HANDOVER.md`: ett punkt per leveranse, med prøven
som viser at den holder.

### Grunnlaget

- [x] Repoet `KODE15AS/leser` er opprettet (Jørn 11.12.2026).
- [x] Arbeidskopien ligger i `~/dev/leser` på raven, med `README.md`,
      `AGENTS.md`, `.gitignore` og `handover/`.
- [ ] Normen for dokumentlesing står i `raven-platform/README.md`.
- [ ] Planen for første utgave er skrevet og godkjent av Jørn.

## Grenser

- Leser eier ikke tolkningen av innholdet. Tabeller, celler og
  kataloger i Cadifai er Cadifais domene og blir der.
- Prøver kjøres ikke mot det som er i drift. Ravnkodr og Cadifai leser
  dokumenter selv til Leser er i drift og prøvd.
