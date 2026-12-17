# Button

## Overview

Hero 영역에서 곡 재생과 좋아요에 쓰는 버튼입니다.
타입은 텍스트 라벨이 있는 **Primary**와 아이콘만 있는 **Icon** 두 가지이고, 상태는 4가지(Default / Hover / Pressed / Disabled)입니다.

| 속성 | 값 |
|---|---|
| Type | `Primary`, `Icon` |
| State | `Default`, `Hover`, `Pressed`, `Disabled` |

## Role

- **Primary**: 화면의 핵심 동작(재생) 하나를 실행합니다. **한 화면 영역에 1개만** 둡니다.
- **Icon**: 보조 동작(좋아요, 공유 등)을 아이콘 하나로 실행합니다. Primary 오른쪽에 붙여 씁니다.

## Tokens

| 항목 | Primary | Icon |
|---|---|---|
| 크기 | 높이 60 고정, 너비는 라벨에 맞춤 | 60 × 60 정사각 |
| 모서리 | `--mna-radius-full` | `--mna-radius-full` |
| 패딩 | 상하 `--mna-space-12` · 좌우 `--mna-space-32` | 18 (정사각) |
| 배경 | `--mna-bg-accent` | `--mna-bg-surface-inverse` |
| 라벨 / 아이콘 색 | `--mna-text-on-accent` | `--mna-icon-accent` |
| 타이포 | MNA/S1 (Poppins 22 / 500 / 1.5) | — |
| 아이콘 크기 | — | 24px |

**상태별 변화**

| 상태 | 표현 |
|---|---|
| Default | 기본 |
| Hover | 배경 불투명도 85% |
| Pressed | 배경 `--mna-mint-700` |
| Disabled | 전체 불투명도 40%, 클릭할 수 없음 |

> Pressed 색은 Figma 규칙에 Primitive(`mint/700`)로 적혀 있습니다. 코드에서는 `--mna-bg-accent-pressed` 같은 Semantic 토큰을 추가해서 쓰는 것을 권장합니다 ([foundation.md](../foundation.md)의 "컴포넌트에는 Semantic만" 규칙).

**배치**

- 버튼 사이 간격: `--mna-space-24`
- 순서: Primary가 항상 왼쪽, Icon이 오른쪽

## Features

- 클릭하면 해당 동작(재생, 좋아요 등)을 실행합니다.
- Hover, Pressed, Disabled 상태를 시각적으로 구분합니다.
- Disabled 상태에서는 클릭과 포커스를 막습니다 (`disabled` 속성).
- **라벨 작성 규칙**: 동사 한 단어로 짧게 씁니다 (예: `Play`, `Save`).
- Primary 배경은 `bg/accent`, 라벨은 `text/on-accent` 조합만 씁니다. 다른 색 조합은 만들지 않습니다.
- Icon 버튼은 텍스트가 없으므로 `aria-label`을 반드시 넣습니다 (예: `aria-label="좋아요"`).

## Figma

- 컴포넌트 문서 전체: [MNA / Components](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-9&m=dev)
- Button 섹션: [Button](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-31&m=dev)
- 컴포넌트 세트(Variants): [Button](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-30&m=dev)
- 사용 예시(Button group): [Example](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-53&m=dev)
