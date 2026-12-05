# MotoGP Sensor para Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Español** · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## Tu casa, al ritmo de MotoGP

**`MotoGP Sensor`** es una integración personalizada para [Home Assistant](https://www.home-assistant.io/) que lleva la temporada de MotoGP a tu hogar inteligente: calendario y horarios de las sesiones, clasificaciones del campeonato, resultados de carreras y sprints, live timing y el tiempo en el circuito.

> Este proyecto está inspirado en la excelente integración [F1 Sensor](https://github.com/Nicxe/f1_sensor) de [@Nicxe](https://github.com/Nicxe).

> [!IMPORTANT]
> La versión 2 es una reescritura con cambios incompatibles. Lee el [changelog](CHANGELOG.md) antes de actualizar desde la 1.x.

---

## Funciones

### 📅 Temporada

| Entidad | Estado | Atributos principales |
|---------|--------|-----------------------|
| Próxima carrera | Nombre del GP en curso o del próximo | `round`, circuito, país, fechas, `<session>_start` para `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Próxima sesión | Hora de inicio de la próxima sesión (marca de tiempo) | `session`, `event`, `round` |
| Temporada actual | Año de la temporada | `total_events` |
| Calendario de la temporada | Calendario de cada GP (todo el día) y de las sesiones del próximo GP | |
| Semana de carrera (binario) | Activo desde el día configurado hasta el final del día de la carrera (al menos 3 h después de la salida) | `window_start`, `window_end` |

Los test (de pretemporada y durante la temporada) se ignoran, y las rondas siguen el orden del calendario.

### 🏆 Campeonato y resultados

| Entidad | Estado | Atributos principales |
|---------|--------|-----------------------|
| Clasificación de pilotos | Líder del campeonato | `standings` (puntos, victorias y podios en carrera y sprint) |
| Clasificación de equipos | Equipo líder | `standings` |
| Clasificación de constructores | Marca líder | `standings` |
| Resultados de la última carrera | Nombre del GP | `winner`, `results` (posición, tiempo, diferencia, puntos, estado) |
| Resultados del último sprint | Nombre del GP | igual que arriba |

Pulselive solo publica el campeonato de pilotos: las clasificaciones de equipos y constructores se calculan a partir de cada clasificación de Carrera y Sprint de la temporada (equipo: todos los puntos de sus pilotos; constructor: el piloto mejor clasificado de cada marca por carrera). Se conservan los medios puntos.

### 📡 Live timing

| Entidad | Estado |
|---------|--------|
| Estado de la sesión | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (traducidos) |
| Sesión actual | Código de la sesión (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Vuelta actual | Vuelta actual (atributo `total_laps`) |
| Tiempo restante de la sesión | Tal como lo publica el live timing |
| Lista de pilotos | Número de pilotos (atributo `riders`) |
| Posiciones de los pilotos | Número de pilotos (`positions`: tabla completa con diferencias y última vuelta) |
| Top tres / Líder | Nombre del líder |
| Vuelta rápida | *Última* vuelta más rápida (aproximación: el feed no ofrece la mejor vuelta de la sesión) |
| Pilotos en boxes | Pilotos que están en el pit lane (excluidos los retirados) |
| Live timing en línea (binario, diagnóstico) | Si el feed responde |

El live timing se consulta cada **10 segundos** mientras una sesión está en curso, con bandera roja o retrasada, y desde 15 minutos antes de cada sesión programada; cada **5 minutos** en los demás casos.

### 🌦️ Meteorología del circuito

Condiciones actuales en el circuito del GP en curso o del próximo ([Open-Meteo](https://open-meteo.com/), sin clave de API), la previsión a la hora de la salida de la carrera (hasta 15 días antes) y el estado y la temperatura oficiales de la pista en la última sesión.

### 🙈 Modo sin spoilers

Un interruptor que congela las clasificaciones, los resultados y la clasificación en directo (líder, top tres, posiciones, vuelta rápida, pilotos en boxes) en su estado actual, para ver una carrera en diferido. Los datos se siguen descargando, así que al desactivarlo se pone al día al instante. Tras un reinicio con el modo activado, esas entidades no están disponibles hasta que se desactive. El calendario, el estado de la sesión y la meteorología nunca se ocultan.

### ⚙️ Disparadores de dispositivo

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Instalación

Requiere Home Assistant **2025.1** o posterior.

### HACS (recomendado)

[![Abre tu instancia de Home Assistant y abre un repositorio dentro de la Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Manual

1. Copia la carpeta `custom_components/motogp_sensor` en el directorio `custom_components` de HA
2. Reinicia Home Assistant

## Configuración

[![Abre tu instancia de Home Assistant y empieza a configurar una nueva integración.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

O ve a **Ajustes → Dispositivos y servicios → Añadir integración → MotoGP Sensor** y elige cuándo empieza la semana de carrera:

| Opción | La semana de carrera se activa |
|--------|--------------------------------|
| Lunes de la semana del GP (predeterminado) | Lunes a las 00:00 de la semana del GP |
| Domingo anterior a la semana del GP | El día anterior |
| Primer día del GP | El primer día del GP (solo fin de semana de carrera) |

Cámbialo más tarde con **Configurar** en la integración. Las entidades que no necesites se pueden desactivar en sus ajustes.

## Idiomas

Los nombres de las entidades, los estados, el diálogo de configuración y los disparadores de dispositivo siguen el idioma de Home Assistant:
alemán, checo, chino simplificado, danés, español, francés, húngaro, indonesio, inglés, italiano, japonés, neerlandés, noruego (bokmål), polaco, portugués, portugués (Brasil), ruso, sueco, tailandés y ucraniano. Las correcciones de hablantes nativos son bienvenidas.

## Fuentes de datos

| Fuente | Se usa para |
|--------|-------------|
| `api.motogp.pulselive.com/motogp/v1` | Temporadas, eventos, sesiones, clasificaciones, resultados, live timing |
| `api.open-meteo.com` | Meteorología |

Actualización: calendario cada 6 h (30 min durante un GP), resultados cada 6 h (15 min desde el primer día de un GP hasta el día siguiente), meteorología cada 30 min. Las peticiones fallidas se reintentan a los 5 minutos.

## Desarrollo

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

Las pruebas usan respuestas reales de la API guardadas en `tests/fixtures`. El entorno de pruebas de Home Assistant solo funciona en Linux (o WSL).

## Licencia

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor es un proyecto no oficial y no está afiliado ni respaldado por Dorna Sports ni por MotoGP. MotoGP, el logotipo de MotoGP y las marcas relacionadas son marcas registradas de Dorna Sports S.L.
