# Mealie Cards (norsk)

[![hacs_badge](https://img.shields.io/badge/HACS-Tilpasset%20arkiv-41BDF5.svg)](https://hacs.xyz)
[![GitHub Release](https://img.shields.io/github/release/katla50/mealie-card.svg)](https://github.com/katla50/mealie-card/releases)

Norsk oversettelse av [domodom30/mealie-card](https://github.com/domodom30/mealie-card): tre egendefinerte Lovelace-kort som viser Mealie-oppskriftene, måltidsplanene og handlelistene dine i Home Assistant.

English README: [README.en.md](README.en.md)

<p align="center">
  <img src="./images/mealie-demo.gif" width="800" alt="Mealie-oppskriftskortet: filtrere oppskrifter på tag, åpne en oppskrift, justere porsjoner, krysse av ingredienser for handlelisten og gå til kokemodus">
</p>

⭐ **Bruker du kortene? En stjerne på repoet gjør dem lettere å finne for andre.**

## Kortene

Pakken inneholder **tre separate kort**:

### 🍽️ Mealie-måltidskort
Viser måltidsplanen din ordnet etter dato og måltidstype.

<img src="./images/mealie_mealplan.png" width="480" alt="Mealie-måltidskortet: periodenavigasjon og tre dager med måltidsplan med bilder, måltidstyper, vurderinger og tider">

### 📚 Mealie-oppskriftskort
Viser en søkbar liste over oppskriftene dine fra Mealie.

<img src="./images/mealie_recipes.png" alt="Mealie-oppskriftskortet: søk, kategori- og taggfiltre, rutenett med bilder, vurderinger og tider, og paginering">

### 🛒 Mealie-handlelistekort
Viser en handleliste fra Mealie der du kan krysse av, legge til og rydde opp.

<img src="./images/mealie_shopping_list.png" alt="Mealie-handlelistekortet: varer som skal krysses av, felt for å legge til vare og seksjon for fullførte varer">

## Funksjoner

- 📅 **Måltidsplan** – Se de planlagte måltidene dine
- 🗓️ **Flere dager** – Vis opptil 31 dager på rad i ett kort, stablet eller side om side
- ⏪ **Periodenavigasjon** – Bla i forrige og neste periode av måltidsplanen, og hopp tilbake til i dag
- 🕒 **Måltidstyper** – Organisering etter frokost, lunsj, middag osv.
- 📖 **Oppskriftsliste** – Bla gjennom oppskriftene dine i Mealie
- 🔍 **Søk** – Valgfritt søkefelt som filtrerer oppskriftslisten
- 🏷️ **Tagger og filtre** – Vis kategoriene og taggene til hver oppskrift, og filtrer listen ved å trykke på dem; filterbrikkene legges bak en knapp i verktøylinjen, så de aldri skyver oppskriftene ned
- 🔃 **Sortering** – Sorter oppskriftene etter navn, vurdering eller tilfeldig
- 🎲 **Overrask meg** – Åpne en tilfeldig oppskrift blant de som vises nå
- ➕ **Legg til i måltidsplanen** – Planlegg en oppskrift raskt fra ⋮-menyen
- 🍴 **Legg oppskrift til en dag** – Søk i oppskriftene fra måltidsplanen og legg én til en gitt dag, som liste eller rutenett med miniatyrbilder
- ⋮ **Handlingsmenyer** – Hver dagoverskrift (legg til oppskrift, tilfeldig måltid, legg til notat) og hver oppskrift (vis, legg i måltidsplanen, handleliste, rediger, slett) samler handlingene i en kompakt ⋮-meny
- 👆 **Trykk, langt trykk og dobbeltrykk** – Trykk på en oppskrift for å åpne den, hold inne for å legge den i måltidsplanen (oppskriftskortet) eller redigere måltidet (måltidskortet). Hver gest, også et valgfritt dobbeltrykk, kan settes i den visuelle editoren – praktisk på nettbrett
- ✏️ **Rediger måltidsplanen** – Endre dato, måltidstype, oppskrift eller notat på en eksisterende oppføring
- 🎲 **Tilfeldig måltid** – Fyll et måltid med en tilfeldig valgt oppskrift
- 📥 **Importer oppskrift** – Importer en oppskrift til Mealie fra en URL
- 🛒 **Handleliste** – Legg ingrediensene fra en oppskrift i en Mealie-handleliste, eller alle oppskriftene i den viste måltidsplanen på én gang
- ❤️ **Favoritter** – Merk oppskrifter som favoritter, og vis eventuelt bare favorittene
- 🖼️ **Bilder** – Valgfri visning av oppskriftsbilder, hentet fra Mealie eller servert av Home Assistant fra en lokal mappe
- ⭐ **Vurderinger** – Interaktive stjernevurderinger som kan endres direkte i kortene og i oppskriftsdialogen
- 🍽️ **Porsjoner** – Vis porsjoner og antall fra oppskriften
- ⏱️ **Tider** – Vis forberedelses-, tilberednings- og total tid
- 🖱️ **Oppskriftsdialog** – Klikk på en oppskrift for å åpne en detaljert dialog (ingredienser du kan krysse av og legge i handlelisten, fremgangsmåte, lenke til originalkilden)
- ✅ **Handlelistekort** – Kryss av, legg til og fjern varer i en Mealie-handleliste, og fjern de fullførte med ett trykk
- 👩‍🍳 **Kokemodus** – Følg en oppskrift steg for steg fra oppskriftsdialogen (kokkeknappen), med ingrediensene til hvert steg skalert til valgt antall porsjoner, avkryssing av ingredienser, navigasjon med sveip, timere som gjenkjennes i stegteksten eller settes manuelt – de fortsetter etter at dialogen er lukket og ringer når de er ferdige – og en skjerm som holdes våken
- 🔗 **Åpne i Mealie** – Åpne oppskrifter i Mealies webgrensesnitt, valgfritt innebygd i kortet eller i en ny fane
- 🎨 **Visuell editor** – Full konfigurasjon via Home Assistants grafiske grensesnitt
- 🌐 **Flerspråklig** – Støtte for EN/FR/FR-CA/FR-BE/DE/ES/IT/NL/NB/PL/PT/PT-BR/DA/RO/SV (15 språk), med et `language`-valg per kort for regionale varianter Home Assistant ikke tilbyr

## Installasjon

### HACS (anbefalt)

Dette er en fork, så den må legges til som **tilpasset arkiv** i HACS:

1. Åpne HACS i Home Assistant
2. Klikk **⋮** øverst til høyre → **Tilpassede arkiver**
3. Lim inn `https://github.com/katla50/mealie-card` og velg kategori **Lovelace** (dashboard)
4. Søk opp **Mealie Cards** i HACS, klikk **Last ned**
5. Last inn nettleseren på nytt (HACS registrerer dashboard-ressursen for deg)

### Manuell installasjon

1. Last ned `mealie-card.js` fra [siste utgivelse](https://github.com/katla50/mealie-card/releases) (eller bygg den selv med `npm install && npm run build`)
2. Kopier filen til `config/www/`-mappen din
3. Legg til ressursen i Home Assistant:
   - Gå til **Innstillinger** → **Dashbord** → **Ressurser**
   - Klikk **Legg til ressurs**
   - URL: `/local/mealie-card.js?v=1` (øk `v`-verdien etter hver oppdatering, så nettleseren henter den nye filen)
   - Type: **JavaScript-modul**
4. Last inn nettleseren på nytt

## Forutsetninger

- **Home Assistant 2025.1.0** eller nyere
- **Mealie-integrasjonen** satt opp i Home Assistant
- En fungerende **Mealie**-instans

> **Viktig**: Kortene krever at Mealie-integrasjonen er installert og konfigurert i Home Assistant. Bruk `config_entry_id` for å koble kortet til integrasjonen – den visuelle editoren lar deg velge den fra en liste.

## Konfigurasjon

### Visuell editor

Alle tre kortene har en **fullverdig visuell editor**. Klikk ✏️ (rediger) i Lovelace-grensesnittet for å konfigurere grafisk, uten å skrive YAML.

---

### 🍽️ Måltidskort

Viser måltidsplanen for i dag og/eller kommende dager.

#### Full konfigurasjon
```yaml
type: custom:mealie-mealplan-card
config_entry_id: <your_entry_id>
url: https://mealie.dittdomene.no
image_url: /local/mealie
recipe_view: dialog
mealie_group_slug: home
language: nb
day_offset: 0-6
days_layout: horizontal
days_columns: 2
entry_types:
  - breakfast
  - lunch
  - dinner
show_image: true
show_rating: true
show_servings: true
show_description: true
show_prep_time: true
show_perform_time: true
show_total_time: true
show_add_recipe_button: true
show_random_button: true
show_note_button: true
show_recipe_menu: true
show_view_recipe_button: true
show_shopping_list_button: true
show_edit_mealplan_button: true
show_delete_mealplan_button: true
default_shopping_list_id: <your_shopping_list_id>
recipe_tap_action: view_recipe
recipe_hold_action: edit_mealplan
recipe_double_tap_action: none
recipes_layout: horizontal
recipes_columns: 2
```

#### Valg

| Valg | Type | Påkrevd | Standard | Beskrivelse |
|------|------|---------|----------|-------------|
| `type` | string | Ja | – | `custom:mealie-mealplan-card` |
| `config_entry_id` | string | Ja | – | ID-en til Mealie-integrasjonens config entry |
| `url` | string | Nei | – | URL-en til Mealie-instansen din. Brukes til å laste oppskriftsbilder og åpne oppskrifter i Mealie. Må være tilgjengelig fra enheten som viser dashbordet – se [Oppskriftsbilder](#oppskriftsbilder) |
| `image_url` | string | Nei | – | Hvor oppskriftsbilder skal hentes fra, prøvd før `url`: en annen Mealie-URL, eller en lokal sti servert av Home Assistant, som `/local/mealie`. Mangler bildet der, faller kortet tilbake til `url` – se [Servere bilder gjennom Home Assistant](#servere-bilder-gjennom-home-assistant) |
| `recipe_view` | string | Nei | `dialog` | Hvor *vis oppskrift*-knappen åpner oppskriften: `dialog` (inne i kortet), `webview` (innebygd Mealie-side), `browser` (ny fane). Faller tilbake til `dialog` når `url` ikke er satt |
| `mealie_group_slug` | string | Nei | `home` | Gruppesegmentet i Mealies oppskriftsadresse (`/g/{gruppe}/r/{slug}`). Har bare betydning ved uautentisert tilgang |
| `language` | string | Nei | HA-språket | Språket i kortet (f.eks. `nb`, `fr-CA`). Overstyrer Home Assistants språk, nyttig for regionale varianter HA ikke tilbyr |
| `day_offset` | tall \| string | Nei | `0` | Hvilke dager som skal vises: ett enkelt avvik (`0` = i dag, `1` = i morgen, …) for én dag, eller et intervall som `0-6` (i dag og de neste seks dagene) eller `1-7` (i morgen til sju dager fram). Maks 31 dager |
| `days_to_show` | tall | Nei | – | **Utfaset**, beholdes for bakoverkompatibilitet. Antall dager fra `day_offset`; bruk heller et intervall i `day_offset`. Eksisterende konfigurasjoner virker fortsatt, og åpner du editoren skrives de om til tilsvarende intervall |
| `days_layout` | string | Nei | `vertical` | Oppsett av dagseksjonene (`vertical` = stablet, `horizontal` = side om side) |
| `days_columns` | tall | Nei | `2` | Antall dagskolonner med `days_layout: horizontal`. Faller tilbake til én kolonne når kortet er smalere enn 420 px |
| `day_header_format` | string | Nei | `long` | Format på dagoverskriftene: `long` (`søndag 13. desember`), `short` (`søndag 13. des.`) eller `weekday` (`I dag`, `I morgen`, `mandag`). Overskriften for dagen i dag viser alltid `I dag`. Praktisk i smale side-om-side-oppsett |
| `entry_types` | liste | Nei | `[]` | Måltidstyper som skal vises (`breakfast`, `lunch`, `dinner`, `side`, `dessert`, `drink`, `snack`). Tom = alle typer |
| `show_image` | boolean | Nei | `false` | Vis oppskriftsbilder. Krever `url` eller `image_url` – se [Oppskriftsbilder](#oppskriftsbilder) |
| `show_rating` | boolean | Nei | `false` | Vis stjernevurdering |
| `show_servings` | boolean | Nei | `false` | Vis porsjoner og antall; porsjonsmerket skjules når antallet allerede står i oppskriftens mengde (*8 mini-baguetter*) |
| `show_description` | boolean | Nei | `false` | Vis oppskriftsbeskrivelse |
| `show_categories` | boolean | Nei | `false` | Vis oppskriftskategorier |
| `show_tags` | boolean | Nei | `false` | Vis oppskriftstagger |
| `show_prep_time` | boolean | Nei | `true` | Vis forberedelsestid |
| `show_perform_time` | boolean | Nei | `true` | Vis tilberedningstid |
| `show_total_time` | boolean | Nei | `true` | Vis total tid |
| `timer_done_action` | handling | Nei | – | Home Assistant-handling som kjøres når en koketimer er ferdig, for eksempel en TTS-melding på en høyttaler. `{timer}`, `{label}`, `{step}` og `{recipe}` i `data` erstattes med varigheten i ord, timernavnet, stegnummeret og oppskriftsnavnet – se [Timervarsel på en høyttaler](#timervarsel-på-en-høyttaler) |
| `show_add_recipe_button` | boolean | Nei | `true` | Vis *legg til oppskrift* i ⋮-menyen for hver dag. Åpner et oppskriftssøk der du legger en oppskrift til den dagen |
| `show_random_button` | boolean | Nei | `true` | Vis *tilfeldig måltid* i ⋮-menyen for hver dag. Vises bare hvis Mealie-integrasjonen har tjenesten `set_random_mealplan` |
| `show_note_button` | boolean | Nei | `true` | Vis *legg til notat* i ⋮-menyen for hver dag |
| `show_navigation` | boolean | Nei | `false` | Vis en linje med forrige/neste-knapper for å bla i måltidsplanen i perioder på størrelse med `day_offset`, og en knapp for å komme tilbake til i dag |
| `show_plan_shopping_button` | boolean | Nei | `false` | Vis en knapp som legger alle oppskriftene i de viste dagene til en handleliste (en oppskrift som er planlagt to ganger legges til to ganger). Krever også tjenesten `add_recipe_to_shopping_list` |
| `show_recipe_menu` | boolean | Nei | `true` | Vis ⋮-menyknappen på hvert måltid. Skjul den for å bruke bare gester. Tastaturet utløser bare `recipe_tap_action`, så behold menyen hvis andre handlinger skal være tilgjengelige uten peker |
| `show_view_recipe_button` | boolean | Nei | `true` | Vis *vis oppskrift* i ⋮-menyen til hver oppskrift |
| `show_shopping_list_button` | boolean | Nei | `true` | Vis *legg til i handlelisten* i ⋮-menyen til hver oppskrift. Krever også tjenesten `add_recipe_to_shopping_list` |
| `show_edit_mealplan_button` | boolean | Nei | `true` | Vis *rediger måltidsplanen* i ⋮-menyen til hver oppskrift. Krever også tjenesten `update_mealplan` |
| `show_delete_mealplan_button` | boolean | Nei | `true` | Vis *fjern fra planen* i ⋮-menyen til hver oppskrift. Krever også tjenesten `delete_mealplan` |
| `default_shopping_list_id` | string | Nei | `""` | Handlelisten som er forhåndsvalgt når en oppskrift legges til en handleliste |
| `recipe_tap_action` | string | Nei | `view_recipe` | Handling når du trykker på et måltid: `view_recipe` (følger `recipe_view`), `add_to_shopping_list`, `edit_mealplan`, `delete_mealplan` (ber om bekreftelse) eller `none`. Uavhengig av `show_recipe_menu` og `show_*_button`, som bare styrer ⋮-menyen. Utløses også med Enter eller Mellomrom på et fokusert måltid |
| `recipe_hold_action` | string | Nei | `edit_mealplan` | Handling ved langt trykk på et måltid (500 ms): samme verdier som `recipe_tap_action`. Notater uten oppskrift støtter bare `edit_mealplan` og `delete_mealplan` |
| `recipe_double_tap_action` | string | Nei | `none` | Handling ved dobbeltrykk på et måltid: samme verdier som `recipe_tap_action`. Når den er satt, venter et enkelt trykk 250 ms for å skille det fra et dobbeltrykk |
| `recipes_layout` | string | Nei | `vertical` | Oppsett av oppskriftene innenfor hver dag (`vertical` eller `horizontal`) |
| `recipes_columns` | tall | Nei | `2` | Antall oppskriftskolonner med `recipes_layout: horizontal`. Faller tilbake til én kolonne når dagseksjonen er smalere enn 380 px |

---

### 📚 Oppskriftskort

Viser en søkbar liste over oppskriftene dine i Mealie.

#### Full konfigurasjon
```yaml
type: custom:mealie-recipe-card
config_entry_id: <your_entry_id>
url: https://mealie.dittdomene.no
image_url: /local/mealie
recipe_view: dialog
mealie_group_slug: home
language: nb
result_limit: 10
page_size: 0
show_search: true
show_favorites_only: false
show_favorite: true
show_import_button: true
show_recipe_menu: true
show_view_recipe_button: true
show_add_to_mealplan_button: true
show_shopping_list_button: true
default_shopping_list_id: <your_shopping_list_id>
recipe_tap_action: view_recipe
recipe_hold_action: add_to_mealplan
recipe_double_tap_action: none
show_image: true
show_rating: true
show_servings: true
show_description: true
show_prep_time: true
show_perform_time: true
show_total_time: true
```

#### Valg

| Valg | Type | Påkrevd | Standard | Beskrivelse |
|------|------|---------|----------|-------------|
| `type` | string | Ja | – | `custom:mealie-recipe-card` |
| `config_entry_id` | string | Ja | – | ID-en til Mealie-integrasjonens config entry |
| `url` | string | Nei | – | URL-en til Mealie-instansen din. Brukes til å laste oppskriftsbilder og åpne oppskrifter i Mealie. Må være tilgjengelig fra enheten som viser dashbordet – se [Oppskriftsbilder](#oppskriftsbilder) |
| `image_url` | string | Nei | – | Hvor oppskriftsbilder skal hentes fra, prøvd før `url`: en annen Mealie-URL, eller en lokal sti servert av Home Assistant, som `/local/mealie`. Mangler bildet der, faller kortet tilbake til `url` – se [Servere bilder gjennom Home Assistant](#servere-bilder-gjennom-home-assistant) |
| `recipe_view` | string | Nei | `dialog` | Hvor *vis oppskrift*-knappen åpner oppskriften: `dialog` (inne i kortet), `webview` (innebygd Mealie-side), `browser` (ny fane). Faller tilbake til `dialog` når `url` ikke er satt |
| `mealie_group_slug` | string | Nei | `home` | Gruppesegmentet i Mealies oppskriftsadresse (`/g/{gruppe}/r/{slug}`). Har bare betydning ved uautentisert tilgang |
| `language` | string | Nei | HA-språket | Språket i kortet (f.eks. `nb`, `fr-CA`). Overstyrer Home Assistants språk, nyttig for regionale varianter HA ikke tilbyr |
| `result_limit` | tall | Nei | `9999` | Maks antall oppskrifter som vises. Standard viser alle oppskrifter; den visuelle editoren godtar 1–100. Ignoreres når `page_size` er satt |
| `page_size` | tall | Nei | `0` | Oppskrifter per side. Når den er satt, laster kortet alle oppskrifter og viser dem side for side med forrige/neste-knapper; søk, filtre, sortering og *overrask meg* gjelder da alle oppskriftene. `0` slår av paginering (editoren godtar 0–100) |
| `show_search` | boolean | Nei | `false` | Vis søkefeltet som filtrerer oppskriftene |
| `show_favorites_only` | boolean | Nei | `false` | Vis bare oppskrifter som er merket som favoritter i Mealie |
| `show_favorite` | boolean | Nei | `false` | Vis favorittknappen (hjertet) på oppskriftskortene |
| `show_import_button` | boolean | Nei | `false` | Vis knappen for å importere en oppskrift fra en URL |
| `show_category_filters` | boolean | Nei | `false` | Vis kategoriene til de lastede oppskriftene som brikker; ved trykk beholdes bare oppskrifter som har alle de valgte. Brikkene ligger bak en filterknapp i verktøylinjen (et merke viser hvor mange som er aktive); når de er sammenslått, er bare de valgte brikkene synlige sammen med lenken *Nullstill filtre* |
| `show_tag_filters` | boolean | Nei | `false` | Vis taggene til de lastede oppskriftene som brikker; kan kombineres med `show_category_filters` |
| `sort_by` | string | Nei | `none` | Rekkefølgen på oppskriftene: `none` (rekkefølgen fra Mealie), `name`, `rating` (beste først) eller `random` (stokkes én gang per innlasting) |
| `show_surprise_button` | boolean | Nei | `false` | Vis en terningknapp som åpner en tilfeldig oppskrift blant de som vises nå |
| `show_recipe_menu` | boolean | Nei | `true` | Vis ⋮-menyknappen på hver oppskrift. Skjul den for å bruke bare gester. Tastaturet utløser bare `recipe_tap_action`, så behold menyen hvis andre handlinger skal være tilgjengelige uten peker |
| `show_view_recipe_button` | boolean | Nei | `true` | Vis *vis oppskrift* i ⋮-menyen til hver oppskrift |
| `show_add_to_mealplan_button` | boolean | Nei | `true` | Vis *legg til i måltidsplanen* i ⋮-menyen til hver oppskrift |
| `show_shopping_list_button` | boolean | Nei | `true` | Vis *legg til i handlelisten* i ⋮-menyen til hver oppskrift. Krever også tjenesten `add_recipe_to_shopping_list` |
| `default_shopping_list_id` | string | Nei | `""` | Handlelisten som er forhåndsvalgt når en oppskrift legges til en handleliste |
| `recipe_tap_action` | string | Nei | `view_recipe` | Handling når du trykker på en oppskrift: `view_recipe` (følger `recipe_view`), `add_to_mealplan`, `add_to_shopping_list` eller `none`. Uavhengig av `show_recipe_menu` og `show_*_button`, som bare styrer ⋮-menyen. Utløses også med Enter eller Mellomrom på en fokusert oppskrift |
| `recipe_hold_action` | string | Nei | `add_to_mealplan` | Handling ved langt trykk på en oppskrift (500 ms): samme verdier som `recipe_tap_action` |
| `recipe_double_tap_action` | string | Nei | `none` | Handling ved dobbeltrykk på en oppskrift: samme verdier som `recipe_tap_action`. Når den er satt, venter et enkelt trykk 250 ms for å skille det fra et dobbeltrykk |
| `show_image` | boolean | Nei | `false` | Vis oppskriftsbilder. Krever `url` eller `image_url` – se [Oppskriftsbilder](#oppskriftsbilder) |
| `show_rating` | boolean | Nei | `false` | Vis stjernevurdering |
| `show_servings` | boolean | Nei | `false` | Vis porsjoner og antall; porsjonsmerket skjules når antallet allerede står i oppskriftens mengde (*8 mini-baguetter*) |
| `show_description` | boolean | Nei | `false` | Vis oppskriftsbeskrivelse |
| `show_categories` | boolean | Nei | `false` | Vis oppskriftskategorier |
| `show_tags` | boolean | Nei | `false` | Vis oppskriftstagger |
| `show_prep_time` | boolean | Nei | `true` | Vis forberedelsestid |
| `show_perform_time` | boolean | Nei | `true` | Vis tilberedningstid |
| `show_total_time` | boolean | Nei | `true` | Vis total tid |
| `timer_done_action` | handling | Nei | – | Home Assistant-handling som kjøres når en koketimer er ferdig, for eksempel en TTS-melding på en høyttaler. `{timer}`, `{label}`, `{step}` og `{recipe}` i `data` erstattes med varigheten i ord, timernavnet, stegnummeret og oppskriftsnavnet – se [Timervarsel på en høyttaler](#timervarsel-på-en-høyttaler) |

---

### 🛒 Handlelistekort

Viser varene i en Mealie-handleliste. Kortet bruker `todo`-entitetene som Mealie-integrasjonen lager, og trenger ingen ekstra komponent.

#### Full konfigurasjon
```yaml
type: custom:mealie-shopping-list-card
config_entry_id: <your_entry_id>
entity: todo.mealie_groceries
title: Handleliste
language: nb
show_add_item: true
show_completed: true
```

#### Valg

| Valg | Type | Påkrevd | Standard | Beskrivelse |
|------|------|---------|----------|-------------|
| `type` | string | Ja | – | `custom:mealie-shopping-list-card` |
| `config_entry_id` | string | Nei | – | ID-en til Mealie-integrasjonens config entry. Begrenser standardlisten til den instansen når `entity` ikke er satt |
| `entity` | string | Nei | Første Mealie-`todo`-entitet | Mealie-handlelisten (`todo.*`-entitet) som skal vises |
| `title` | string | Nei | Listens navn | Tittelen øverst i kortet |
| `language` | string | Nei | HA-språket | Språket i kortet (f.eks. `nb`, `fr-CA`) |
| `show_add_item` | boolean | Nei | `true` | Vis feltet for å legge til en vare |
| `show_completed` | boolean | Nei | `true` | Vis fullførte varer i en sammenleggbar seksjon, med en knapp for å fjerne dem |

Endringer gjort i kortet sendes med en gang, og listen oppdateres når en oppskrift legges til fra de andre kortene. Endringer gjort direkte i Mealie dukker opp ved integrasjonens poll-intervall (omtrent 5 minutter).

---

### Åpne oppskrifter i Mealie

Sett `recipe_view` til `webview` for å vise Mealie-siden inne i kortets dialog, eller til `browser`
for å åpne den i en ny fane. Begge krever at `url` peker på Mealie-instansen din; uten den
fortsetter knappen å åpne den innebygde dialogen.

Kortet kan ikke gjenbruke integrasjonens API-token – det ligger på serversiden og eksponeres aldri
for frontend. Den innebygde visningen bruker nettleserens egen Mealie-økt i stedet: er du allerede
innlogget, vises oppskriften; ellers dukker Mealies innloggingsside opp i rammen, og du logger inn
én gang.

For at den økt-informasjonskapselen skal nå en innebygd ramme, **må både Mealie og Home Assistant
serveres over HTTPS** – Mealie setter `SameSite=None`, som nettlesere bare godtar på sikre opprinnelser,
og Home Assistant nekter å bygge inn en `http://`-side i et `https://`-dashbord. Blir den innebygde
visningen blank, bruk *Åpne i Mealie*-knappen i dialogens topptekst, eller bytt kortet til `browser`.

`mealie_group_slug` fyller ut stien `/g/{gruppe}/r/{slug}`. Mealie ser bort fra den når du er
innlogget og oppskriften tilhører din egen gruppe, så standardverdien `home` passer for de fleste.

---

### Oppskriftsbilder

Mealie-integrasjonen returnerer bare en bildemal (f.eks. `image: euV9`), ikke selve bildet. Kortet bygger bildeadressen fra `image_url` og `url`, og **nettleseren eller Companion-appen laster bildet direkte** fra den adressen.

```yaml
url: https://mealie.dittdomene.no
```

Det betyr:

- `url` eller `image_url` kreves for å vise bilder. Den visuelle editoren slår på `show_image` så snart du har lagt inn en gyldig verdi.
- Med bare `url` lastes bildene fra Mealie, så Mealie må være tilgjengelig fra alle enheter som viser dashbordet. En lokal adresse som `http://mynas.local:9925` virker bare på hjemmenettet: utenfor hjemmet lastes oppskriftene, men ikke bildene.
- Serveres Home Assistant over `https`, bruk en `https`-Mealie-URL også – nettlesere blokkerer `http`-bilder på `https`-sider.

For å se bilder eksternt kan du eksponere Mealie via en reversproxy med offentlig `https`-adresse, nå hjemmenettet gjennom VPN (WireGuard, Tailscale …), eller la Home Assistant servere bildene som beskrevet nedenfor.

Når integrasjonen returnerer et tomt `image`-felt for en oppskrift som faktisk har bilde i Mealie, bygger kortet bildeadressen på nytt fra oppskriftens identifikator. Oppskrifter som virkelig ikke har bilde, viser ganske enkelt ikke noe bilde.

#### Bildehøyde i oppskriftsdialogen

I oppskrifts- og måltidsdialogene vises hele bildet uten beskjæring, sentrert og begrenset til en høyde som tilpasser seg skjermen (mellom 160 og 320 px). Vil du sette din egen maksimale høyde, definer variabelen `--mealie-dialog-image-height` i temaet ditt:

```yaml
my-theme:
  mealie-dialog-image-height: 200px
```

#### Servere bilder gjennom Home Assistant

Hvis Mealie må bli på hjemmenettet mens Home Assistant er tilgjengelig eksternt, kan Home Assistant servere bildene gjennom `/local/`-stien sin:

1. Gjør Mealies `data/recipes`-mappe tilgjengelig skrivebeskyttet inne i Home Assistants `/config/www`-mappe, for eksempel som `/config/www/mealie` (bind mount, nettverksdeling eller synkronisering).
2. Sett `image_url` til den tilsvarende `/local/`-stien. Behold `url` for å åpne oppskrifter i Mealie og som reserve:

   ```yaml
   url: http://mynas.local:9925
   image_url: /local/mealie
   ```

3. Hvis `/config/www` ikke fantes da Home Assistant startet, start Home Assistant på nytt slik at `/local/` serveres.

Kortet forventer Mealies eget filoppsett, én mappe per oppskriftsidentifikator:

```text
/config/www/mealie/
└── 99d427a7-8388-43b5-a8a6-f740d0c09f02/
    └── images/
        ├── original.webp
        ├── min-original.webp
        └── tiny-original.webp
```

Mealie lager disse tre filene for hvert oppskriftsbilde; filer med andre navn eller formater (som `original.png`) ignoreres. Mangler et bilde i den lokale mappen, faller kortet tilbake til `url`.

> **Merk**: filer under `/local/` serveres av Home Assistant uten autentisering, akkurat som Mealies eget bildeendepunkt.

### Språk

Kortene følger Home Assistants språk. Sett `language` for å bruke et annet språk på ett enkelt kort, for eksempel `nb` (norsk bokmål) eller en regional variant Home Assistant ikke tilbyr:

```yaml
language: nb
```

| Språk | Frokost | Lunsj | Middag |
|-------|---------|-------|--------|
| `nb` | Frokost | Lunsj | Middag |
| `fr` | Petit-déjeuner | Déjeuner | Dîner |
| `fr-CA` | Déjeuner | Dîner | Souper |

Oversettelser slås opp for det eksakte språket, deretter grunnspråket, og til slutt engelsk (`nb-NO` → `nb` → `en`, `fr-CA` → `fr` → `en`).

### Kokemodus

Åpne en oppskrift i dialogvisningen og trykk kokkeknappen for å gå til kokemodus. Den viser ett steg om gangen; bruk *Forrige*/*Neste*-knappene eller piltastene venstre og høyre for å bla i stegene.

På berøringsskjermer blar du med et sveip til venstre eller høyre.

- **Porsjoner** – Porsjonsvelgeren er fortsatt tilgjengelig over stegene, så mengdene kan justeres mens du lager mat.
- **Ingredienser per steg** – Når Mealie-oppskriften kobler ingredienser til et steg, listes de under steget og skaleres til porsjonene som er valgt i dialogen.
- **Ingredienssjekkliste** – I kokemodus kan ingrediensene krysses av etter hvert som de brukes; *Alle ingredienser* åpner hele listen. Sjekklisten beholdes så lenge dialogen står på samme oppskrift.
- **Ingredienser til handlelisten** – I oppskriftsvisningen krysser du av de ingrediensene du mangler og trykker *Legg N ingredienser i listen*: de legges i Mealie-handlelisten med mengder skalert til valgt antall porsjoner. Listen i `default_shopping_list_id` brukes når den finnes; ellers vises en listvelger når det er flere lister. Dette bruker Mealies todo-entiteter, så det virker uten tjenesten `add_recipe_to_shopping_list`.
- **Timere** – Varigheter som finnes i stegteksten (for eksempel *10–12 minutter* eller *1 t 30 min*) vises som knapper som starter en timer. Andre varigheter kan legges til med *Timer*-knappen. En kort alarm, et varsel og en vibrasjon (på enheter som støtter det) markerer at en timer er ferdig. Timerne kjører i nettleseren: de fortsetter når dialogen lukkes og vises da øverst i kortet, men stopper hvis siden lastes på nytt.
- **Timervarsel på en høyttaler** – Med `timer_done_action` kan Home Assistant også annonsere at en timer er ferdig, se nedenfor.
- **Skjermen holdes våken** – Skjermen går ikke i dvale mens kokemodus er åpen. Dette bruker nettleserens Screen Wake Lock-API, som bare er tilgjengelig når Home Assistant serveres over HTTPS.

#### Timervarsel på en høyttaler

Alarmen til en timer spilles av på enheten som viser kortet, og den er ofte lav på et veggpanel. `timer_done_action` kjører en Home Assistant-handling når en timer er ferdig, i tillegg til den lokale alarmen. Den settes i *Timere*-panelet i den visuelle editoren, eller i YAML. I alle tekster i `data` erstattes `{timer}` med varigheten i ord, på kortets språk (*5 sekunder*, *1 time 30 minutter*), så høyttaleren leser det riktig, `{label}` med navnet som vises på kortet (*0:05*, *10–12 minutter*), `{step}` med nummeret på steget timeren ble startet fra, og `{recipe}` med oppskriftsnavnet.

```yaml
timer_done_action:
  action: perform-action
  perform_action: tts.speak
  target:
    entity_id: tts.piper
  data:
    media_player_entity_id: media_player.kjokken
    message: "{recipe}, steg {step}: timeren {timer} er ferdig"
```

Alle handlinger virker, for eksempel `media_player.play_media` med en lydfil eller `notify.mobile_app_<telefon>`. Timeren kjører i nettleseren, så siden som viser kortet, må være åpen til timeren er ferdig.

### Ikke tilgjengelig ennå

Noen funksjoner krever data eller handlinger som Mealie-integrasjonen for Home Assistant ikke tilbyr ennå, så kortene kan ikke tilby dem: næringsinnhold, kokebøker, merke en oppskrift som tilberedt, åpne en oppskrift med stemmen og AI-assistert import.

### Få hjelp

Støter du på problemer:

- 🐛 [Rapporter en feil](https://github.com/katla50/mealie-card/issues/new?labels=bug)
- 💡 [Foreslå en funksjon](https://github.com/katla50/mealie-card/issues/new?labels=enhancement)

Oppstrømsprosjektet er [domodom30/mealie-card](https://github.com/domodom30/mealie-card) – feil som også gjelder originalen, kan rapporteres der.

## ☕ Støtte

Mealie Cards er gratis og utvikles av [domodom30](https://github.com/domodom30) på fritiden. Setter du pris på kortene, er en donasjon til oppstrømsutvikleren alltid hyggelig – den hjelper med vedlikehold og nye funksjoner.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/A1V11ZZTPI)

En stjerne på repoet eller en feilrapport hjelper også mye. Takk! 🙏
