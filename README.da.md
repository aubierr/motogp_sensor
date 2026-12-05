# MotoGP Sensor til Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · **Dansk** · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## Dit hjem i takt med MotoGP

**`MotoGP Sensor`** er en brugerdefineret integration til [Home Assistant](https://www.home-assistant.io/), der bringer MotoGP-sæsonen ind i dit smarte hjem: kalender og sessionstider, mesterskabsstillinger, løbs- og sprintresultater, live timing og vejret på banen.

> Projektet er inspireret af den fremragende integration [F1 Sensor](https://github.com/Nicxe/f1_sensor) af [@Nicxe](https://github.com/Nicxe).

> [!IMPORTANT]
> Version 2 er omskrevet og indeholder inkompatible ændringer. Læs [ændringsloggen](CHANGELOG.md), før du opgraderer fra 1.x.

---

## Funktioner

### 📅 Sæson

| Entitet | Tilstand | Vigtigste attributter |
|---------|----------|-----------------------|
| Næste løb | Navnet på det igangværende eller næste GP | `round`, bane, land, datoer, `<session>_start` for `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Næste session | Starttidspunkt for næste session (tidsstempel) | `session`, `event`, `round` |
| Nuværende sæson | Sæsonens år | `total_events` |
| Sæsonkalender | Kalender med alle GP'er (hele dagen) og sessionerne i det næste GP | |
| Løbsuge (binær) | Tændt fra den valgte dag til slutningen af løbsdagen (mindst 3 timer efter starten) | `window_start`, `window_end` |

Test (før og under sæsonen) ignoreres, og afdelingerne følger kalenderens rækkefølge.

### 🏆 Mesterskab og resultater

| Entitet | Tilstand | Vigtigste attributter |
|---------|----------|-----------------------|
| Kørerstilling | Mesterskabsfører | `standings` (point, sejre og podieplaceringer i løb og sprint) |
| Holdstilling | Førende hold | `standings` |
| Konstruktørstilling | Førende mærke | `standings` |
| Seneste løbsresultater | Navnet på GP'et | `winner`, `results` (placering, tid, afstand, point, status) |
| Seneste sprintresultater | Navnet på GP'et | som ovenfor |

Pulselive offentliggør kun kørermesterskabet: hold- og konstruktørstillingen beregnes ud fra alle løbs- og sprintresultater i sæsonen (hold: alle point fra holdets kørere; konstruktør: bedst placerede kører for hvert mærke pr. løb). Halve point bevares.

### 📡 Live timing

| Entitet | Tilstand |
|---------|----------|
| Sessionsstatus | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (oversat) |
| Aktuel session | Sessionskode (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Løbsomgang | Aktuel omgang (attributten `total_laps`) |
| Resterende sessionstid | Som offentliggjort af live timing |
| Kørerliste | Antal kørere (attributten `riders`) |
| Kørerpositioner | Antal kørere (`positions`: hele tavlen med afstande og seneste omgang) |
| Top tre / Fører | Førerens navn |
| Hurtigste omgang | Hurtigste *seneste* omgang (tilnærmelse: feedet har ingen bedste sessionstid) |
| Pitstop | Kørere, der lige nu er i pitlanen (udgåede kørere undtaget) |
| Live timing online (binær, diagnostik) | Om feedet svarer |

Live timing hentes hvert **10. sekund**, mens en session er i gang, under rødt flag eller forsinket, og fra 15 minutter før hver planlagt session; ellers hvert **5. minut**.

### 🌦️ Banevejr

Aktuelle forhold på banen for det igangværende eller næste GP ([Open-Meteo](https://open-meteo.com/), ingen API-nøgle), prognosen for løbsstartens time (op til 15 dage frem) samt den officielle baneforhold og banetemperatur fra den seneste session.

### 🙈 Spoilerfri tilstand

En kontakt, der fryser stillinger, resultater og live-klassementet (fører, top tre, positioner, hurtigste omgang, pitstop) i deres nuværende tilstand, når du ser et løb forsinket. Data hentes fortsat, så når kontakten slås fra, er alt straks opdateret. Efter en genstart med tilstanden slået til er disse entiteter utilgængelige, indtil den slås fra. Kalenderen, sessionsstatus og vejret skjules aldrig.

### ⚙️ Enhedsudløsere

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Installation

Kræver Home Assistant **2025.1** eller nyere.

### HACS (anbefalet)

[![Åbn din Home Assistant-instans og åbn et repository i Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Manuelt

1. Kopiér mappen `custom_components/motogp_sensor` til mappen `custom_components` i HA
2. Genstart Home Assistant

## Opsætning

[![Åbn din Home Assistant-instans og begynd at opsætte en ny integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

Eller gå til **Indstillinger → Enheder og tjenester → Tilføj integration → MotoGP Sensor**, og vælg, hvornår løbsugen starter:

| Valgmulighed | Løbsugen tændes |
|--------------|-----------------|
| Mandag i GP-ugen (standard) | Mandag kl. 00:00 i GP-ugen |
| Søndag før GP-ugen | Dagen før |
| Første dag af GP'et | På GP'ets første dag (kun løbsweekenden) |

Ændr det senere med **Konfigurer** på integrationen. Entiteter, du ikke har brug for, kan deaktiveres i entitetsindstillingerne.

## Sprog

Entitetsnavne, tilstande, opsætningsdialogen og enhedsudløserne følger Home Assistants sprog:
dansk, engelsk, fransk, hollandsk, indonesisk, italiensk, japansk, kinesisk (forenklet), norsk (bokmål), polsk, portugisisk, portugisisk (Brasilien), russisk, spansk, svensk, thai, tjekkisk, tysk, ukrainsk og ungarsk. Rettelser fra modersmålstalende er velkomne.

## Datakilder

| Kilde | Bruges til |
|-------|------------|
| `api.motogp.pulselive.com/motogp/v1` | Sæsoner, begivenheder, sessioner, stillinger, resultater, live timing |
| `api.open-meteo.com` | Vejr |

Opdatering: program hver 6. time (30 min under et GP), resultater hver 6. time (15 min fra første dag af et GP til dagen efter), vejr hvert 30. minut. Mislykkede forespørgsler forsøges igen efter 5 minutter.

## Udvikling

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

Testene kører mod rigtige API-svar gemt i `tests/fixtures`. Home Assistants testmiljø understøtter kun Linux (eller WSL).

## Licens

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor er et uofficielt projekt og er ikke tilknyttet eller godkendt af Dorna Sports eller MotoGP. MotoGP, MotoGP-logoet og relaterede mærker er varemærker tilhørende Dorna Sports S.L.
