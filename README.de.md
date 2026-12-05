# MotoGP Sensor für Home Assistant

[English](README.md) · [Français](README.fr.md) · **Deutsch** · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## Dein Zuhause im Takt der MotoGP

**`MotoGP Sensor`** ist eine benutzerdefinierte Integration für [Home Assistant](https://www.home-assistant.io/), die die MotoGP-Saison in dein Smart Home bringt: Kalender und Sessionzeiten, WM-Wertungen, Rennen- und Sprintergebnisse, Live-Timing und das Wetter an der Strecke.

> Dieses Projekt ist von der hervorragenden Integration [F1 Sensor](https://github.com/Nicxe/f1_sensor) von [@Nicxe](https://github.com/Nicxe) inspiriert.

> [!IMPORTANT]
> Version 2 ist eine Neuentwicklung mit inkompatiblen Änderungen. Lies das [Changelog](CHANGELOG.md), bevor du von 1.x aktualisierst.

---

## Funktionen

### 📅 Saison

| Entität | Zustand | Wichtigste Attribute |
|---------|---------|----------------------|
| Nächstes Rennen | Name des laufenden oder nächsten GP | `round`, Strecke, Land, Daten, `<session>_start` für `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Nächste Session | Startzeit der nächsten Session (Zeitstempel) | `session`, `event`, `round` |
| Aktuelle Saison | Jahr der Saison | `total_events` |
| Saisonkalender | Kalender aller GPs (ganztägig) und der Sessions des nächsten GP | |
| Rennwoche (binär) | Ein ab dem eingestellten Tag bis zum Ende des Renntages (mindestens 3 h nach dem Rennstart) | `window_start`, `window_end` |

Testfahrten (vor und während der Saison) werden ignoriert, und die Runden folgen der Reihenfolge des Kalenders.

### 🏆 Meisterschaft und Ergebnisse

| Entität | Zustand | Wichtigste Attribute |
|---------|---------|----------------------|
| Fahrerwertung | WM-Führender | `standings` (Punkte, Siege und Podien in Rennen und Sprint) |
| Teamwertung | Führendes Team | `standings` |
| Herstellerwertung | Führender Hersteller | `standings` |
| Ergebnis des letzten Rennens | Name des GP | `winner`, `results` (Position, Zeit, Abstand, Punkte, Status) |
| Ergebnis des letzten Sprints | Name des GP | wie oben |

Pulselive veröffentlicht nur die Fahrerwertung: Team- und Herstellerwertung werden aus allen Rennen- und Sprint-Klassements der Saison berechnet (Team: alle Punkte seiner Fahrer; Hersteller: bestplatzierter Fahrer jeder Marke pro Rennen). Halbe Punkte bleiben erhalten.

### 📡 Live-Timing

| Entität | Zustand |
|---------|---------|
| Session-Status | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (übersetzt) |
| Aktuelle Session | Session-Code (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Aktuelle Runde | Aktuelle Runde (Attribut `total_laps`) |
| Verbleibende Session-Zeit | Wie vom Live-Timing veröffentlicht |
| Fahrerliste | Anzahl der Fahrer (Attribut `riders`) |
| Fahrerpositionen | Anzahl der Fahrer (`positions`: vollständige Tabelle mit Abständen und letzter Runde) |
| Top drei / Führender | Name des Führenden |
| Schnellste Runde | Schnellste *letzte* Runde (Näherung: der Feed liefert keine Session-Bestzeit) |
| Fahrer in der Box | Fahrer, die sich gerade in der Boxengasse befinden (ausgeschiedene Fahrer ausgenommen) |
| Live-Timing online (binär, Diagnose) | Ob der Feed antwortet |

Das Live-Timing wird alle **10 Sekunden** abgefragt, solange eine Session läuft, unter roter Flagge steht oder verzögert ist, sowie ab 15 Minuten vor jeder geplanten Session; sonst alle **5 Minuten**.

### 🌦️ Streckenwetter

Aktuelle Bedingungen an der Strecke des laufenden oder nächsten GP ([Open-Meteo](https://open-meteo.com/), kein API-Schlüssel), die Vorhersage zur Startzeit des Rennens (bis zu 15 Tage im Voraus) sowie offizieller Streckenzustand und Streckentemperatur der letzten Session.

### 🙈 Spoilerfreier Modus

Ein Schalter, der Wertungen, Ergebnisse und das Live-Klassement (Führender, Top drei, Positionen, schnellste Runde, Fahrer in der Box) im aktuellen Zustand einfriert, wenn du ein Rennen zeitversetzt schaust. Die Daten werden weiter abgerufen, sodass das Ausschalten sofort aufholt. Nach einem Neustart mit aktivem Modus sind diese Entitäten nicht verfügbar, bis er ausgeschaltet wird. Kalender, Session-Status und Wetter werden nie verborgen.

### ⚙️ Geräteauslöser

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Installation

Erfordert Home Assistant **2025.1** oder neuer.

### HACS (empfohlen)

[![Öffne deine Home-Assistant-Instanz und öffne ein Repository im Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Manuell

1. Kopiere den Ordner `custom_components/motogp_sensor` in das Verzeichnis `custom_components` deiner HA-Installation
2. Starte Home Assistant neu

## Einrichtung

[![Öffne deine Home-Assistant-Instanz und beginne mit der Einrichtung einer neuen Integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

Oder gehe zu **Einstellungen → Geräte & Dienste → Integration hinzufügen → MotoGP Sensor** und wähle, wann die Rennwoche beginnt:

| Option | Rennwoche wird eingeschaltet |
|--------|------------------------------|
| Montag der GP-Woche (Standard) | Montag 00:00 der GP-Woche |
| Sonntag vor der GP-Woche | Am Tag davor |
| Erster Tag des GP | Am ersten Tag des GP (nur Rennwochenende) |

Ändere die Option später über **Konfigurieren** bei der Integration. Nicht benötigte Entitäten können in den Entitätseinstellungen deaktiviert werden.

## Sprachen

Entitätsnamen, Zustände, der Einrichtungsdialog und die Geräteauslöser folgen der Sprache von Home Assistant:
Chinesisch (vereinfacht), Dänisch, Deutsch, Englisch, Französisch, Indonesisch, Italienisch, Japanisch, Niederländisch, Norwegisch (Bokmål), Polnisch, Portugiesisch, Portugiesisch (Brasilien), Russisch, Schwedisch, Spanisch, Thailändisch, Tschechisch, Ukrainisch und Ungarisch. Korrekturen von Muttersprachlern sind willkommen.

## Datenquellen

| Quelle | Verwendet für |
|--------|---------------|
| `api.motogp.pulselive.com/motogp/v1` | Saisons, Events, Sessions, Wertungen, Klassements, Live-Timing |
| `api.open-meteo.com` | Wetter |

Aktualisierung: Zeitplan alle 6 h (30 min während eines GP), Ergebnisse alle 6 h (15 min vom ersten Tag eines GP bis zum Folgetag), Wetter alle 30 min. Fehlgeschlagene Anfragen werden nach 5 Minuten wiederholt.

## Entwicklung

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

Die Tests laufen gegen echte API-Antworten aus `tests/fixtures`. Die Home-Assistant-Testumgebung unterstützt nur Linux (oder WSL).

## Lizenz

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor ist ein inoffizielles Projekt und steht in keiner Verbindung zu Dorna Sports oder MotoGP und wird von diesen nicht unterstützt. MotoGP, das MotoGP-Logo und zugehörige Marken sind Marken der Dorna Sports S.L.
