# MotoGP Sensor para Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · **Português** · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## A sua casa, ao ritmo do MotoGP

**`MotoGP Sensor`** é uma integração personalizada para o [Home Assistant](https://www.home-assistant.io/) que traz a temporada de MotoGP para a sua casa inteligente: calendário e horários das sessões, classificações do campeonato, resultados das corridas e sprints, live timing e o tempo no circuito.

> Este projeto é inspirado na excelente integração [F1 Sensor](https://github.com/Nicxe/f1_sensor) de [@Nicxe](https://github.com/Nicxe).

> [!IMPORTANT]
> A versão 2 é uma reescrita com alterações incompatíveis. Leia o [changelog](CHANGELOG.md) antes de atualizar a partir da 1.x.

---

## Funcionalidades

### 📅 Temporada

| Entidade | Estado | Atributos principais |
|----------|--------|----------------------|
| Próxima corrida | Nome do GP em curso ou do próximo | `round`, circuito, país, datas, `<session>_start` para `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Próxima sessão | Hora de início da próxima sessão (carimbo temporal) | `session`, `event`, `round` |
| Temporada atual | Ano da temporada | `total_events` |
| Calendário da temporada | Calendário de cada GP (dia inteiro) e das sessões do próximo GP | |
| Semana de corrida (binário) | Ligado desde o dia configurado até ao fim do dia da corrida (pelo menos 3 h após a partida) | `window_start`, `window_end` |

Os testes (de pré-temporada e durante a temporada) são ignorados, e as rondas seguem a ordem do calendário.

### 🏆 Campeonato e resultados

| Entidade | Estado | Atributos principais |
|----------|--------|----------------------|
| Classificação de pilotos | Líder do campeonato | `standings` (pontos, vitórias e pódios em corrida e sprint) |
| Classificação de equipas | Equipa líder | `standings` |
| Classificação de construtores | Marca líder | `standings` |
| Resultados da última corrida | Nome do GP | `winner`, `results` (posição, tempo, diferença, pontos, estado) |
| Resultados do último sprint | Nome do GP | igual ao anterior |

A Pulselive só publica o campeonato de pilotos: as classificações de equipas e de construtores são calculadas a partir de todas as classificações de Corrida e Sprint da temporada (equipa: todos os pontos dos seus pilotos; construtor: piloto mais bem classificado de cada marca por corrida). Os meios pontos são mantidos.

### 📡 Live timing

| Entidade | Estado |
|----------|--------|
| Estado da sessão | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (traduzidos) |
| Sessão atual | Código da sessão (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Volta atual | Volta atual (atributo `total_laps`) |
| Tempo restante da sessão | Tal como publicado pelo live timing |
| Lista de pilotos | Número de pilotos (atributo `riders`) |
| Posições dos pilotos | Número de pilotos (`positions`: tabela completa com diferenças e última volta) |
| Top três / Líder | Nome do líder |
| Volta mais rápida | *Última* volta mais rápida (aproximação: o feed não indica a melhor volta da sessão) |
| Pilotos nas boxes | Pilotos atualmente no pit lane (excluindo os desistentes) |
| Live timing online (binário, diagnóstico) | Se o feed responde |

O live timing é consultado a cada **10 segundos** enquanto uma sessão decorre, está sob bandeira vermelha ou atrasada, e a partir de 15 minutos antes de cada sessão agendada; a cada **5 minutos** nos restantes casos.

### 🌦️ Meteorologia do circuito

Condições atuais no circuito do GP em curso ou do próximo ([Open-Meteo](https://open-meteo.com/), sem chave de API), a previsão para a hora da partida da corrida (até 15 dias de antecedência) e o estado e a temperatura oficiais da pista na última sessão.

### 🙈 Modo sem spoilers

Um interruptor que congela as classificações, os resultados e a classificação ao vivo (líder, top três, posições, volta mais rápida, pilotos nas boxes) no estado atual, para quando vê uma corrida em diferido. Os dados continuam a ser obtidos, por isso desligar o interruptor recupera de imediato. Após um reinício com o modo ativo, essas entidades ficam indisponíveis até ser desligado. O calendário, o estado da sessão e a meteorologia nunca são ocultados.

### ⚙️ Acionadores de dispositivo

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Instalação

Requer Home Assistant **2025.1** ou mais recente.

### HACS (recomendado)

[![Abra a sua instância do Home Assistant e abra um repositório na Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Manual

1. Copie a pasta `custom_components/motogp_sensor` para o diretório `custom_components` do HA
2. Reinicie o Home Assistant

## Configuração

[![Abra a sua instância do Home Assistant e comece a configurar uma nova integração.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

Ou vá a **Definições → Dispositivos e serviços → Adicionar integração → MotoGP Sensor** e escolha quando começa a semana de corrida:

| Opção | A semana de corrida liga-se |
|-------|-----------------------------|
| Segunda-feira da semana do GP (predefinição) | Segunda-feira às 00:00 da semana do GP |
| Domingo antes da semana do GP | Na véspera |
| Primeiro dia do GP | No primeiro dia do GP (apenas fim de semana de corrida) |

Altere mais tarde com **Configurar** na integração. As entidades de que não precisa podem ser desativadas nas definições da entidade.

## Idiomas

Os nomes das entidades, os estados, a janela de configuração e os acionadores de dispositivo seguem o idioma do Home Assistant:
alemão, checo, chinês simplificado, dinamarquês, espanhol, francês, húngaro, indonésio, inglês, italiano, japonês, neerlandês, norueguês (bokmål), polaco, português, português (Brasil), russo, sueco, tailandês e ucraniano. As correções de falantes nativos são bem-vindas.

## Fontes de dados

| Fonte | Utilizada para |
|-------|----------------|
| `api.motogp.pulselive.com/motogp/v1` | Temporadas, eventos, sessões, classificações, resultados, live timing |
| `api.open-meteo.com` | Meteorologia |

Atualização: calendário a cada 6 h (30 min durante um GP), resultados a cada 6 h (15 min desde o primeiro dia de um GP até ao dia seguinte), meteorologia a cada 30 min. Os pedidos falhados são repetidos após 5 minutos.

## Desenvolvimento

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

Os testes usam respostas reais da API guardadas em `tests/fixtures`. O ambiente de testes do Home Assistant só suporta Linux (ou WSL).

## Licença

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor é um projeto não oficial e não é afiliado nem aprovado pela Dorna Sports ou pelo MotoGP. MotoGP, o logótipo MotoGP e as marcas relacionadas são marcas registadas da Dorna Sports S.L.
