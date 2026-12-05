# MotoGP Sensor dla Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · **Polski** · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## Twój dom w rytmie MotoGP

**`MotoGP Sensor`** to niestandardowa integracja dla [Home Assistant](https://www.home-assistant.io/), która wprowadza sezon MotoGP do Twojego inteligentnego domu: kalendarz i godziny sesji, klasyfikacje mistrzostw, wyniki wyścigów i sprintów, pomiar czasu na żywo oraz pogodę na torze.

> Projekt jest inspirowany świetną integracją [F1 Sensor](https://github.com/Nicxe/f1_sensor) autorstwa [@Nicxe](https://github.com/Nicxe).

> [!IMPORTANT]
> Wersja 2 została napisana od nowa i zawiera niezgodne zmiany. Przeczytaj [changelog](CHANGELOG.md) przed aktualizacją z wersji 1.x.

---

## Funkcje

### 📅 Sezon

| Encja | Stan | Główne atrybuty |
|-------|------|-----------------|
| Następny wyścig | Nazwa trwającego lub następnego GP | `round`, tor, kraj, daty, `<session>_start` dla `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Następna sesja | Godzina rozpoczęcia następnej sesji (znacznik czasu) | `session`, `event`, `round` |
| Bieżący sezon | Rok sezonu | `total_events` |
| Kalendarz sezonu | Kalendarz wszystkich GP (całodniowe) i sesji następnego GP | |
| Tydzień wyścigowy (binarny) | Włączony od skonfigurowanego dnia do końca dnia wyścigu (co najmniej 3 h po starcie) | `window_start`, `window_end` |

Testy (przedsezonowe i w trakcie sezonu) są pomijane, a rundy są ułożone według kolejności w kalendarzu.

### 🏆 Mistrzostwa i wyniki

| Encja | Stan | Główne atrybuty |
|-------|------|-----------------|
| Klasyfikacja zawodników | Lider mistrzostw | `standings` (punkty, zwycięstwa i podia w wyścigach i sprintach) |
| Klasyfikacja zespołów | Prowadzący zespół | `standings` |
| Klasyfikacja konstruktorów | Prowadząca marka | `standings` |
| Wyniki ostatniego wyścigu | Nazwa GP | `winner`, `results` (pozycja, czas, strata, punkty, status) |
| Wyniki ostatniego sprintu | Nazwa GP | jak wyżej |

Pulselive publikuje tylko klasyfikację zawodników: klasyfikacje zespołów i konstruktorów są obliczane na podstawie wszystkich wyników wyścigów i sprintów w sezonie (zespół: wszystkie punkty jego zawodników; konstruktor: najwyżej sklasyfikowany zawodnik każdej marki w danym wyścigu). Połówki punktów są zachowywane.

### 📡 Pomiar czasu na żywo

| Encja | Stan |
|-------|------|
| Status sesji | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (przetłumaczone) |
| Bieżąca sesja | Kod sesji (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Okrążenie wyścigu | Bieżące okrążenie (atrybut `total_laps`) |
| Pozostały czas sesji | Zgodnie z danymi pomiaru czasu |
| Lista zawodników | Liczba zawodników (atrybut `riders`) |
| Pozycje zawodników | Liczba zawodników (`positions`: pełna tabela ze stratami i ostatnim okrążeniem) |
| Pierwsza trójka / Lider | Nazwisko lidera |
| Najszybsze okrążenie | Najszybsze *ostatnie* okrążenie (przybliżenie: strumień danych nie podaje najlepszego czasu sesji) |
| Postoje w alei serwisowej | Zawodnicy obecnie w alei serwisowej (bez tych, którzy się wycofali) |
| Pomiar czasu online (binarny, diagnostyka) | Czy strumień danych odpowiada |

Pomiar czasu jest odpytywany co **10 sekund**, gdy sesja trwa, jest przerwana czerwoną flagą lub opóźniona, a także od 15 minut przed każdą zaplanowaną sesją; w pozostałych przypadkach co **5 minut**.

### 🌦️ Pogoda na torze

Aktualne warunki na torze trwającego lub następnego GP ([Open-Meteo](https://open-meteo.com/), bez klucza API), prognoza na godzinę startu wyścigu (do 15 dni naprzód) oraz oficjalny stan i temperatura toru z ostatniej sesji.

### 🙈 Tryb bez spoilerów

Przełącznik, który zamraża klasyfikacje, wyniki i klasyfikację na żywo (lider, pierwsza trójka, pozycje, najszybsze okrążenie, postoje) w bieżącym stanie, gdy oglądasz wyścig z opóźnieniem. Dane są nadal pobierane, więc wyłączenie przełącznika od razu nadrabia zaległości. Po ponownym uruchomieniu z włączonym trybem te encje są niedostępne do czasu jego wyłączenia. Kalendarz, status sesji i pogoda nigdy nie są ukrywane.

### ⚙️ Wyzwalacze urządzenia

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Instalacja

Wymaga Home Assistant **2025.1** lub nowszego.

### HACS (zalecane)

[![Otwórz swoją instancję Home Assistant i otwórz repozytorium w Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Ręcznie

1. Skopiuj folder `custom_components/motogp_sensor` do katalogu `custom_components` w HA
2. Uruchom ponownie Home Assistant

## Konfiguracja

[![Otwórz swoją instancję Home Assistant i rozpocznij konfigurację nowej integracji.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

Albo przejdź do **Ustawienia → Urządzenia oraz usługi → Dodaj integrację → MotoGP Sensor** i wybierz, kiedy zaczyna się tydzień wyścigowy:

| Opcja | Tydzień wyścigowy włącza się |
|-------|------------------------------|
| Poniedziałek tygodnia GP (domyślnie) | W poniedziałek o 00:00 tygodnia GP |
| Niedziela przed tygodniem GP | Dzień wcześniej |
| Pierwszy dzień GP | W pierwszy dzień GP (tylko weekend wyścigowy) |

Możesz to później zmienić przyciskiem **Konfiguruj** w integracji. Niepotrzebne encje można wyłączyć w ich ustawieniach.

## Języki

Nazwy encji, stany, okno konfiguracji i wyzwalacze urządzenia są wyświetlane w języku Home Assistant:
angielski, chiński uproszczony, czeski, duński, francuski, hiszpański, holenderski, indonezyjski, japoński, niemiecki, norweski (bokmål), polski, portugalski, portugalski (Brazylia), rosyjski, szwedzki, tajski, ukraiński, węgierski i włoski. Poprawki od rodzimych użytkowników języka są mile widziane.

## Źródła danych

| Źródło | Zastosowanie |
|--------|--------------|
| `api.motogp.pulselive.com/motogp/v1` | Sezony, wydarzenia, sesje, klasyfikacje, wyniki, pomiar czasu na żywo |
| `api.open-meteo.com` | Pogoda |

Odświeżanie: harmonogram co 6 h (30 min w trakcie GP), wyniki co 6 h (15 min od pierwszego dnia GP do następnego dnia po nim), pogoda co 30 min. Nieudane żądania są ponawiane po 5 minutach.

## Rozwój

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

Testy korzystają z prawdziwych odpowiedzi API zapisanych w `tests/fixtures`. Środowisko testowe Home Assistant działa tylko w systemie Linux (lub WSL).

## Licencja

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor jest projektem nieoficjalnym, niepowiązanym z Dorna Sports ani MotoGP i nieposiadającym ich poparcia. MotoGP, logo MotoGP i powiązane znaki są znakami towarowymi Dorna Sports S.L.
