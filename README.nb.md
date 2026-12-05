# MotoGP Sensor for Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · **Norsk** · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## Hjemmet ditt i takt med MotoGP

**`MotoGP Sensor`** er en tilpasset integrasjon for [Home Assistant](https://www.home-assistant.io/) som bringer MotoGP-sesongen inn i smarthjemmet ditt: kalender og økttider, mesterskapsstillinger, løps- og sprintresultater, live timing og været på banen.

> Prosjektet er inspirert av den utmerkede integrasjonen [F1 Sensor](https://github.com/Nicxe/f1_sensor) av [@Nicxe](https://github.com/Nicxe).

> [!IMPORTANT]
> Versjon 2 er skrevet om og inneholder inkompatible endringer. Les [endringsloggen](CHANGELOG.md) før du oppgraderer fra 1.x.

---

## Funksjoner

### 📅 Sesong

| Entitet | Tilstand | Viktigste attributter |
|---------|----------|-----------------------|
| Neste løp | Navnet på pågående eller neste GP | `round`, bane, land, datoer, `<session>_start` for `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Neste økt | Starttid for neste økt (tidsstempel) | `session`, `event`, `round` |
| Nåværende sesong | Sesongens år | `total_events` |
| Sesongkalender | Kalender med alle GP-er (hele dagen) og øktene i neste GP | |
| Løpsuke (binær) | På fra valgt dag til slutten av løpsdagen (minst 3 timer etter start) | `window_start`, `window_end` |

Tester (før og under sesongen) ignoreres, og rundene følger kalenderens rekkefølge.

### 🏆 Mesterskap og resultater

| Entitet | Tilstand | Viktigste attributter |
|---------|----------|-----------------------|
| Førerstilling | Mesterskapsleder | `standings` (poeng, seire og pallplasser i løp og sprint) |
| Lagstilling | Ledende lag | `standings` |
| Konstruktørstilling | Ledende merke | `standings` |
| Siste løpsresultater | Navnet på GP-et | `winner`, `results` (plassering, tid, avstand, poeng, status) |
| Siste sprintresultater | Navnet på GP-et | som over |

Pulselive publiserer bare førermesterskapet: lag- og konstruktørstillingen beregnes fra alle løps- og sprintresultater i sesongen (lag: alle poengene til lagets førere; konstruktør: best plasserte fører for hvert merke per løp). Halve poeng beholdes.

### 📡 Live timing

| Entitet | Tilstand |
|---------|----------|
| Øktstatus | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (oversatt) |
| Nåværende økt | Øktkode (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Løpsrunde | Nåværende runde (attributtet `total_laps`) |
| Gjenstående økttid | Slik den publiseres av live timing |
| Førerliste | Antall førere (attributtet `riders`) |
| Førerposisjoner | Antall førere (`positions`: hele tavlen med avstander og siste runde) |
| Topp tre / Leder | Lederens navn |
| Raskeste runde | Raskeste *siste* runde (tilnærming: strømmen har ingen beste økttid) |
| Depotstopp | Førere som er i depotgaten nå (utgåtte førere unntatt) |
| Live timing tilkoblet (binær, diagnostikk) | Om strømmen svarer |

Live timing hentes hvert **10. sekund** mens en økt pågår, er stoppet med rødt flagg eller er forsinket, og fra 15 minutter før hver planlagte økt; ellers hvert **5. minutt**.

### 🌦️ Banevær

Gjeldende forhold på banen for pågående eller neste GP ([Open-Meteo](https://open-meteo.com/), ingen API-nøkkel), værmeldingen for timen løpet starter (opptil 15 dager frem) og offisiell baneforhold og banetemperatur fra siste økt.

### 🙈 Spoilerfri modus

En bryter som fryser stillinger, resultater og live-klassementet (leder, topp tre, posisjoner, raskeste runde, depotstopp) i nåværende tilstand, når du ser et løp forsinket. Data hentes fortsatt, så når bryteren slås av, er alt oppdatert med en gang. Etter en omstart med modusen på er disse entitetene utilgjengelige til den slås av. Kalenderen, øktstatusen og været skjules aldri.

### ⚙️ Enhetsutløsere

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Installasjon

Krever Home Assistant **2025.1** eller nyere.

### HACS (anbefalt)

[![Åpne Home Assistant-instansen din og åpne et repository i Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Manuelt

1. Kopier mappen `custom_components/motogp_sensor` til mappen `custom_components` i HA
2. Start Home Assistant på nytt

## Oppsett

[![Åpne Home Assistant-instansen din og begynn å sette opp en ny integrasjon.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

Eller gå til **Innstillinger → Enheter og tjenester → Legg til integrasjon → MotoGP Sensor**, og velg når løpsuken starter:

| Alternativ | Løpsuken slås på |
|------------|------------------|
| Mandag i GP-uken (standard) | Mandag kl. 00:00 i GP-uken |
| Søndag før GP-uken | Dagen før |
| Første dag av GP-et | På første dag av GP-et (kun løpshelgen) |

Endre det senere med **Konfigurer** på integrasjonen. Entiteter du ikke trenger, kan deaktiveres i entitetsinnstillingene.

## Språk

Entitetsnavn, tilstander, oppsettsdialogen og enhetsutløserne følger språket i Home Assistant:
dansk, engelsk, fransk, indonesisk, italiensk, japansk, kinesisk (forenklet), nederlandsk, norsk (bokmål), polsk, portugisisk, portugisisk (Brasil), russisk, spansk, svensk, thai, tsjekkisk, tysk, ukrainsk og ungarsk. Rettelser fra morsmålsbrukere er velkomne.

## Datakilder

| Kilde | Brukes til |
|-------|------------|
| `api.motogp.pulselive.com/motogp/v1` | Sesonger, arrangementer, økter, stillinger, resultater, live timing |
| `api.open-meteo.com` | Vær |

Oppdatering: program hver 6. time (30 min under et GP), resultater hver 6. time (15 min fra første dag av et GP til dagen etter), vær hvert 30. minutt. Mislykkede forespørsler prøves på nytt etter 5 minutter.

## Utvikling

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

Testene kjører mot ekte API-svar lagret i `tests/fixtures`. Testmiljøet til Home Assistant støtter bare Linux (eller WSL).

## Lisens

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor er et uoffisielt prosjekt og er ikke tilknyttet eller godkjent av Dorna Sports eller MotoGP. MotoGP, MotoGP-logoen og tilhørende merker er varemerker som tilhører Dorna Sports S.L.
