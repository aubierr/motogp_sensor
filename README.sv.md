# MotoGP Sensor för Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · **Svenska** · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## Ditt hem i takt med MotoGP

**`MotoGP Sensor`** är en anpassad integration för [Home Assistant](https://www.home-assistant.io/) som tar in MotoGP-säsongen i ditt smarta hem: kalender och passtider, mästerskapsställningar, race- och sprintresultat, livetiming och vädret vid banan.

> Projektet är inspirerat av den utmärkta integrationen [F1 Sensor](https://github.com/Nicxe/f1_sensor) av [@Nicxe](https://github.com/Nicxe).

> [!IMPORTANT]
> Version 2 är omskriven och innehåller inkompatibla ändringar. Läs [ändringsloggen](CHANGELOG.md) innan du uppgraderar från 1.x.

---

## Funktioner

### 📅 Säsong

| Entitet | Tillstånd | Viktigaste attribut |
|---------|-----------|---------------------|
| Nästa race | Namnet på pågående eller nästa GP | `round`, bana, land, datum, `<session>_start` för `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Nästa pass | Starttid för nästa pass (tidsstämpel) | `session`, `event`, `round` |
| Aktuell säsong | Säsongens år | `total_events` |
| Säsongskalender | Kalender med alla GP (heldag) och passen för nästa GP | |
| Racevecka (binär) | På från den inställda dagen till slutet av racedagen (minst 3 h efter starten) | `window_start`, `window_end` |

Tester (före och under säsongen) ignoreras, och omgångarna följer kalenderns ordning.

### 🏆 Mästerskap och resultat

| Entitet | Tillstånd | Viktigaste attribut |
|---------|-----------|---------------------|
| Förarställning | Mästerskapsledare | `standings` (poäng, segrar och pallplatser i race och sprint) |
| Stallställning | Ledande stall | `standings` |
| Konstruktörsställning | Ledande märke | `standings` |
| Senaste raceresultat | Namnet på GP:t | `winner`, `results` (placering, tid, avstånd, poäng, status) |
| Senaste sprintresultat | Namnet på GP:t | som ovan |

Pulselive publicerar bara förarmästerskapet: stall- och konstruktörsställningen beräknas från alla race- och sprintresultat under säsongen (stall: alla poäng för dess förare; konstruktör: bäst placerade förare för varje märke per race). Halva poäng behålls.

### 📡 Livetiming

| Entitet | Tillstånd |
|---------|-----------|
| Passtatus | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (översatta) |
| Aktuellt pass | Passkod (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Racevarv | Aktuellt varv (attributet `total_laps`) |
| Återstående passtid | Som den publiceras av livetimingen |
| Förarlista | Antal förare (attributet `riders`) |
| Förarpositioner | Antal förare (`positions`: hela tabellen med avstånd och senaste varv) |
| Topp tre / Ledare | Ledarens namn |
| Snabbaste varv | Snabbaste *senaste* varv (approximation: flödet saknar passets bästa varv) |
| Depåstopp | Förare som just nu är i depån (utgångna förare undantagna) |
| Livetiming online (binär, diagnostik) | Om flödet svarar |

Livetimingen hämtas var **10:e sekund** medan ett pass pågår, är rödflaggat eller försenat, samt från 15 minuter före varje schemalagt pass; annars var **5:e minut**.

### 🌦️ Banväder

Aktuella förhållanden vid banan för pågående eller nästa GP ([Open-Meteo](https://open-meteo.com/), ingen API-nyckel), prognosen för racestartens timme (upp till 15 dagar framåt) samt officiellt banförhållande och bantemperatur från det senaste passet.

### 🙈 Spoilerfritt läge

En brytare som fryser ställningar, resultat och liveklassificeringen (ledare, topp tre, positioner, snabbaste varv, depåstopp) i sitt nuvarande läge, när du tittar på ett race i efterhand. Data fortsätter att hämtas, så när brytaren stängs av kommer allt ikapp direkt. Efter en omstart med läget på är de entiteterna otillgängliga tills det stängs av. Kalendern, passtatusen och vädret döljs aldrig.

### ⚙️ Enhetsutlösare

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Installation

Kräver Home Assistant **2025.1** eller senare.

### HACS (rekommenderas)

[![Öppna din Home Assistant-instans och öppna ett repository i Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Manuellt

1. Kopiera mappen `custom_components/motogp_sensor` till katalogen `custom_components` i HA
2. Starta om Home Assistant

## Konfiguration

[![Öppna din Home Assistant-instans och börja konfigurera en ny integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

Eller gå till **Inställningar → Enheter och tjänster → Lägg till integration → MotoGP Sensor** och välj när raceveckan börjar:

| Alternativ | Raceveckan slås på |
|------------|--------------------|
| Måndag i GP-veckan (standard) | Måndag 00:00 i GP-veckan |
| Söndagen före GP-veckan | Dagen innan |
| Första dagen av GP:t | Första dagen av GP:t (endast racehelgen) |

Ändra det senare med **Konfigurera** på integrationen. Entiteter du inte behöver kan inaktiveras i entitetsinställningarna.

## Språk

Entitetsnamn, tillstånd, konfigurationsdialogen och enhetsutlösarna följer Home Assistants språk:
danska, engelska, franska, holländska, indonesiska, italienska, japanska, kinesiska (förenklad), norska (bokmål), polska, portugisiska, portugisiska (Brasilien), ryska, spanska, svenska, thailändska, tjeckiska, tyska, ukrainska och ungerska. Rättelser från modersmålstalare är välkomna.

## Datakällor

| Källa | Används för |
|-------|-------------|
| `api.motogp.pulselive.com/motogp/v1` | Säsonger, evenemang, pass, ställningar, resultat, livetiming |
| `api.open-meteo.com` | Väder |

Uppdatering: schema var 6:e timme (30 min under ett GP), resultat var 6:e timme (15 min från första dagen av ett GP till dagen efter), väder var 30:e minut. Misslyckade förfrågningar görs om efter 5 minuter.

## Utveckling

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

Testerna körs mot riktiga API-svar som sparats i `tests/fixtures`. Home Assistants testmiljö stöder bara Linux (eller WSL).

## Licens

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor är ett inofficiellt projekt och är inte knutet till eller godkänt av Dorna Sports eller MotoGP. MotoGP, MotoGP-logotypen och tillhörande märken är varumärken som tillhör Dorna Sports S.L.
