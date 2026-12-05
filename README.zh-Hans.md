# 适用于 Home Assistant 的 MotoGP Sensor

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · **简体中文**

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)
[![Last commit](https://img.shields.io/github/last-commit/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/commits)
[![Version](https://img.shields.io/github/v/release/aubierr/motogp_sensor)](https://github.com/aubierr/motogp_sensor/releases)
[![HA Community forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-319fee?logo=home-assistant)](https://community.home-assistant.io/)

## 让你的家与 MotoGP 同步

**`MotoGP Sensor`** 是一个 [Home Assistant](https://www.home-assistant.io/) 自定义集成，把 MotoGP 赛季带进你的智能家居：赛历和赛段时间、锦标赛积分榜、正赛和冲刺赛结果、实时计时以及赛道天气。

> 本项目受 [@Nicxe](https://github.com/Nicxe) 出色的 [F1 Sensor](https://github.com/Nicxe/f1_sensor) 集成启发。

> [!IMPORTANT]
> 版本 2 经过重写，包含不兼容的变更。从 1.x 升级前请先阅读[更新日志](CHANGELOG.md)。

---

## 功能

### 📅 赛季

| 实体 | 状态 | 主要属性 |
|------|------|----------|
| 下一场比赛 | 正在进行或下一站大奖赛的名称 | `round`、赛道、国家、日期，`fp1`、`practice`、`fp2`、`q1`、`q2`、`sprint`、`warm_up`、`race` 的 `<session>_start`，`sessions` |
| 下一赛段 | 下一赛段的开始时间（时间戳） | `session`、`event`、`round` |
| 当前赛季 | 赛季年份 | `total_events` |
| 赛季日历 | 每站大奖赛（全天）以及下一站大奖赛各赛段的日历 | |
| 比赛周（二元） | 从所设置的那天开启，直到比赛日结束（至少在正赛开始 3 小时后） | `window_start`、`window_end` |

测试（季前及赛季中）会被忽略，分站按赛历顺序排列。

### 🏆 锦标赛与结果

| 实体 | 状态 | 主要属性 |
|------|------|----------|
| 车手积分榜 | 锦标赛领跑者 | `standings`（积分、正赛和冲刺赛的胜场与领奖台） |
| 车队积分榜 | 领先车队 | `standings` |
| 制造商积分榜 | 领先厂商 | `standings` |
| 上一场正赛结果 | 大奖赛名称 | `winner`、`results`（名次、用时、差距、积分、状态） |
| 上一场冲刺赛结果 | 大奖赛名称 | 同上 |

Pulselive 只发布车手锦标赛：车队和制造商积分榜根据本赛季每场正赛和冲刺赛的成绩计算得出（车队：其所有车手的积分；制造商：每场比赛中各品牌排名最高的车手）。半分会被保留。

### 📡 实时计时

| 实体 | 状态 |
|------|------|
| 赛段状态 | `not_started`、`in_progress`、`red_flag`、`delayed`、`finished`、`cancelled`（已翻译） |
| 当前赛段 | 赛段代码（`FP1`、`PR`、`Q2`、`SPR`、`RAC` 等） |
| 正赛圈数 | 当前圈数（`total_laps` 属性） |
| 赛段剩余时间 | 以实时计时发布的数据为准 |
| 车手列表 | 车手人数（`riders` 属性） |
| 车手排位 | 车手人数（`positions`：包含差距和最后一圈的完整排位表） |
| 前三名 / 领跑者 | 领跑者姓名 |
| 最快圈 | 最快的*最后一圈*（近似值：数据流不提供赛段最快圈） |
| 进站 | 当前在维修区通道内的车手（不含已退赛车手） |
| 实时计时在线（二元，诊断） | 数据流是否响应 |

当赛段进行中、红旗或延迟时，以及每个计划赛段开始前 15 分钟起，每 **10 秒**查询一次实时计时；其他时间每 **5 分钟**查询一次。

### 🌦️ 赛道天气

正在进行或下一站大奖赛赛道的当前天气（[Open-Meteo](https://open-meteo.com/)，无需 API 密钥），正赛发车时刻的天气预报（最多提前 15 天），以及最近一个赛段的官方赛道状况和赛道温度。

### 🙈 防剧透模式

一个开关，可以把积分榜、比赛结果和实时排名（领跑者、前三名、排位、最快圈、进站）冻结在当前状态，方便你延迟观看比赛。数据仍会持续获取，因此关闭开关后会立即同步到最新。在该模式开启的情况下重启后，这些实体会处于不可用状态，直到关闭该模式。日历、赛段状态和天气永远不会被隐藏。

### ⚙️ 设备触发器

`race_week_started`、`race_week_ended`、`session_in_progress`、`session_finished`、`session_red_flag`、`session_cancelled`、`session_delayed`、`live_timing_online`、`live_timing_offline`

---

## 安装

需要 Home Assistant **2025.1** 或更高版本。

### HACS（推荐）

[![打开你的 Home Assistant 实例，并在 Home Assistant Community Store 中打开一个仓库。](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aubierr&repository=motogp_sensor&category=integration)

### 手动

1. 将 `custom_components/motogp_sensor` 文件夹复制到 HA 的 `custom_components` 目录
2. 重启 Home Assistant

## 设置

[![打开你的 Home Assistant 实例并开始设置新的集成。](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=motogp_sensor)

或者前往 **设置 → 设备与服务 → 添加集成 → MotoGP Sensor**，然后选择比赛周的开始时间：

| 选项 | 比赛周开启时间 |
|------|----------------|
| 大奖赛当周的星期一（默认） | 大奖赛当周星期一 00:00 |
| 大奖赛当周前的星期日 | 前一天 |
| 大奖赛第一天 | 大奖赛第一天（仅比赛周末） |

之后可在集成上点击 **配置** 进行更改。不需要的实体可以在实体设置中禁用。

## 语言

实体名称、状态、设置对话框和设备触发器会跟随 Home Assistant 的语言：
英语、丹麦语、德语、俄语、法语、荷兰语、捷克语、葡萄牙语、葡萄牙语（巴西）、日语、瑞典语、泰语、乌克兰语、西班牙语、匈牙利语、意大利语、印度尼西亚语、波兰语、挪威语（书面挪威语）和简体中文。欢迎母语人士提供更正。

## 数据来源

| 来源 | 用途 |
|------|------|
| `api.motogp.pulselive.com/motogp/v1` | 赛季、赛事、赛段、积分榜、成绩、实时计时 |
| `api.open-meteo.com` | 天气 |

刷新频率：赛程每 6 小时（大奖赛期间每 30 分钟），结果每 6 小时（从大奖赛第一天到次日每 15 分钟），天气每 30 分钟。失败的请求会在 5 分钟后重试。

## 开发

```bash
pip install -r requirements_test.txt
pytest
ruff check . && ruff format --check .
```

测试使用保存在 `tests/fixtures` 中的真实 API 响应。Home Assistant 测试框架仅支持 Linux（或 WSL）。

## 许可证

[MIT](LICENSE)

---

> [!NOTE]
> MotoGP Sensor 是一个非官方项目，与 Dorna Sports 或 MotoGP 无关，也未获得其认可。MotoGP、MotoGP 标志及相关标识是 Dorna Sports S.L. 的商标。
