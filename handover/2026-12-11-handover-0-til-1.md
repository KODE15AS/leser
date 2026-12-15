# Overlevering 0 til 1 — leser

Skrevet 11.12.2026 i Cursor, fra en chat i `ravnkodr`, på bestilling fra
Jørn. Målbildet står i `HANDOVER.md`. Denne fila sier hvor vi står, og
hva chat 1 må vite.

## Hvorfor nå

Ravnkodr fikk «Last opp fil» 9.12.2026, med egen lesing av PDF og Word.
Det var den femte drengen på raven som leser PDF. Jørn bestemte
11.12.2026 at lesingen skal bli en egen drengr for alle.

## Tilstanden

- Repoet har `README.md`, `AGENTS.md`, `.gitignore` og `handover/`. Det
  finnes ingen kode, ingen Compose-fil og ingen container `leser`.
- Introen i `README.md` er beskrivelsen Jørn la inn da repoet ble
  opprettet. Siste setning, «Retningslinjene står i RAVEN-normene», er
  ikke sann ennå: normen er ikke skrevet inn.
- Ingenting er endret i `raven-platform`, `cadifai` eller andre drengr.
- **Repoet er offentlig hos GitHub** (sett 11.12.2026 med API-et, uten
  innlogging). Det som committes her, kan leses av alle.
- Det er ikke bestemt om chat 1 går i Cursor eller i Ravnkodr.

## Hvem som leser PDF i dag

Funnet med søk i `~/dev` 11.12.2026:

| Drengr | Hvor | Måte |
|---|---|---|
| `cadifai` | `arbeidsflate/dok/cdfy_dok/` (`pdf.py`, `ocr.py`, `filtype.py`, `skann.py`, `mottak.py`) | poppler og tesseract |
| `ravnkodr` | `tjener/src/innboks.rs` | poppler og pandoc |
| `regnskapssjef` | `scripts/sorter-post.py` | `pdftotext -layout` |
| `raven-project-a-kclaslibrary` (Slettet 15 des 2026 v Jørn) | `python/tools/pdf_reader.py` | pdfplumber |
| `raven-project-d-stackup` (Slettet 15 des 2026 v Jørn) | `python/tools/pdf_reader.py` | pdfplumber |

Søket gjaldt kode og avhengigheter. Drengr som får PDF lest av en
ekstern tjeneste, er ikke lett etter.

## Det som er likt i Cadifai og Ravnkodr

- **Filtypen kjennes på innholdet,** ikke på endelsen. Endelsen brukes
  bare til å gi en bedre grunn når fila avvises.
- **Poppler som kommandoer** (`pdfinfo`, `pdftotext`, `pdftoppm`), ikke
  et PDF-bibliotek. Cadifai valgte bort PyMuPDF fordi det er AGPL.
- **Side for side:** en side har tekstlag, eller den blir et bilde.
- **Frist på hver kommando** (120 sekunder for poppler begge steder),
  og en grunn brukeren forstår når en fil avvises.
- **Originalen beholdes** ved siden av det som er laget av den.

Det som er ulikt: Cadifai leser skannede sider med tesseract, for å
finne tall i tabeller, og gir ordene med posisjon. Ravnkodr har ingen
OCR. Der leser modellen bildet av siden selv.

## Erfaringene fra Ravnkodr

Fra byggingen og prøvene 9.12.2026 (`ravnkodr`, commit `d55b0fd`, og E16
i `docs/erfaringsoverforing.md` der):

- **Pakkene i Debian trixie:** poppler-utils 25.03.0 og pandoc
  3.1.11.1. De to la 224 MB til imaget.
- **`pdftotext` skiller sidene med sideskift** (`\x0c`), også etter den
  siste. En tom side midt i beholder plassen sin.
- **`pdftotext -layout` holder kolonnene i tabeller,** men fyller
  avstanden mellom avsnitt med tomme linjer. De må ryddes.
- **Grensen for «har tekstlag»** er 40 tegn uten blanke på siden.
  Tallet er valgt, ikke målt.
- **Sidebilder i 150 dpi:** en A4-side blir 1246 × 1757 piksler, og ni
  skannede sider ble 6,2 MB. 110 dpi ble brukt først: der tok ni sider
  3,9 sekunder. Byttet til 150 for liten skrift, uten at 110 ble prøvd
  mot en modell.
- **Zoo Code gir ikke bilder over 5 MB til modellen.**
- **pandoc leser DOCX til Markdown** (`-t gfm --wrap=none`), med
  bildene i dokumentet lagt ut i en egen mappe.
- **En side skannet på tvers** ble lest riktig av modellen uten å
  dreies. Prøvd med én side.

Cadifai-koden er lest, ikke kjørt, i denne chatten.

## Prøvedokumenter med fasit

Dokumentene ligger i `~/dev`. Les dem der, og endre dem ikke.

| Dokument | Hva det prøver | Fasit |
|---|---|---|
| `nokkel/docs/hw/shelly-2pm-gen4/datablad.pdf` | 11 sider med tekst og tabeller | Største bryterstrøm AC: 10 A per kanal, 16 A totalt |
| `kontor-ventilasjon/nilan/dok/2023-01-14-fdv-vpr560-elektrisk-komponentliste.pdf` | 9 sider, alle skannet, side 4 på tvers | Side 4: kretskortet CTS602i, dato 26/08-2020, varenr. 78125 |
| `kontor-ventilasjon/nilan/dok/prh-trykkregulator-manual-57407a.pdf` | 28 sider, bare side 27 uten tekst | Én side blir bilde, resten tekst |
| `kodelader/docs/salgsvilkar-kode15.docx` | Word | Selgers org.nr.: 989 990 330 |
| `studio15/Erfaringsoverforing Studio15 LIGHT.docx` | Word med mellomrom og store bokstaver i navnet | Overskrifter og punktlister kommer med |

Avvisningene som ble prøvd i Ravnkodr: fil over 50 MB, tom fil, en
nettside som heter `.pdf`, og stier ut av mappen.

## Forslag fra chat 0

Dette er forslag. Jørn har ikke besluttet noen av dem.

- **Tjenesten leverer råstoffet:** tekst per side, ord med posisjon,
  sidebilder og metadata. Tolkningen blir hos drengen som kaller.
- **OCR er et valg per kall.** Cadifai trenger tesseract, Ravnkodr
  gjør det ikke.
- **Tjenesten lagrer ingenting.** Dokumentene tilhører drengen som
  kaller, med dens tilgangsstyring og backup.
- **Grensesnittet er HTTP og MCP,** slik norm «stack» sier om deling
  mellom drengr.
- **Ravnkodr flyttes over først.** Den har den enkleste bruken, og er
  prøvd med dokumentene over.

### Utkast til normen

Utkastet ble vist til Jørn i chatten 11.12.2026. Navnet «dokument» og
teksten er ikke besluttet. Når normen står i `raven-platform`, gjelder
den, og dette utkastet er historikk.

```markdown
### Norm «dokument»: Lesing av PDF og dokumenter

Gjelder alle drengr som tar imot PDF, Word-dokumenter eller bilder av
dokumenter. Felles tjeneste: drengen `leser` **(planlagt)**. Til den er
i drift, følger hver drengr reglene under i egen kode. Når den er i
drift, legger ingen drengr inn egen dokumentlesing.

- **Filtypen kjennes på innholdet,** aldri på endelsen. Endelsen brukes
  bare til å gi en bedre grunn når fila avvises.
- **PDF leses med poppler** (`pdfinfo`, `pdftotext`, `pdftoppm`). Ingen
  PDF-bibliotek med AGPL-lisens (PyMuPDF).
- **Side for side:** en side har enten tekstlag, eller den blir et bilde
  av siden. OCR er et valg per bruk, ikke standard.
- **Frist på hver kommando,** og en grunn brukeren forstår når en fil
  avvises.
- **Originalen beholdes** ved siden av det som er laget av den.
- **Dokumentene tilhører drengen som tok dem imot,** med dens
  tilgangsstyring og backup (norm «container»). Tjenesten lagrer ingenting.

API, grenser og drift står i README-en til `leser`.
```

Tre ting i utkastet må Jørn ta stilling til:

- **OCR-punktet.** Cadifai bruker tesseract fast i dag.
- **Overgangsregelen.** `raven-project-a-kclaslibrary` og
  `raven-project-d-stackup` bruker pdfplumber, og avviker da fra normen
  fra første dag.
- **Lista over normnavn** står også i `~/.cursor/rules/raven-normer.mdc`
  og i `ravnkodr/AGENTS.md`. Begge må få det nye navnet samtidig.

## Oppdraget for chat 1

1. Les `HANDOVER.md` og denne fila.
2. Gå gjennom «Ikke besluttet» i `HANDOVER.md` med Jørn, punkt for
   punkt.
3. Skriv punktene for første utgave inn i `HANDOVER.md`, med prøven for
   hvert punkt.
4. Bygg ikke noe før Jørn har godkjent planen.

## Ikke undersøkt

- **Lisensene** til poppler og pandoc (begge GPL) og tesseract
  (Apache 2.0) for en felles tjeneste. I dag kjøres de som kommandoer,
  ikke lenket inn.
- **Hvilket Docker-nett drengene skal nå Leser på.** Norm «container»
  nevner `enhetsnett`. `web-gateway/README.md` og `kontakter` bruker
  `drengr-nett`. Begge finnes på raven.
- **Hva Cadifai trenger av svaret** for å kunne bytte ut `pdf.py` og
  `ocr.py`: `tekstlag` og `les_side` gir ord med posisjon i piksler.
- **Hvordan `regnskapssjef` og de to `raven-project`-repoene bruker
  teksten de leser.**
- **Kryptert PDF, regneark og presentasjoner.** Ravnkodr lagrer
  `.xlsx` og `.pptx` uten tekstutgave.
- **Store dokumenter.** Det største som er prøvd, er 28 sider og 5 MB.
- **Om navnet `leser` er ledig** som adresse (`leser.kode15.app`) og
  som containernavn på Ravto.
