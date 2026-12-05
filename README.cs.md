# MotoGP Sensor pro Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · **Čeština** · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## Váš domov v rytmu MotoGP

**`MotoGP Sensor`** je vlastní integrace pro [Home Assistant](https://www.home-assistant.io/), která přináší sezónu MotoGP do vaší chytré domácnosti: kalendář a časy session, pořadí mistrovství, výsledky závodů a sprintů, live timing a počasí na okruhu.

> Projekt je inspirován skvělou integrací [F1 Sensor](https://github.com/Nicxe/f1_sensor) od [@Nicxe](https://github.com/Nicxe).

> [!IMPORTANT]
> Verze 2 je přepsaná a obsahuje nekompatibilní změny. Před aktualizací z verze 1.x si přečtěte [changelog](CHANGELOG.md).

---

## Funkce

### 📅 Sezóna

| Entita | Stav | Hlavní atributy |
|--------|------|-----------------|
| Příští závod | Název probíhající nebo příští GP | `round`, okruh, země, data, `<session>_start` pro `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Příští session | Čas začátku příští session (časové razítko) | `session`, `event`, `round` |
| Aktuální sezóna | Rok sezóny | `total_events` |
| Kalendář sezóny | Kalendář všech GP (celodenní) a session příští GP | |
| Závodní týden (binární) | Zapnuto od nastaveného dne do konce dne závodu (nejméně 3 h po startu) | `window_start`, `window_end` |

Testy (předsezónní i během sezóny) se ignorují a kola jdou v pořadí kalendáře.

### 🏆 Mistrovství a výsledky

| Entita | Stav | Hlavní atributy |
|--------|------|-----------------|
| Pořadí jezdců | Lídr mistrovství | `standings` (body, vítězství a pódia v závodech a sprintech) |
| Pořadí týmů | Vedoucí tým | `standings` |
| Pořadí výrobců | Vedoucí značka | `standings` |
| Výsledky posledního závodu | Název GP | `winner`, `results` (pozice, čas, ztráta, body, stav) |
| Výsledky posledního sprintu | Název GP | stejné jako výše |

Pulselive zveřejňuje pouze mistrovství jezdců: pořadí týmů a výrobců se počítá ze všech klasifikací závodů a sprintů v sezóně (tým: všechny body jeho jezdců; výrobce: nejlépe umístěný jezdec každé značky v závodě). Poloviční body se zachovávají.

### 📡 Live timing

| Entita | Stav |
|--------|------|
| Stav session | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (přeložené) |
| Aktuální session | Kód session (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Aktuální kolo | Aktuální kolo (atribut `total_laps`) |
| Zbývající čas session | Podle údajů live timingu |
| Seznam jezdců | Počet jezdců (atribut `riders`) |
| Pozice jezdců | Počet jezdců (`positions`: celá tabulka se ztrátami a posledním kolem) |
| První tři / Vedoucí jezdec | Jméno vedoucího jezdce |
| Nejrychlejší kolo | Nejrychlejší *poslední* kolo (aproximace: zdroj neuvádí nejlepší kolo session) |
| Jezdci v boxech | Jezdci, kteří jsou právě v boxové uličce (kromě odstoupivších) |
| Live timing online (binární, diagnostika) | Zda zdroj odpovídá |

Live timing se dotazuje každých **10 sekund**, dokud session probíhá, je přerušena červenou vlajkou nebo zpožděna, a od 15 minut před každou plánovanou session; jinak každých **5 minut**.

### 🌦️ Počasí na okruhu

Aktuální podmínky na okruhu probíhající nebo příští GP ([Open-Meteo](https://open-meteo.com/), bez API klíče), předpověď na hodinu startu závodu (až 15 dní dopředu) a oficiální stav a teplota trati z poslední session.

### 🙈 Režim bez spoilerů

Přepínač, který zmrazí pořadí, výsledky a živou klasifikaci (vedoucí jezdec, první tři, pozice, nejrychlejší kolo, jezdci v boxech) v aktuálním stavu, když sledujete závod ze záznamu. Data se dál stahují, takže po vypnutí přepínače se vše hned doplní. Po restartu se zapnutým režimem jsou tyto entity nedostupné, dokud jej nevypnete. Kalendář, stav session a počasí se nikdy neskrývají.

### ⚙️ Spouštěče zařízení

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Instalace

Vyžaduje Home Assistant **2025.1** nebo novější.

### HACS (doporučeno)

[![Otevřete svou instanci Home Assistant a otevřete repozitář v Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Ručně

1. Zkopírujte složku `custom_components/motogp_sensor` do adresáře `custom_components` v HA
2. Restartujte Home Assistant

## Nastavení

[![Otevřete svou instanci Home Assistant a začněte nastavovat novou integraci.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

Nebo přejděte do **Nastavení → Zařízení a služby → Přidat integraci → MotoGP Sensor** a zvolte, kdy začíná závodní týden:

| Možnost | Závodní týden se zapne |
|---------|------------------------|
| Pondělí týdne GP (výchozí) | V pondělí v 00:00 týdne GP |
| Neděle před týdnem GP | O den dříve |
| První den GP | První den GP (pouze závodní víkend) |

Později to změníte tlačítkem **Konfigurovat** u integrace. Entity, které nepotřebujete, lze vypnout v jejich nastavení.

## Jazyky

Názvy entit, stavy, dialog nastavení a spouštěče zařízení se řídí jazykem Home Assistant:
angličtina, čeština, čínština (zjednodušená), dánština, francouzština, indonéština, italština, japonština, maďarština, němčina, nizozemština, norština (bokmål), polština, portugalština, portugalština (Brazílie), ruština, španělština, švédština, thajština a ukrajinština. Opravy od rodilých mluvčích jsou vítány.

## Zdroje dat

| Zdroj | Použití |
|-------|---------|
| `api.motogp.pulselive.com/motogp/v1` | Sezóny, události, session, pořadí, klasifikace, live timing |
| `api.open-meteo.com` | Počasí |

Obnovování: program každých 6 h (30 min během GP), výsledky každých 6 h (15 min od prvního dne GP do následujícího dne), počasí každých 30 min. Neúspěšné požadavky se opakují po 5 minutách.

## Vývoj

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

Testy běží nad skutečnými odpověďmi API uloženými v `tests/fixtures`. Testovací prostředí Home Assistant podporuje pouze Linux (nebo WSL).

## Licence

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor je neoficiální projekt, který není spojen s Dorna Sports ani MotoGP ani jimi schválen. MotoGP, logo MotoGP a související značky jsou ochranné známky společnosti Dorna Sports S.L.
