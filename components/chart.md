# Charts

Music Report 카드 안에서 쓰는 차트입니다. 모든 차트 색은 [foundation.md](../foundation.md)의 Chart 토큰만 씁니다.

1. [Weekly listening bar](#1-weekly-listening-bar) — Listening time 카드의 요일별 막대 그래프
2. [Genre donut](#2-genre-donut) — Genre distribution 카드의 장르 도넛 그래프

---

## 1. Weekly listening bar

### Overview

Music Report의 **Listening time** 카드 안에 있는 요일별 막대 그래프입니다.
이번 주 월요일부터 일요일까지 하루하루 음악을 들은 시간을 막대 7개로 보여줍니다.

| 항목 | 내용 |
|---|---|
| 들어가는 카드 | Listening time (Card / Dark) |
| 막대 수 | 7개 (Mon – Sun) |
| 기간 | 이번 주 (월요일 시작) |

> **현재 상태: 프로토타입**
> 지금 막대 높이는 시간에 정확히 비례하지 않습니다. 값은 HTML에 고정으로 적혀 있고, 높이는 `20px + 80px × 값 / 최댓값`으로 Figma 모양에 비슷하게만 맞춰 두었습니다.
> **감상 기록 MCP를 연결하면 아래 [비례 규칙](#비례-규칙-mcp-연결-후)으로 바꿉니다.**

### Role

- 이번 주에 어느 요일에 음악을 많이 들었는지 한눈에 비교하게 합니다.
- **하이라이트 막대(`--mna-chart-bar-active` · `#5CFFD6`)로 오늘**을 표시해서, 이번 주 흐름 속에서 오늘의 위치를 보여줍니다.
- 아직 오지 않은 요일은 비워 두어, 주가 진행 중이라는 것을 보여줍니다.

### Tokens

| 항목 | 값 |
|---|---|
| 막대 영역 높이 | 100px |
| 막대 폭 | 42px (공간이 모자라면 7개가 똑같이 줄어듦) |
| 막대 사이 간격 | `--mna-space-8` |
| 값 – 막대 – 요일 간격 | `--mna-space-16` |
| 막대 모서리 | 위쪽만 `--mna-radius-full` |
| 지난 요일 막대 | `--mna-chart-bar-inactive` → `--mna-gray-500` · `#696969` |
| 오늘 막대 (하이라이트) | `--mna-chart-bar-active` → `--mna-mint-400` · `#5CFFD6` |
| 값 라벨 (예: `6h`) | MNA/Description · `--mna-text-primary` |
| 요일 라벨 (예: `Mon`) | MNA/Body · `--mna-text-primary` |

### Features

#### 요일 상태

| 상태 | 조건 | 막대 | 값 라벨 |
|---|---|---|---|
| 지난 요일 | 오늘 이전 | `--mna-chart-bar-inactive` (`#696969`), 높이 비례 | 감상 시간 (`2h`) |
| 오늘 | 오늘 날짜 | `--mna-chart-bar-active` (`#5CFFD6`), 높이 비례 | 감상 시간 (`2h`) |
| 지난 요일인데 0분 | 오늘 이전, 기록 없음 | 없음 | `0h` |
| 아직 오지 않은 요일 | 오늘 이후 | 없음 | `-` |

- "지난 요일인데 0분"과 "아직 오지 않은 요일"은 둘 다 막대가 없습니다. 라벨(`0h` / `-`)로 구분합니다.

#### 오늘 하이라이트

**`--mna-chart-bar-active` (`#5CFFD6`)로 하이라이트된 막대는 항상 "오늘"을 뜻합니다.**

- 7개 막대 중 **딱 1개**만 하이라이트합니다 (`--mna-chart-bar-active` → `--mna-mint-400` · `#5CFFD6`). 나머지 지난 요일은 `--mna-chart-bar-inactive` (→ `--mna-gray-500` · `#696969`)입니다.
- 하이라이트는 **가장 많이 들은 날이 아니라 오늘**입니다. 값의 크기와 상관없이 오늘 막대만 `--mna-chart-bar-active`를 씁니다.
- 오늘 막대 오른쪽은 모두 "아직 오지 않은 요일"이므로 비어 있습니다. 즉, 하이라이트 막대가 이번 주의 **현재 위치**를 보여줍니다.
- 오늘 아직 음악을 듣지 않았으면(0분) 막대가 없으므로, 요일 라벨은 그대로 두고 값 라벨에 `0h`만 표시합니다.
- 코드에서는 오늘 요일의 `<li>`에 `aria-current="date"`를 붙이고, 막대 색은 이 속성으로 바꿉니다. 색만으로 구분하지 않기 위해서입니다.

| 프로토타입 (지금) | MCP 연결 후 |
|---|---|
| 금요일에 `aria-current="date"`가 고정으로 붙어 있음 | MCP 데이터의 `today` 날짜에 해당하는 요일에 자동으로 붙임. 날짜가 바뀌면 하이라이트도 다음 요일로 이동 |

#### 비례 규칙 (MCP 연결 후)

막대 높이는 **그날 들은 시간에 정확히 비례**해야 합니다.

```
막대 높이(px) = 100 × (그날 감상 분) / (이번 주 최대 감상 분)
```

- **기준값**: 이번 주에 가장 많이 들은 날이 막대 영역 높이(100px)를 꽉 채웁니다.
- **최댓값이 0일 때** (이번 주 기록 없음): 모든 막대 높이는 0입니다. 0으로 나누지 않도록 처리합니다.
- **시간 단위**: 높이는 **분 단위 원본 값**으로 계산합니다. 라벨에 쓰는 반올림 값으로 계산하지 않습니다.
- **최소 높이 없음**: 비례를 지키기 위해 최소 높이를 두지 않습니다. 너무 짧아 둥근 모서리가 찌그러지면 그때 다시 정합니다.

CSS는 지금의 근사식을 아래처럼 바꾸면 됩니다 ([styles/music-report.css](../styles/music-report.css) `.week-chart__bar`).

```css
/* 지금 (프로토타입) */
height: calc(20px + 80px * var(--value) / var(--max));

/* MCP 연결 후 (비례) */
height: calc(100px * var(--value) / var(--max));
```

`--value`에는 그날 감상 분, `--max`에는 이번 주 최대 감상 분을 넣습니다. 둘 다 같은 단위(분)여야 합니다.

#### 값 라벨 표기

| 감상 시간 | 표기 |
|---|---|
| 1시간 미만 | 분 단위 (`45m`) |
| 1시간 이상 | 시간 단위, 반올림 (`2h`) |
| 0분 (지난 요일) | `0h` |
| 아직 오지 않은 요일 | `-` |

#### MCP에서 받아야 하는 데이터

연결할 감상 기록 MCP에서 아래 값을 받아 그래프를 그립니다.

```json
{
  "weekStart": "2026-12-14",
  "today": "2026-12-18",
  "days": [
    { "date": "2026-12-14", "minutes": 60 },
    { "date": "2026-12-15", "minutes": 360 },
    { "date": "2026-12-16", "minutes": 120 },
    { "date": "2026-12-17", "minutes": 300 },
    { "date": "2026-12-18", "minutes": 120 }
  ]
}
```

- `days`에는 이번 주 월요일부터 **오늘까지**의 날짜만 옵니다. 오늘 이후 날짜는 "아직 오지 않은 요일"로 그립니다.
- `days`에 없는 지난 날짜는 0분으로 봅니다.
- `today`는 하이라이트할 요일을 정합니다 ([오늘 하이라이트](#오늘-하이라이트)).
- 날짜와 '오늘'은 사용자의 현지 시간대 기준입니다.

#### 접근성

- 막대(`.week-chart__track`)는 `aria-hidden="true"`이고, 값 라벨과 요일 라벨을 텍스트로 읽게 합니다.
- 그래프 전체에 `aria-label="이번 주 요일별 감상 시간"`을 둡니다.
- 색만으로 오늘을 구분하지 않도록 `aria-current="date"`를 함께 씁니다.

### Figma

- 대시보드 화면: [Music Dashboard](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=196-6600&m=dev)
- Listening time 카드: [Listening time](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=196-6648&m=dev)
- 막대 그래프 영역: [Bars](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=196-6655&m=dev)
- 차트 색 토큰: [MNA / Foundations](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=201-9&m=dev)

---

## 2. Genre donut

### Overview

Music Report의 **Genre distribution** 카드 안에 있는 도넛 그래프입니다.
이번 달 사용자가 **선호하는 장르(많이 들은 장르)** 의 비율을 도넛 조각과 범례로 보여줍니다.

| 항목 | 내용 |
|---|---|
| 들어가는 카드 | Genre distribution (Card / Dark) |
| 조각 수 | **1 – 5개** (최대 5개) |
| 기간 | 이번 달 |
| 구성 | 도넛 그래프 + 범례 (색 점 · 장르 이름 · 비율) |

> **현재 상태: 프로토타입**
> 장르 5개(K-Pop 45%, R&B 22%, Electronic 15%, Hip-hop 10%, Indie 8%)를 HTML에 고정으로 적어 두었습니다. 감상 기록 MCP를 연결하면 아래 규칙대로 조각과 범례를 만듭니다.

### Role

- 이번 달 어떤 장르를 많이 들었는지 비율로 보여줍니다.
- 가장 많이 들은 장르가 가장 큰 조각, 가장 눈에 띄는 색(`--mna-chart-1`)이 되도록 해서 취향을 한눈에 읽게 합니다.

### Tokens

| 항목 | 값 |
|---|---|
| 도넛 지름 | 221px |
| 링 두께 | 54px (안쪽 구멍 지름 약 113px) |
| 도넛 – 범례 간격 | `--mna-space-32` |
| 범례 배치 | 한 줄에 3칸 그리드, 가로 간격 `--mna-space-12`, 세로 간격 `--mna-space-8` |
| 범례 색 점 | 16 × 16, `--mna-radius-full` |
| 색 점 – 이름 간격 | `--mna-space-12` |
| 이름 – 비율 간격 | `--mna-space-8` (Figma는 20. 긴 장르 이름이 잘리지 않도록 줄임) |
| 장르 이름 | MNA/Body · `--mna-text-secondary` (`#D9D9D9`) |
| 비율 | MNA/Body · `--mna-text-muted` (`#696969`) |

**조각 색 (순위 순서대로)**

| 순위 | 토큰 | Primitive | 색상 |
|---|---|---|---|
| 1위 | `--mna-chart-1` | `--mna-mint-400` | `#5CFFD6` |
| 2위 | `--mna-chart-2` | `--mna-purple-500` | `#6158C1` |
| 3위 | `--mna-chart-3` | `--mna-yellow-300` | `#FFE367` |
| 4위 | `--mna-chart-4` | `--mna-magenta-500` | `#FF00FF` |
| 5위 | `--mna-chart-5` | `--mna-lime-400` | `#D8FF3E` |

### Features

#### 표시 개수 (최대 5개)

- **최대 5개**까지 표시합니다. 장르가 5개를 넘으면 **많이 들은 순서로 상위 5개**만 보여줍니다.
- **5개보다 적으면 그 개수만큼만** 조각과 범례를 만듭니다. 빈 조각이나 빈 범례 칸을 남기지 않습니다.

| 장르 수 | 도넛 조각 | 범례 |
|---|---|---|
| 5개 이상 | 5개 (상위 5개) | 5개 → 3 + 2줄 |
| 4개 | 4개 | 4개 → 3 + 1줄 |
| 3개 | 3개 | 3개 → 1줄 |
| 2개 | 2개 | 2개 → 1줄 |
| 1개 | 1개 (링 전체) | 1개 |
| 0개 (기록 없음) | 그리지 않음 | "이번 달 감상 기록이 없어요" 같은 빈 상태 문구 |

- 색은 **개수와 상관없이 1위부터 `--mna-chart-1` → `--mna-chart-5` 순서**로 붙입니다. 3개면 chart-1, 2, 3만 씁니다.

#### 비율 계산

```
장르 비율(%) = 그 장르 감상 분 / (표시하는 장르들의 감상 분 합) × 100
```

- 도넛이 항상 **한 바퀴(100%)를 꽉 채우도록**, 분모는 **표시하는 장르(최대 5개)의 합**으로 합니다. 상위 5개 밖의 장르는 비율 계산에서 빠집니다.
- 범례 비율은 정수로 반올림해서 `45%`처럼 표기합니다. 반올림 때문에 합이 100이 안 되면 **1위 장르**에서 차이를 맞춥니다.
- 조각 크기는 반올림 전 값으로 그립니다.

#### 그리는 순서

- 조각은 **12시 방향에서 시작해 시계 방향**으로, **1위 → 5위** 순서로 이어 붙입니다.
- 범례도 같은 순서(1위 → 5위, 왼쪽 위부터)로 놓습니다.
- 조각 사이에 틈은 두지 않습니다.

#### 코드로 그리는 방법

도넛은 Figma 이미지를 쓰지 않고, 데이터로 SVG를 그립니다. 조각 하나는 `<circle>` 하나이며, 둘레를 100으로 놓고(`pathLength="100"`) 비율만큼 선을 칠합니다.

```html
<svg class="donut" viewBox="0 0 221 221">
  <!-- stroke-dasharray="비율 100", stroke-dashoffset="-(앞 조각들 비율의 합)" -->
  <circle class="donut__segment chart-color-1" cx="110.5" cy="110.5" r="83.5"
          pathLength="100" stroke-dasharray="45 100" stroke-dashoffset="0" />
  <circle class="donut__segment chart-color-2" cx="110.5" cy="110.5" r="83.5"
          pathLength="100" stroke-dasharray="22 100" stroke-dashoffset="-45" />
  …
</svg>
```

- `chart-color-N` 클래스가 조각과 범례 점에 같은 `--mna-chart-N` 색을 붙입니다 ([styles/music-report.css](../styles/music-report.css)).
- 장르 수가 바뀌면 `<circle>`과 범례 `<li>`의 개수만 같이 바꾸면 됩니다.

#### MCP에서 받아야 하는 데이터

```json
{
  "month": "2026-12",
  "genres": [
    { "name": "K-Pop", "minutes": 1143 },
    { "name": "R&B", "minutes": 558 },
    { "name": "Electronic", "minutes": 381 },
    { "name": "Hip-hop", "minutes": 254 },
    { "name": "Indie", "minutes": 203 }
  ]
}
```

- `genres`는 순서와 상관없이 받아도 됩니다. 화면에 그리기 전에 `minutes`가 큰 순서로 정렬하고 상위 5개를 자릅니다.
- `minutes`가 0인 장르는 표시하지 않습니다.

#### 범례 표기

- 장르 이름이 길어 칸을 넘으면 한 줄 말줄임(…) 처리합니다.
- 1440px 화면 기준으로 `Electronic` 정도 길이까지는 잘리지 않습니다.

#### 접근성

- 도넛 SVG는 `aria-hidden="true"`이고, 범례 목록이 장르와 비율을 텍스트로 읽게 합니다 (`aria-label="이번 달 장르 비율"`).
- 색만으로 장르를 구분하지 않도록 범례에 장르 이름과 비율을 항상 함께 적습니다.

### Figma

- Genre distribution 카드: [Genre distribution](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=196-6697&m=dev)
- 도넛 그래프: [Donut](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=196-6702&m=dev)
- 범례: [Legend](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=196-6708&m=dev)
- 차트 색 토큰: [MNA / Foundations](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=201-9&m=dev)
