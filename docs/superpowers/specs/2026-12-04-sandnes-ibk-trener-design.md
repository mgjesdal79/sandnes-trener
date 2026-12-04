# Sandnes IBK Trener – designdokument

> Status: **design / brainstorming** (ikke bygget ennå). Mockup finnes:
> `.superpowers/mockups/portal.html` (åpnes via lokal server, se nederst).
> Dato: 2026-12-04.

## Hva dette er

En lettvekts, **mobil-først lenkeportal** for trenere i Sandnes IBK (innebandy).
Én statisk side (HTML/CSS/JS, ingen build), hostet på GitHub Pages – samme mønster som
`dommerbetaling` og `torgunnar`. Trener velger laget sitt én gang; portalen husker valget og
viser de lenkene/infoen som gjelder det laget, pluss noen globale verktøy.

Mål: en trener skal raskt finne serieinfo, regler, treningstider, dommerrefusjon og
praktiske lenker – uten å lete på bandyforbundet.no / sandnesibk.no.

## 🔑 Stort funn (2026-12-04): åpent NIF-API med `Access-Control-Allow-Origin: *`

Kamp/tabell-widgeten på bandyforbundet.no (`nbf-nif-match-center`) henter fra et **åpent
JSON-API** hos NIF. API-et sender `access-control-allow-origin: *`, så **nettleseren på
github.io kan hente direkte** – ingen scraper, ingen CI, ingen CORS-proxy, ingen manuell
refresh-knapp. Portalen viser **live tabell og kamper** selv.

- **Host:** `https://api.app04.nbf.clh.no` (staging: `staging-api.app04.nbf.clh.no`)
- Send `User-Agent` + gjerne `Referer` (fungerte uten, men greit å ha). Svar er `application/json`.

### Verifiserte endepunkter (floorball = innebandy)
For **Gutter 13 Rogaland** er `tournamentId = 448114` (fra hash-ruta på page_id=10073).

| Hva | Endepunkt | Nøkkelfelt |
|-----|-----------|-----------|
| **Tabell** | `/api/v1/ta/TournamentStandings/?tournamentId=448114` | `position`, `orgName`, `matches`, `victories`, `draws`, `losses`, `totalGoalsFormatted`, `goalDifference`, `totalPoints` |
| **Kamper** | `/api/v1/ta/TournamentMatches/?tournamentId=448114` | `.matches[]`: `matchDate`, `matchStartTime`, `hometeamOverriddenName`/`hometeam`, `awayteamOverriddenName`/`awayteam`, `matchResult` (`{homeGoals,awayGoals,matchEndResult}` el. tom), `activityAreaName` (bane), `roundName`, `statusType` |
| Lag i turnering | `/api/v1/ta/TournamentTeams?tournamentId=448114` | `teamId`, `team`, `overriddenName`, `describingName` |
| Enkeltkamp | `/api/v1/ta/Match/?matchId=<id>` | detaljer |
| Turneringsinfo | `/api/v1/ta/Tournament/?tournamentId=<id>` | navn, sesong |

Andre endepunkter i bundlen (ikke brukt nå): `TournamentStandings/Settings/`,
`nbf/floorball/tournament/{teams,players,goalkeeper}/`, `ScheduledMatchesBySport`,
`org/ClubsBySport/`, `venues/AllVenues`.

### Slik finner man `tournamentId` for et annet lag
Gå til lagets serie på bandyforbundet.no → åpne kamp/tabell-widgeten → hash-ruta inneholder
`.../tournament/<ID>/...`. Den `<ID>` er `tournamentId` i API-et over. (Hash-ruta har også
`season/<id>` og `region/<id>` for referanse.) Dermed kan hvert lag få live tabell/kamper
bare ved å legge inn sin `tournamentId` i datastrukturen.

## Datadrevet oppsett (per lag)

Én JS-struktur `TEAMS` holder alt lag-spesifikt. For hvert lag:

- `label` – visningsnavn i velgeren (f.eks. «G13 X»)
- `niva` – nivåtekst (f.eks. «Gutter 13»)
- `taName` / `taCode` – lagets navn + kode i «Min bandy / TA», vist øverst når laget er valgt.
  **G13 X: `Sandnes G13X` · `LA110200074020`**
- `tournamentId` – for live tabell/kamper (tomt ⇒ ingen live-seksjon)
- `links[]` – ekstra lenker/infokort (kan være tom ⇒ «ingen lenker lagt inn ennå»)

Tomme lag (`links:[]`, ingen `tournamentId`) viser en vennlig «ikke fylt ut ennå»-tilstand,
så portalen kan rulles ut før alle lag er ferdige. Eksempellag i mockupen: G13 X (utfylt),
G15, Sandnes 3, 3.klasse gutt (tomme). Yngste lag kan få **minirunder**-lenke i stedet for
serie/tabell.

## Seksjoner (skjermbilde ovenfra og ned)

1. **Header** – klubblogo `sandnesbik-onblack.png` midtstilt + «TRENERPORTAL». Sticky.
2. **Lagvelger** – knapp som åpner en bottom-sheet; husker valg i `localStorage`
   (`trener-team`). Når valgt: vis `taName` · `taCode` rett under.
3. **For laget ditt** (lag-avhengig):
   - **Live tabell** (hvis `tournamentId`) – kompakt, egen rad uthevet for eget lag.
   - **Kamper** (hvis `tournamentId`) – kommende + spilte, med resultat, bane, dato/tid.
   - **Serieregler & seriesystem** – utvidbart infokort (se under).
   - Evt. ekstra `links[]` (minirunder, m.m.).
   - Tom-tilstand hvis ingenting er lagt inn.
4. **Verktøy & praktisk** (globalt): Dommerrefusjon (egen app), Treningstider
   (`sandnesibk.no/treningstider`), Spond-innmelding (sandnesibk.no), Scoreboard-video
   (KOMMER – Kleivanehallen).
5. **Dispensasjoner** (globalt): startside (`page_id=1475`), vedtak
   (`innebandyturnering.no/disp/vedtak.php`), søknadsskjema (`.../disp/index.php`).
6. **Footer** – klubb/opphav.

## Serieregler-kort (statisk innhold)

Reglene (kamplengde, antall spillere, seriesystem, sidebytte, dispensasjon) er **ikke** i
API-et – de står som redaksjonell tekst på bandyforbundet.no (page_id=7621, «Gutter 13
Rogaland»). Dette endrer seg sjelden. Valg: **hardkod teksten i en datafil** med et
«sist oppdatert»-stempel. Oppdateres manuelt ved behov (sjelden). Ingen live-scraping i
nettleser her (ville uansett blokkeres av CORS/HTML-parsing) – og ikke verdt en CI-jobb for
noe som endres 1–2 ganger i året.

## Tekniske valg

- **Stack:** én `index.html` + evt. `styles.css`/`app.js` (vanilla), GitHub Pages.
- **Repo:** `mgjesdal79/sandnes-trener` (public, ikke opprettet ennå).
- **Profil:** Sandnes IBK – gul `#F5C800`, sort `#0a0a0a`, kort `#1e1e1e`, Bebas Neue
  (overskrifter) + Barlow (brødtekst) via Google Fonts. Maks-bredde ~520px.
- **Live-data:** `fetch()` mot NIF-API direkte i nettleser (CORS `*`). Vis cachet/forrige
  ved feil, med diskré «kunne ikke oppdatere»-melding. Vurder `localStorage`-cache + tidsstempel.
- **Robusthet:** all funksjonalitet tilgjengelig før lag er valgt (globale seksjoner).

## Bevisst utelatt (YAGNI, v1)

- Scraper-script / CI / manuell refresh-knapp (API-et gjør dette unødvendig for tabell/kamper).
- Innlogging, redigering i UI, backend/database.
- Scoreboard-video (merket KOMMER).
- Toppscorer/spillerstatistikk (finnes i API, men ikke etterspurt).

## Åpne spørsmål

1. Skal live-tabell/kamper caches i `localStorage` så portalen virker offline/ved API-nedetid?
2. Hvilke lag (utover G13 X) skal med i v1, og har de `tournamentId`?
3. Eksakt URL til Spond-innmelding og scoreboard-video når de finnes.

## Kjøre mockupen

```
cd ~/dev/sandnes-trener/.superpowers/mockups
python3 -m http.server 8899 --bind 127.0.0.1
# åpne http://127.0.0.1:8899/portal.html
```
