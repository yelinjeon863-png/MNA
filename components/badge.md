# Badge / Trend

## Overview

KPI 수치 아래에서 **지난달 대비 증감**을 보여주는 배지입니다.
배지 안에는 숫자와 방향 아이콘만 넣습니다.

| 속성 | 값 |
|---|---|
| Variant | `Trend` (증가) 하나 |

## Role

- KPI 값의 변화량(예: `+20h`)을 한눈에 보여줍니다.
- 배지 오른쪽에 기준 기간 텍스트(예: `from last month`)를 붙여 함께 씁니다.

## Tokens

| 항목 | 값 |
|---|---|
| 높이 | 24 고정 |
| 좌우 패딩 | `--mna-space-8` (상하 0) |
| 아이콘–숫자 간격 | `--mna-space-4` |
| 모서리 | `--mna-radius-full` |
| 배경 | `--mna-bg-surface-inverse` |
| 숫자 | MNA/Description (Pretendard 13 / 400 / 1.5) · `--mna-text-positive` |
| 아이콘 | 12px · `--mna-text-positive` |

**배지 옆의 기준 기간 텍스트**

| 항목 | 값 |
|---|---|
| 타이포 | MNA/Body (Pretendard 16 / 400 / 1.5) |
| 색 | `--mna-text-tertiary` |
| 배지와의 간격 | 8px (`--mna-space-8`) |

## Features

- 변화량 숫자와 증가 방향 아이콘을 표시합니다.
- 숫자에는 단위를 붙입니다 (`20 h`, `12%`). 문장은 넣지 않습니다.
- **현재는 증가 상태만 정의돼 있습니다.** 감소 상태가 필요하면 색 토큰(예: `--mna-text-negative`)을 foundation에 먼저 추가한 뒤 만듭니다.
- 색만으로 증감을 전달하지 않도록 아이콘을 항상 함께 둡니다. 스크린 리더용으로 `aria-label="지난달보다 20시간 증가"`처럼 뜻을 풀어 줍니다.

## Figma

- 컴포넌트 문서 전체: [MNA / Components](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-9&m=dev)
- Badge 섹션: [Badge](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-63&m=dev)
- 컴포넌트: [Badge / Trend](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-59&m=dev)
- 사용 예시(Trend row): [Example](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-83&m=dev)
