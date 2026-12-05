# MotoGP Sensor voor Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · **Nederlands** · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## Je huis, in het ritme van de MotoGP

**`MotoGP Sensor`** is een aangepaste integratie voor [Home Assistant](https://www.home-assistant.io/) die het MotoGP-seizoen in je slimme huis brengt: kalender en sessietijden, kampioenschapsstanden, race- en sprintuitslagen, live timing en het weer op het circuit.

> Dit project is geïnspireerd op de uitstekende integratie [F1 Sensor](https://github.com/Nicxe/f1_sensor) van [@Nicxe](https://github.com/Nicxe).

> [!IMPORTANT]
> Versie 2 is herschreven en bevat incompatibele wijzigingen. Lees de [changelog](CHANGELOG.md) voordat je bijwerkt vanaf 1.x.

---

## Functies

### 📅 Seizoen

| Entiteit | Status | Belangrijkste attributen |
|----------|--------|--------------------------|
| Volgende race | Naam van de lopende of volgende GP | `round`, circuit, land, datums, `<session>_start` voor `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Volgende sessie | Starttijd van de volgende sessie (tijdstempel) | `session`, `event`, `round` |
| Huidig seizoen | Jaar van het seizoen | `total_events` |
| Seizoenskalender | Kalender van elke GP (hele dag) en de sessies van de volgende GP | |
| Raceweek (binair) | Aan vanaf de ingestelde dag tot het einde van de racedag (minstens 3 uur na de start) | `window_start`, `window_end` |

Testdagen (voor en tijdens het seizoen) worden genegeerd en de rondes volgen de volgorde van de kalender.

### 🏆 Kampioenschap en uitslagen

| Entiteit | Status | Belangrijkste attributen |
|----------|--------|--------------------------|
| Rijdersklassement | Leider van het kampioenschap | `standings` (punten, overwinningen en podiums in race en sprint) |
| Teamklassement | Leidend team | `standings` |
| Constructeursklassement | Leidend merk | `standings` |
| Uitslag laatste race | Naam van de GP | `winner`, `results` (positie, tijd, achterstand, punten, status) |
| Uitslag laatste sprint | Naam van de GP | idem |

Pulselive publiceert alleen het rijderskampioenschap: het team- en constructeursklassement worden berekend uit elke Race- en Sprintuitslag van het seizoen (team: alle punten van zijn rijders; constructeur: best geklasseerde rijder van elk merk per race). Halve punten blijven behouden.

### 📡 Live timing

| Entiteit | Status |
|----------|--------|
| Sessiestatus | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (vertaald) |
| Huidige sessie | Sessiecode (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Huidige ronde | Huidige ronde (attribuut `total_laps`) |
| Resterende sessietijd | Zoals gepubliceerd door de live timing |
| Rijderslijst | Aantal rijders (attribuut `riders`) |
| Posities van rijders | Aantal rijders (`positions`: volledig scorebord met achterstanden en laatste ronde) |
| Top drie / Leider | Naam van de leider |
| Snelste ronde | Snelste *laatste* ronde (benadering: de feed bevat geen beste sessietijd) |
| Rijders in de pit | Rijders die nu in de pitstraat zijn (uitgevallen rijders uitgezonderd) |
| Live timing online (binair, diagnose) | Of de feed antwoordt |

De live timing wordt elke **10 seconden** opgevraagd zolang een sessie loopt, onder rode vlag staat of vertraagd is, en vanaf 15 minuten voor elke geplande sessie; anders elke **5 minuten**.

### 🌦️ Circuitweer

Actuele omstandigheden op het circuit van de lopende of volgende GP ([Open-Meteo](https://open-meteo.com/), geen API-sleutel), de verwachting op het starttijdstip van de race (tot 15 dagen vooruit) en de officiële baanconditie en baantemperatuur van de laatste sessie.

### 🙈 Spoilervrije modus

Een schakelaar die standen, uitslagen en het live klassement (leider, top drie, posities, snelste ronde, rijders in de pit) in hun huidige staat bevriest, voor als je een race uitgesteld kijkt. Gegevens worden gewoon opgehaald, dus de schakelaar uitzetten haalt alles meteen in. Na een herstart met de modus aan zijn die entiteiten niet beschikbaar tot hij wordt uitgezet. De kalender, de sessiestatus en het weer worden nooit verborgen.

### ⚙️ Apparaattriggers

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Installatie

Vereist Home Assistant **2025.1** of nieuwer.

### HACS (aanbevolen)

[![Open je Home Assistant-instantie en open een repository in de Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Handmatig

1. Kopieer de map `custom_components/motogp_sensor` naar de map `custom_components` van HA
2. Herstart Home Assistant

## Instellen

[![Open je Home Assistant-instantie en begin met het instellen van een nieuwe integratie.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

Of ga naar **Instellingen → Apparaten & diensten → Integratie toevoegen → MotoGP Sensor** en kies wanneer de raceweek begint:

| Optie | Raceweek gaat aan |
|-------|-------------------|
| Maandag van de GP-week (standaard) | Maandag 00:00 van de GP-week |
| Zondag voor de GP-week | De dag ervoor |
| Eerste dag van de GP | Op de eerste dag van de GP (alleen raceweekend) |

Wijzig dit later met **Configureren** bij de integratie. Entiteiten die je niet nodig hebt, kun je uitschakelen in de entiteitsinstellingen.

## Talen

Entiteitsnamen, statussen, het instellingsvenster en de apparaattriggers volgen de taal van Home Assistant:
Chinees (vereenvoudigd), Deens, Duits, Engels, Frans, Hongaars, Indonesisch, Italiaans, Japans, Nederlands, Noors (Bokmål), Oekraïens, Pools, Portugees, Portugees (Brazilië), Russisch, Spaans, Thai, Tsjechisch en Zweeds. Correcties van moedertaalsprekers zijn welkom.

## Gegevensbronnen

| Bron | Gebruikt voor |
|------|---------------|
| `api.motogp.pulselive.com/motogp/v1` | Seizoenen, evenementen, sessies, standen, uitslagen, live timing |
| `api.open-meteo.com` | Weer |

Vernieuwen: schema elke 6 uur (30 min tijdens een GP), uitslagen elke 6 uur (15 min vanaf de eerste dag van een GP tot de dag erna), weer elke 30 min. Mislukte verzoeken worden na 5 minuten opnieuw geprobeerd.

## Ontwikkeling

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

De tests draaien op echte API-antwoorden uit `tests/fixtures`. De testomgeving van Home Assistant ondersteunt alleen Linux (of WSL).

## Licentie

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor is een onofficieel project en is niet gelieerd aan of goedgekeurd door Dorna Sports of MotoGP. MotoGP, het MotoGP-logo en aanverwante merken zijn handelsmerken van Dorna Sports S.L.
