# MotoGP Sensor per Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Italiano** · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## La tua casa, al ritmo della MotoGP

**`MotoGP Sensor`** è un'integrazione personalizzata per [Home Assistant](https://www.home-assistant.io/) che porta la stagione MotoGP nella tua casa intelligente: calendario e orari delle sessioni, classifiche del campionato, risultati di gare e sprint, live timing e meteo sul circuito.

> Questo progetto si ispira all'ottima integrazione [F1 Sensor](https://github.com/Nicxe/f1_sensor) di [@Nicxe](https://github.com/Nicxe).

> [!IMPORTANT]
> La versione 2 è una riscrittura con modifiche incompatibili. Leggi il [changelog](CHANGELOG.md) prima di aggiornare dalla 1.x.

---

## Funzionalità

### 📅 Stagione

| Entità | Stato | Attributi principali |
|--------|-------|----------------------|
| Prossima gara | Nome del GP in corso o del prossimo | `round`, circuito, paese, date, `<session>_start` per `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Prossima sessione | Orario di inizio della prossima sessione (timestamp) | `session`, `event`, `round` |
| Stagione in corso | Anno della stagione | `total_events` |
| Calendario della stagione | Calendario di ogni GP (giornata intera) e delle sessioni del prossimo GP | |
| Settimana di gara (binario) | Acceso dal giorno configurato fino alla fine del giorno della gara (almeno 3 h dopo la partenza) | `window_start`, `window_end` |

I test (pre-stagionali e durante la stagione) vengono ignorati e i round seguono l'ordine del calendario.

### 🏆 Campionato e risultati

| Entità | Stato | Attributi principali |
|--------|-------|----------------------|
| Classifica piloti | Leader del campionato | `standings` (punti, vittorie e podi in gara e sprint) |
| Classifica team | Team in testa | `standings` |
| Classifica costruttori | Costruttore in testa | `standings` |
| Risultati ultima gara | Nome del GP | `winner`, `results` (posizione, tempo, distacco, punti, stato) |
| Risultati ultima sprint | Nome del GP | come sopra |

Pulselive pubblica solo il campionato piloti: le classifiche team e costruttori sono calcolate da ogni classifica di Gara e Sprint della stagione (team: tutti i punti dei suoi piloti; costruttore: il pilota meglio piazzato di ogni marca per gara). I mezzi punti vengono mantenuti.

### 📡 Live timing

| Entità | Stato |
|--------|-------|
| Stato della sessione | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (tradotti) |
| Sessione in corso | Codice della sessione (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Giro in corso | Giro attuale (attributo `total_laps`) |
| Tempo rimanente della sessione | Come pubblicato dal live timing |
| Elenco piloti | Numero di piloti (attributo `riders`) |
| Posizioni piloti | Numero di piloti (`positions`: tabellone completo con distacchi e ultimo giro) |
| Primi tre / Leader | Nome del leader |
| Giro più veloce | *Ultimo* giro più veloce (approssimazione: il feed non fornisce il miglior giro della sessione) |
| Piloti ai box | Piloti attualmente in pit lane (esclusi i ritirati) |
| Live timing online (binario, diagnostica) | Se il feed risponde |

Il live timing viene interrogato ogni **10 secondi** quando una sessione è in corso, in bandiera rossa o ritardata, e da 15 minuti prima di ogni sessione in programma; ogni **5 minuti** negli altri casi.

### 🌦️ Meteo del circuito

Condizioni attuali sul circuito del GP in corso o del prossimo ([Open-Meteo](https://open-meteo.com/), senza chiave API), la previsione all'ora della partenza della gara (fino a 15 giorni prima) e lo stato e la temperatura ufficiali della pista nell'ultima sessione.

### 🙈 Modalità no spoiler

Un interruttore che congela classifiche, risultati e classifica live (leader, primi tre, posizioni, giro più veloce, piloti ai box) allo stato attuale, per quando guardi una gara in differita. I dati continuano a essere scaricati, quindi spegnendo l'interruttore si recupera subito. Dopo un riavvio con la modalità attiva, quelle entità non sono disponibili finché non viene disattivata. Calendario, stato della sessione e meteo non vengono mai nascosti.

### ⚙️ Trigger del dispositivo

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Installazione

Richiede Home Assistant **2025.1** o successivo.

### HACS (consigliato)

[![Apri la tua istanza di Home Assistant e apri un repository nell'Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Manuale

1. Copia la cartella `custom_components/motogp_sensor` nella directory `custom_components` di HA
2. Riavvia Home Assistant

## Configurazione

[![Apri la tua istanza di Home Assistant e inizia a configurare una nuova integrazione.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

Oppure vai su **Impostazioni → Dispositivi e servizi → Aggiungi integrazione → MotoGP Sensor** e scegli quando inizia la settimana di gara:

| Opzione | La settimana di gara si accende |
|---------|---------------------------------|
| Lunedì della settimana del GP (predefinito) | Lunedì alle 00:00 della settimana del GP |
| Domenica prima della settimana del GP | Il giorno prima |
| Primo giorno del GP | Il primo giorno del GP (solo weekend di gara) |

Puoi cambiarla in seguito con **Configura** sull'integrazione. Le entità che non ti servono possono essere disattivate dalle impostazioni dell'entità.

## Lingue

Nomi delle entità, stati, finestra di configurazione e trigger del dispositivo seguono la lingua di Home Assistant:
ceco, cinese semplificato, danese, francese, giapponese, indonesiano, inglese, italiano, norvegese (bokmål), olandese, polacco, portoghese, portoghese (Brasile), russo, spagnolo, svedese, tailandese, tedesco, ucraino e ungherese. Le correzioni dei madrelingua sono benvenute.

## Fonti dei dati

| Fonte | Usata per |
|-------|-----------|
| `api.motogp.pulselive.com/motogp/v1` | Stagioni, eventi, sessioni, classifiche, risultati, live timing |
| `api.open-meteo.com` | Meteo |

Aggiornamento: calendario ogni 6 h (30 min durante un GP), risultati ogni 6 h (15 min dal primo giorno di un GP fino al giorno successivo), meteo ogni 30 min. Le richieste non riuscite vengono ripetute dopo 5 minuti.

## Sviluppo

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

I test usano risposte reali dell'API salvate in `tests/fixtures`. L'ambiente di test di Home Assistant supporta solo Linux (o WSL).

## Licenza

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor è un progetto non ufficiale e non è affiliato né approvato da Dorna Sports o MotoGP. MotoGP, il logo MotoGP e i marchi correlati sono marchi registrati di Dorna Sports S.L.
