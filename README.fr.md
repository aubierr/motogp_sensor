# MotoGP Sensor pour Home Assistant

[English](README.md) · **Français** · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## Votre maison, au rythme du MotoGP

**`MotoGP Sensor`** est une intégration personnalisée pour [Home Assistant](https://www.home-assistant.io/) qui fait entrer la saison MotoGP dans votre maison connectée : calendrier et horaires des sessions, classements du championnat, résultats des courses et des sprints, live timing et météo sur le circuit.

> Ce projet s'inspire de l'excellente intégration [F1 Sensor](https://github.com/Nicxe/f1_sensor) de [@Nicxe](https://github.com/Nicxe).

> [!IMPORTANT]
> La version 2 est une réécriture avec des changements incompatibles. Lisez le [changelog](CHANGELOG.md) avant de mettre à jour depuis la 1.x.

---

## Fonctionnalités

### 📅 Saison

| Entité | État | Principaux attributs |
|--------|------|----------------------|
| Prochaine course | Nom du GP en cours ou du prochain GP | `round`, circuit, pays, dates, `<session>_start` pour `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Prochaine session | Heure de début de la prochaine session (horodatage) | `session`, `event`, `round` |
| Saison en cours | Année de la saison | `total_events` |
| Calendrier de la saison | Calendrier de chaque GP (journée entière) et des sessions du prochain GP | |
| Semaine de course (binaire) | Allumé du jour configuré jusqu'à la fin du jour de la course (au moins 3 h après le départ) | `window_start`, `window_end` |

Les essais (pré-saison et en cours de saison) sont ignorés, et les manches suivent l'ordre du calendrier.

### 🏆 Championnat et résultats

| Entité | État | Principaux attributs |
|--------|------|----------------------|
| Classement pilotes | Leader du championnat | `standings` (points, victoires et podiums en course et en sprint) |
| Classement équipes | Équipe en tête | `standings` |
| Classement constructeurs | Constructeur en tête | `standings` |
| Résultats de la dernière course | Nom du GP | `winner`, `results` (position, temps, écart, points, statut) |
| Résultats du dernier sprint | Nom du GP | idem |

Pulselive ne publie que le championnat pilotes : les classements équipes et constructeurs sont calculés à partir de chaque classement de Course et de Sprint de la saison (équipe : tous les points de ses pilotes ; constructeur : meilleur pilote classé de chaque marque par course). Les demi-points sont conservés.

### 📡 Live timing

| Entité | État |
|--------|------|
| Statut de la session | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (traduits) |
| Session en cours | Code de la session (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Tour en cours | Tour actuel (attribut `total_laps`) |
| Temps restant de la session | Tel que publié par le live timing |
| Liste des pilotes | Nombre de pilotes (attribut `riders`) |
| Positions des pilotes | Nombre de pilotes (`positions` : tableau complet avec écarts et dernier tour) |
| Top trois / Leader | Nom du leader |
| Meilleur tour | *Dernier* tour le plus rapide (approximation : le flux ne fournit pas le meilleur tour de la session) |
| Pilotes aux stands | Pilotes actuellement dans la voie des stands (pilotes abandonnés exclus) |
| Live timing en ligne (binaire, diagnostic) | Indique si le flux répond |

Le live timing est interrogé toutes les **10 secondes** pendant une session en cours, sous drapeau rouge ou retardée, et à partir de 15 minutes avant chaque session prévue ; toutes les **5 minutes** sinon.

### 🌦️ Météo du circuit

Conditions actuelles sur le circuit du GP en cours ou du prochain GP ([Open-Meteo](https://open-meteo.com/), sans clé API), prévisions à l'heure du départ de la course (jusqu'à 15 jours à l'avance), ainsi que l'état et la température officiels de la piste lors de la dernière session.

### 🙈 Mode sans spoiler

Un interrupteur qui fige les classements, les résultats et le classement en direct (leader, top trois, positions, meilleur tour, pilotes aux stands) dans leur état actuel, pour regarder une course en différé. Les données continuent d'être récupérées : désactiver l'interrupteur rattrape immédiatement le retard. Après un redémarrage avec le mode activé, ces entités sont indisponibles jusqu'à sa désactivation. Le calendrier, le statut de la session et la météo ne sont jamais masqués.

### ⚙️ Déclencheurs d'appareil

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Installation

Nécessite Home Assistant **2025.1** ou plus récent.

### HACS (recommandé)

[![Ouvrez votre instance Home Assistant et ouvrez un dépôt dans le Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Manuelle

1. Copiez le dossier `custom_components/motogp_sensor` dans le répertoire `custom_components` de HA
2. Redémarrez Home Assistant

## Configuration

[![Ouvrez votre instance Home Assistant et commencez à configurer une nouvelle intégration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

Ou allez dans **Paramètres → Appareils et services → Ajouter une intégration → MotoGP Sensor**, puis choisissez quand commence la semaine de course :

| Option | La semaine de course s'allume |
|--------|-------------------------------|
| Lundi de la semaine du GP (par défaut) | Lundi 00:00 de la semaine du GP |
| Dimanche avant la semaine du GP | La veille |
| Premier jour du GP | Le premier jour du GP (week-end de course uniquement) |

Modifiez-la plus tard avec **Configurer** sur l'intégration. Les entités dont vous n'avez pas besoin peuvent être désactivées dans leurs paramètres.

## Langues

Les noms des entités, les états, la fenêtre de configuration et les déclencheurs d'appareil suivent la langue de Home Assistant :
allemand, anglais, chinois simplifié, danois, espagnol, français, hongrois, indonésien, italien, japonais, néerlandais, norvégien (bokmål), polonais, portugais, portugais (Brésil), russe, suédois, tchèque, thaï et ukrainien. Les corrections de locuteurs natifs sont les bienvenues.

## Sources de données

| Source | Utilisée pour |
|--------|---------------|
| `api.motogp.pulselive.com/motogp/v1` | Saisons, événements, sessions, classements, résultats, live timing |
| `api.open-meteo.com` | Météo |

Rafraîchissement : calendrier toutes les 6 h (30 min pendant un GP), résultats toutes les 6 h (15 min du premier jour d'un GP jusqu'au lendemain), météo toutes les 30 min. Les requêtes en échec sont relancées après 5 minutes.

## Développement

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

Les tests utilisent de vraies réponses de l'API stockées dans `tests/fixtures`. L'environnement de test de Home Assistant ne fonctionne que sous Linux (ou WSL).

## Licence

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor est un projet non officiel, sans lien avec Dorna Sports ou MotoGP et non approuvé par eux. MotoGP, le logo MotoGP et les marques associées sont des marques déposées de Dorna Sports S.L.
