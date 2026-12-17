# Rapport — norsk mealie-card i Home Assistant

Sist oppdatert: 17. desember 2026.

## 1. Sikkerhetskonklusjon

Full gjennomgang av oppstrømskoden er gjort før noe ble installert, se [SECURITY_REVIEW.md](SECURITY_REVIEW.md).

**Kort konklusjon: trygg å bruke.** Ingen `eval`/`new Function`, ingen kodede strenger som eksekveres, ingen egne nettverkskall — kortet går kun via Home Assistants autentiserte API-lag (`hass.callWS`/`hass.callApi`/`hass.callService`) mot din egen Mealie-instans. Eneste eksterne kontakt er et donasjonsbilde (ko-fi) i konfigurasjons-editoren. `npm audit` etter oppdatert lockfile: 0 sårbarheter.

## 2. Fork og branch

- Fork: <https://github.com/katla50/mealie-card>
- Branch med alle endringene: **`norsk`** (`git push -u origin norsk` er gjort, ingen PR mot oppstrøm)
- Oppstrøm beholdes som fjernarkiv `upstream` (<https://github.com/domodom30/mealie-card>) for fremtidig synkronisering; `origin` er forken og er det eneste som pushes til.

Commit-serien på `norsk` (én sak per commit, norsk):

| Commit | Innhold |
|---|---|
| `i18n: legg til norsk bokmål som kortets språk` | ny `src/translations/nb.json` + registrering i `src/utils/translate.ts` |
| `kortvelger: norske kortnavn og lenke til forken` | `src/index.ts` |
| `dokumentasjon: norsk README, engelsk original bevart som README.en.md` | `readme.md` (norsk), `README.en.md` (uendret engelsk original) |
| `metadata: norsk navn og beskrivelse for HACS og npm` | `hacs.json`, `package.json` |
| `bygg: ny dist med norsk støtte` | `dist/mealie-card.js` |
| `dokumentasjon: sikkerhetsgjennomgang av oppstrømskoden` | `SECURITY_REVIEW.md` |

## 3. Hva er oversatt

- **Alle 201 tekstnøkler** i `en.json` har norsk motpart i `src/translations/nb.json` (kontrollert med nøkkel- og plassholder-sammenligning: 201/201, ingen avvik i `{timer}`/`{label}`/`{step}`/`{recipe}`/`{count}`).
- Norsk ble lagt inn i prosjektets eksisterende oppslagsmønster (JSON-filer per språk + `localizeForLang`), ikke hardkodet i komponentene.
- `nb` er registrert som eget språk; `no` og `nb-NO` mapper til `nb`, med engelsk som reserve (`nb-NO` → `nb` → `en`). Home Assistant rapporterer norsk som `nb`, så kortet blir automatisk norsk uten konfigurasjon.
- Datoer bruker `Intl` med språkkoden, så ukedager/måneder blir norske («søndag 13. des.»).
- Kortvelgeren i Lovelace viser nå «Mealie-måltidsplan», «Mealie-oppskrifter» og «Mealie-handleliste» med norsk beskrivelse.
- `readme.md` er skrevet på norsk (installasjon, alle valg, kokemodus, bilder, timervarsel), og `hacs.json`/`package.json` har norsk navn/beskrivelse.

Bevisst beholdt på engelsk:

- **Konfigurasjonsnøkler og verdier** (`show_image`, `day_offset`, `entry_types: breakfast` …) og alle YAML-eksempler — de er API-et, ikke tekst.
- **LICENSE** (skal ikke oversettes) og **README.en.md** (original engelsk dokumentasjon).
- Egennavn og tekniske begreper: Mealie, Home Assistant, HACS, Lovelace, TTS, YAML, ⋮-meny.
- Feilsøkings-/kodekommentarer i kildekoden er beholdt på engelsk; bare brukervendt tekst er oversatt.

## 4. Installasjonsstatus i Home Assistant

Fullført, manuell installasjonsvei (HACS er **ikke** installert på denne HA-installasjonen — `www/community`-kortene er lagt inn manuelt, og HACS-integrasjonen finnes ikke i `config_entries`):

1. `dist/mealie-card.js` (297 438 byte, bygget med `npm run build`) er kopiert til **`/config/www/community/mealie-card-no/mealie-card.js`** på HA-boksen (192.168.1.9) og `chmod 644`. Sjekksum på HA og lokalt er identisk (`md5 1d641e12b17f3d2f94bd87352636405f`).
2. Ressursen er registrert via WebSocket (`lovelace/resources/create`):
   - URL: `/local/community/mealie-card-no/mealie-card.js?v=4.5.0`
   - Type: `module`, id `d1536f2ceba940dba56ac4ef966b03ca`
3. Verifisert:
   - `GET https://…ui.nabu.casa/local/community/mealie-card-no/mealie-card.js?v=4.5.0` → **HTTP 200**, 297 438 byte, `text/javascript`, og filen inneholder de norske strengene (`Mealie-måltidsplan`, `Tilfeldig måltid`, `Handleliste`).
   - `lovelace/resources` lister nå 6 ressurser, med mealie-card-no som den siste.
4. Mealie-integrasjonen i HA er `loaded` (entry `01MA20HFT4DSSFAX99GJVQMJRR`, vert `http://192.168.1.27:9925`), og `todo.mealie_handle` finnes for handlelistekortet.
5. **Testdashboard** er laget (skjult fra sidepanelet): åpne **`/maltid-test/test`** i HA. Det inneholder de tre kortene med `language: nb` og fungerer som utgangspunkt du kan kopiere inn i ditt eget dashbord.

Det jeg **ikke** kunne verifisere selv: selve tegningen av kortet i nettleseren. HA-innlogging krever passord, og Langvarig token kan ikke logge inn i frontend, så jeg har verifisert at filen serveres, at ressursen er registrert, at Mealie-integrasjonen svarer og at bygget inneholder de norske strengene — men ikke tatt en skjermdump av kortet. Åpne `/maltid-test/test` én gang og si fra hvis noe ser rart ut.

### Gjenstående manuelle steg (valgfritt)

- **Vil du bruke HACS i stedet:** installer HACS, legg til `https://github.com/katla50/mealie-card` som *tilpasset arkiv* av typen *Lovelace*, og fjern den manuelle ressursen `/local/community/mealie-card-no/…` for å unngå at kortet lastes to ganger. Kortet definerer elementene sine med `customElements.get`-vakt, så dobbel innlasting feiler ikke, men den første ressursen som lastes vinner.
- **Bilder utenfor hjemmenettet:** `url` peker på `http://192.168.1.27:9925`, som bare virker på LAN. Vil du ha bilder eksternt, bruk `image_url: /local/mealie` med Mealies `data/recipes` montert i `/config/www/mealie` (se README, «Servere bilder gjennom Home Assistant»).
- **Oppdateringer:** ved nytt bygg, kopier ny `dist/mealie-card.js` til samme sti og øk `?v=`-verdien i ressursen, ellers kan nettleseren bruke cachet fil.

## 5. Neste synkronisering med oppstrøm

```sh
cd ~/Code/mealie-card
git fetch upstream && git checkout norsk && git merge upstream/main   # løs konflikter i src/translations og index.ts
npm install && npm run build && git push origin norsk
```

Nye tekstnøkler oppstrøm må legges til i `src/translations/nb.json` — sammenlign nøkkelmengden i `en.json` og `nb.json` (begge skal ha samme antall, i dag 201).
