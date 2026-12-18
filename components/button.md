# Button

## Overview

Hero 영역에서 곡 재생과 좋아요에 쓰는 버튼입니다.
타입은 아이콘 + 텍스트 라벨이 있는 **Primary**, 아이콘만 있는 **Icon**(60), 작은 아이콘 버튼 **Icon S**(44) 세 가지입니다.

| 속성 | 값 |
|---|---|
| Type | `Primary`, `Icon` |
| State (Primary) | `Default`, `Hover`, `Pressed`, `Pause` |
| State (Icon) | `Default`, `Hover`, `Pressed`, `Disabled` |
| State (Icon S) | `Default`, `Hover`, `Pressed` |

## Role

- **Primary**: 화면의 핵심 동작(재생) 하나를 실행합니다. **한 화면 영역에 1개만** 둡니다.
- **Icon**: 보조 동작(좋아요, 공유 등)을 아이콘 하나로 실행합니다. Primary 오른쪽에 붙여 씁니다.
- **Icon S**: 덜 중요한 부가 동작(다운로드 등)을 작은 원형 버튼으로 실행합니다. Icon 오른쪽, 그룹의 맨 끝에 둡니다. *(Figma에 새로 추가)*

## Tokens

| 항목 | Primary | Icon |
|---|---|---|
| 크기 | 높이 60 고정, 너비는 아이콘 + 라벨에 맞춤 | 60 × 60 정사각 |
| 모서리 | `--mna-radius-full` | `--mna-radius-full` |
| 패딩 | 상하 `--mna-space-12` · 좌우 `--mna-space-32` | 18 (정사각) |
| 배경 | `--mna-bg-accent` | `--mna-bg-surface-inverse` |
| 구성 | 아이콘 24px + 라벨, 간격 `--mna-space-12` | 아이콘 24px |
| 아이콘 | `fi-sr-play` ↔ `fi-sr-pause` (`assets/play.svg`, `assets/pause.svg`) | `assets/heart.svg` |
| 라벨 / 아이콘 색 | 라벨 `--mna-text-on-accent` · 아이콘은 SVG 파일 색 그대로 | `--mna-icon-accent` |
| 타이포 | MNA/S1 (Poppins 22 / 500 / 1.5) | — |

**상태별 변화**

| 상태 | 표현 |
|---|---|
| Default | 기본. Primary는 `▶ Play` |
| Hover | 배경 불투명도 85% |
| Pressed | 배경 `--mna-bg-accent-pressed` (= `--mna-mint-700` · `#00AE83`) |
| Pause (Primary) | 재생 중 상태. 아이콘 `fi-sr-pause` + 라벨 `Pause`, 배경은 Default와 같음 |
| Disabled | 전체 불투명도 40%, 클릭할 수 없음 (Figma에서는 Icon에만 있음. 코드는 두 타입 모두 지원) |

> Foundations에 비활성화 아이콘 버튼용 `bg/surface-muted`(gray-200 · `#D9D9D9`)가 새로 생겼지만, Button 컴포넌트의 Icon / Disabled는 아직 `bg/surface-inverse` + 불투명도 40%입니다. 컴포넌트가 이 토큰으로 바뀌면 코드도 맞춰 바꿉니다 ([foundation.md](../foundation.md) 1.2).

> Pressed 색은 Figma 규칙에 Primitive(`mint/700`)로 적혀 있고, Variant에는 `icon/accent`가 연결돼 있습니다(둘 다 `#00AE83`). 코드에서는 Semantic 토큰 `--mna-bg-accent-pressed`를 씁니다 ([foundation.md](../foundation.md)의 "컴포넌트에는 Semantic만" 규칙).

> **Figma와 다른 점 (확인 필요)**
> - 아이콘 색이 SVG마다 다릅니다: play `#2D2F3D`, pause `#374957`, Example의 play `#0C0E26`(= `text/on-accent`). 코드는 컴포넌트 원본(play `#2D2F3D`, pause `#374957`)을 그대로 씁니다.
> - Pause Variant는 라벨이 24px·높이 60, Default는 S1 22px·높이 57입니다. 코드는 규칙대로 **라벨 S1 22px, 높이 60 고정**으로 통일했습니다.

### Icon S (작은 아이콘 버튼) *(Figma에 새로 추가)*

| 항목 | 값 |
|---|---|
| 크기 | 44 × 44 정사각 |
| 모서리 | `--mna-radius-full` (Figma 값 86.667 → 알약형으로 정리) |
| 배경 | `--mna-bg-surface-inverse` (`#FEFEFE`) |
| 아이콘 | `fi-sr-download` 16px, 가운데 정렬 · 색 `#2D2F3D`(= slate-700) |
| 패딩 | 14 (정사각, 아이콘 16 + 14 × 2 = 44) |

| 상태 | 표현 |
|---|---|
| Default | 배경 `--mna-bg-surface-inverse` |
| Hover | 배경 `#D9D9D9` (= gray-200 · `--mna-bg-surface-muted`) |
| Pressed | 버튼 전체 불투명도 50%, 아이콘 색 `#D9D9D9` |

> **Figma 확인 필요**
> - Icon S는 아직 **컴포넌트가 아닌 일반 프레임**이고, Button 컴포넌트 세트(Variants)에 들어 있지 않습니다. 레이어 이름도 `Frame 2147240434` 등입니다.
> - 상태 라벨 행이 Primary 것(Default / Hover / Pressed / Pause)을 복사한 그대로라, 세 번째(불투명도 50%)가 **Pressed인지 Disabled인지** 분명하지 않습니다. 모양은 Disabled에 가깝습니다. 여기서는 라벨대로 Pressed로 적었습니다.
> - Hover 배경 `#D9D9D9`는 Foundations의 `bg/surface-muted`와 같은 색이지만, 그 토큰의 설명은 "비활성화 아이콘 버튼"입니다. Hover용인지 Disabled용인지 정해 주세요. 지금은 변수 연결 없이 색이 직접 칠해져 있습니다.
> - 다른 버튼의 상태 규칙(Hover 85%, Pressed mint/700, Disabled 40%)과 다릅니다.
> - 코드: `.btn--icon-s` ([styles/button.css](../styles/button.css)). Listener card 오른쪽 위 다운로드 버튼에 씁니다 (지금 보이는 캐릭터 이미지를 내려받음). **Listener card에서는 배경을 `--mna-bg-surface`(`#2D2F3D`), 아이콘을 `--mna-text-primary`(`#FEFEFE`)로 씁니다.** 어두운 배경 위 아이콘은 흰색으로 맞추고, Hover(밝은 배경)에서는 원래 아이콘 색으로 돌아갑니다 ([card.md](card.md) Listener card).

**배치**

- 버튼 사이 간격: `--mna-space-24`
- **Hero(Latest played music) 예외**: 버튼 묶음 컨테이너 패딩 `--mna-space-4`, Play(Primary) 버튼 좌우 패딩 `--mna-space-16` (기본값 32 대신). 코드: [styles/hero.css](../styles/hero.css) `.hero__actions`
- 순서: Primary → Icon → Icon S (왼쪽부터). 높이가 다르므로 세로 가운데 정렬합니다.
- 예시(Button group): `▶ Play` · 좋아요(Icon) · 다운로드(Icon S)

## Features

- 클릭하면 해당 동작(재생, 좋아요 등)을 실행합니다.
- **재생 토글 (Primary)**: 누를 때마다 `▶ Play` ↔ `⏸ Pause`로 아이콘과 라벨이 함께 바뀌고, `aria-pressed`(재생 중 `true`)로 상태를 알립니다. 아이콘은 장식이라 `alt=""`로 둡니다.
- Hover, Pressed, Disabled 상태를 시각적으로 구분합니다.
- Disabled 상태에서는 클릭과 포커스를 막습니다 (`disabled` 속성).
- **라벨 작성 규칙**: 동사 한 단어로 짧게 씁니다 (예: `Play`, `Save`).
- Primary 배경은 `bg/accent`, 라벨은 `text/on-accent` 조합만 씁니다. 다른 색 조합은 만들지 않습니다.
- Icon · Icon S 버튼은 텍스트가 없으므로 `aria-label`을 반드시 넣습니다 (예: `aria-label="좋아요"`, `aria-label="다운로드"`).

## Figma

- 컴포넌트 문서 전체: [MNA / Components](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-9&m=dev)
- Button 섹션: [Button](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-31&m=dev)
- 컴포넌트 세트(Variants): [Button](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-30&m=dev)
- 사용 예시(Button group): [Example](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-53&m=dev)
- Icon S 상태 모음: [Icon S](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=214-7128&m=dev)
