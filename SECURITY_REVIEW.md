# Sikkerhetsrapport — mealie-card (domodom30/mealie-card)

Gjennomført: 2026-12-17, av kodeagent for Kjetil. Kilde: klon av `main` (versjon 4.5.0) fra https://github.com/domodom30/mealie-card.

## Metode

- Manuell gjennomgang av **alle** filer: `src/**/*.ts`, `rollup.config.js`, `eslint.config.js`, `package.json`, alle 5 CI-workflows (`.github/workflows/`), `hacs.json`.
- Søk etter: `eval`, `new Function`, `Function()`, `atob`/`btoa`/hex-dekoding, nettverkskall (`fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`), absulpe URL-er, postinstall-hooks, localStorage-bruk.
- Sammenlignet den committede `dist/mealie-card.js` mot kilde-URL-ene.
- `npm install` + `npm audit` mot dependency-treet.

## Funn

| Område | Funner | Vurdering |
|---|---|---|
| eval / new Function / dynamisk kode | Ingen | OK |
| base64/hex-dekoding og eksekvering | Ingen | OK |
| Nettverkskall fra kortkoden | Kortet bruker kun Home Assistant internals (`hass.callWS`, `hass.callApi`, `hass.callService`). Ingen egen `fetch`/`XMLHttpRequest`/`WebSocket` — all API-trafikk går via HA sin autentiserte proxy til Mealie-instantien. | OK |
| Eksterne URL-er i kilen | Kun: ko-fi.com/donasjonsknapp i editor (`card-editor-core.ts:11,123`), github.com-lenke til dokumentasjon (`index.ts`), w3.org SVG-navnerom. Ingen datatransfer til tredjepart. | OK (ko-fi-bildet er et rent UI-bilde) |
| postinstall/preinstall-hooks i package.json | Ingen | OK |
| Lagring av tokens/creds | Kun `localStorage` for lagring av brukermaning (grid/liste-visning i `recipe-picker.ts`). Ingen tokens lagret eller sendt utenfor HA. | OK |
| CI-workflows | `validate.yml` (typecheck/lint/bygg), `hacs.yml` (HACS-validering), `pr-label.yml` (labeler), `stale.yml` (issue-rydding), `release.yml` (bygg + tag + GitHub Release med `dist/mealie-card.js`). Gjør ingenting utover bygge/utgi. `pr-label.yml` bruker `pull_request_target`, men med `permissions: contents: read` og kun labeler-aksjon — standard og ufarlig mønster. | OK |
| npm audit (etter `npm audit fix`) | Opprinnelig 12 sårbarheter i **dev-dependencies** (bl.a. critical `cross-spawn`, moderate `minimatch`, `terser`, `serialize-javascript` via eslint/typescript-eslint/terser). Alle er byggetidsverktøy, ikke runtime i kortet. Etter `npm audit fix`: **0 sårbarheter** (oppdatert lockfile følger med i forken). | OK etter opprydding |
| committet `dist/` | Inneholder ingen eval/atob/XMLHttpRequest; URL-ene samsvarer med kilden. | OK |

## Konklusjon

**Trygg å bruke.** Koden inneholder ingen skadelig eller mistenkelig logikk: all nettverksdata flyter kun gjennom Home Assistant sin autentiseringsproxy mot din egen Mealie-instantias, det finnes ingen obfuskert eller eksekverbar-innkodet kode, og de kjente sårbarhetene i dependency-treet (kun dev-verktøy) er fikset. Eneste eksterne kontakt er en donorbilde-URL (ko-fi) i konfigurasjons-editoren, som kan fjernes helt om ønskelig.
