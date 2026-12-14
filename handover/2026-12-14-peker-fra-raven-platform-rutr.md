# Peker fra raven-platform til leser (14.12.2026): nettet er avklart

`HANDOVER.md` (punktet «Nettet») viser til at norm «container» kalte
`enhetsnett` drengenes felles møteplass. Det er endret 13.12.2026 med
norm «rutr» (`raven-platform/README.md`):

- Drenger kaller hverandre via `rutr-gateway` på
  `http://<drengr>.rutr.kode15.app` (Øst-Vest), ikke på `enhetsnett` og
  ikke på containernavn.
- `enhetsnett` eies av `apparatr` og er bare veien til fysiske enheter.
- `drengr-nett` er en intern detalj i `rutr-gateway`
  (`rutr-gateway/README.md`, «Slik når rutr-gateway drengene»). Leser
  kobler seg på det slik at gatewayen når den, og blir nådd av andre som
  `http://leser.rutr.kode15.app` når rutr-inngangen er bygget.
