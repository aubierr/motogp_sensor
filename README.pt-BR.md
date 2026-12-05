# MotoGP Sensor para Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · **Português (Brasil)** · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## Sua casa no ritmo da MotoGP

**`MotoGP Sensor`** é uma integração personalizada para o [Home Assistant](https://www.home-assistant.io/) que leva a temporada da MotoGP para a sua casa inteligente: calendário e horários das sessões, classificações do campeonato, resultados das corridas e sprints, live timing e o clima no circuito.

> Este projeto é inspirado na excelente integração [F1 Sensor](https://github.com/Nicxe/f1_sensor) de [@Nicxe](https://github.com/Nicxe).

> [!IMPORTANT]
> A versão 2 foi reescrita e traz mudanças incompatíveis. Leia o [changelog](CHANGELOG.md) antes de atualizar da 1.x.

---

## Recursos

### 📅 Temporada

| Entidade | Estado | Principais atributos |
|----------|--------|----------------------|
| Próxima corrida | Nome do GP em andamento ou do próximo | `round`, circuito, país, datas, `<session>_start` para `fp1`, `practice`, `fp2`, `q1`, `q2`, `sprint`, `warm_up`, `race`, `sessions` |
| Próxima sessão | Horário de início da próxima sessão (timestamp) | `session`, `event`, `round` |
| Temporada atual | Ano da temporada | `total_events` |
| Calendário da temporada | Calendário de cada GP (dia inteiro) e das sessões do próximo GP | |
| Semana de corrida (binário) | Ligado do dia configurado até o fim do dia da corrida (pelo menos 3 h após a largada) | `window_start`, `window_end` |

Os testes (de pré-temporada e durante a temporada) são ignorados, e as etapas seguem a ordem do calendário.

### 🏆 Campeonato e resultados

| Entidade | Estado | Principais atributos |
|----------|--------|----------------------|
| Classificação de pilotos | Líder do campeonato | `standings` (pontos, vitórias e pódios em corrida e sprint) |
| Classificação de equipes | Equipe líder | `standings` |
| Classificação de construtores | Marca líder | `standings` |
| Resultados da última corrida | Nome do GP | `winner`, `results` (posição, tempo, diferença, pontos, status) |
| Resultados da última sprint | Nome do GP | igual ao anterior |

A Pulselive publica apenas o campeonato de pilotos: as classificações de equipes e de construtores são calculadas a partir de todas as classificações de Corrida e Sprint da temporada (equipe: todos os pontos de seus pilotos; construtor: piloto mais bem colocado de cada marca por corrida). Os meios pontos são mantidos.

### 📡 Live timing

| Entidade | Estado |
|----------|--------|
| Status da sessão | `not_started`, `in_progress`, `red_flag`, `delayed`, `finished`, `cancelled` (traduzidos) |
| Sessão atual | Código da sessão (`FP1`, `PR`, `Q2`, `SPR`, `RAC`, …) |
| Volta atual | Volta atual (atributo `total_laps`) |
| Tempo restante da sessão | Conforme publicado pelo live timing |
| Lista de pilotos | Número de pilotos (atributo `riders`) |
| Posições dos pilotos | Número de pilotos (`positions`: placar completo com diferenças e última volta) |
| Top três / Líder | Nome do líder |
| Volta mais rápida | *Última* volta mais rápida (aproximação: o feed não informa a melhor volta da sessão) |
| Pilotos nos boxes | Pilotos atualmente no pit lane (exceto os que abandonaram) |
| Live timing online (binário, diagnóstico) | Se o feed responde |

O live timing é consultado a cada **10 segundos** enquanto uma sessão está em andamento, sob bandeira vermelha ou atrasada, e a partir de 15 minutos antes de cada sessão programada; a cada **5 minutos** nos demais casos.

### 🌦️ Clima do circuito

Condições atuais no circuito do GP em andamento ou do próximo ([Open-Meteo](https://open-meteo.com/), sem chave de API), a previsão para o horário da largada (até 15 dias antes) e as condições e a temperatura oficiais da pista na última sessão.

### 🙈 Modo sem spoilers

Um interruptor que congela as classificações, os resultados e a classificação ao vivo (líder, top três, posições, volta mais rápida, pilotos nos boxes) no estado atual, para quando você assiste a uma corrida gravada. Os dados continuam sendo buscados, então desligar o interruptor atualiza tudo na hora. Após uma reinicialização com o modo ativo, essas entidades ficam indisponíveis até ele ser desligado. O calendário, o status da sessão e o clima nunca são ocultados.

### ⚙️ Gatilhos de dispositivo

`race_week_started`, `race_week_ended`, `session_in_progress`, `session_finished`, `session_red_flag`, `session_cancelled`, `session_delayed`, `live_timing_online`, `live_timing_offline`

---

## Instalação

Requer Home Assistant **2025.1** ou mais recente.

### HACS (recomendado)

[![Abra sua instância do Home Assistant e abra um repositório na Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### Manual

1. Copie a pasta `custom_components/motogp_sensor` para o diretório `custom_components` do HA
2. Reinicie o Home Assistant

## Configuração

[![Abra sua instância do Home Assistant e comece a configurar uma nova integração.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

Ou vá em **Configurações → Dispositivos e serviços → Adicionar integração → MotoGP Sensor** e escolha quando a semana de corrida começa:

| Opção | A semana de corrida liga |
|-------|--------------------------|
| Segunda-feira da semana do GP (padrão) | Segunda-feira às 00:00 da semana do GP |
| Domingo antes da semana do GP | No dia anterior |
| Primeiro dia do GP | No primeiro dia do GP (somente fim de semana de corrida) |

Altere depois em **Configurar** na integração. As entidades de que você não precisa podem ser desativadas nas configurações da entidade.

## Idiomas

Os nomes das entidades, os estados, a janela de configuração e os gatilhos de dispositivo seguem o idioma do Home Assistant:
alemão, chinês simplificado, dinamarquês, espanhol, francês, holandês, húngaro, indonésio, inglês, italiano, japonês, norueguês (bokmål), polonês, português, português (Brasil), russo, sueco, tailandês, tcheco e ucraniano. Correções de falantes nativos são bem-vindas.

## Fontes de dados

| Fonte | Usada para |
|-------|------------|
| `api.motogp.pulselive.com/motogp/v1` | Temporadas, eventos, sessões, classificações, resultados, live timing |
| `api.open-meteo.com` | Clima |

Atualização: calendário a cada 6 h (30 min durante um GP), resultados a cada 6 h (15 min do primeiro dia de um GP até o dia seguinte), clima a cada 30 min. Requisições com falha são repetidas após 5 minutos.

## Desenvolvimento

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

Os testes usam respostas reais da API salvas em `tests/fixtures`. O ambiente de testes do Home Assistant só funciona no Linux (ou WSL).

## Licença

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor é um projeto não oficial e não é afiliado nem endossado pela Dorna Sports ou pela MotoGP. MotoGP, o logotipo da MotoGP e as marcas relacionadas são marcas registradas da Dorna Sports S.L.
