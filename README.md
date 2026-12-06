# Sandnes IBK – Trenerportal

Lettvekts, mobil-først lenkeportal for trenere i Sandnes IBK (innebandy).
Én statisk side, ingen build. Hostes på GitHub Pages.

**Live:** https://mgjesdal79.github.io/sandnes-trener/

## Hva den gjør
- Velg lag (huskes i `localStorage`).
- For valgt lag: **live tabell og kamper** hentet direkte fra NIF-API-et
  (`api.app04.nbf.clh.no`, `Access-Control-Allow-Origin: *`), serieregler, og lagets lenker.
- Globale seksjoner: Dommerbetaling (vår app), treningstider, Spond, dispensasjoner.

## Legge til / endre lag
Rediger `TEAMS`-objektet i `index.html`:
- `tournamentId` – finnes i kamp/tabell-widgetens hash-rute på bandyforbundet.no
  (`.../tournament/<ID>/...`). Styrer live tabell + kamper.
- `ownOrg` – lagets `orgName` i tabellen, for å utheve egen rad.
- `taName` / `taCode` – lagets navn/kode i Min bandy / TA (vises øverst).
- `links[]` – ekstra lenker/infokort. Tomt = «ikke lagt inn ennå».
- `noTable:true` – skjul tabellen (f.eks. barneidrett som ikke rangeres).
- `noResults:true` – kretsen publiserer ikke resultater (G11 o.l.); kampene grupperes
  på dato i «Kommer»/«Spilt» i stedet for på resultat, og ingen sluttresultat vises.

Full dokumentasjon av API og design: `docs/superpowers/specs/2026-12-04-sandnes-ibk-trener-design.md`.
