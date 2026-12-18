# Card

## Overview

Music Report 영역의 모든 위젯(총 감상 시간, 요일별 차트, 장르, 아티스트)을 담는 카드입니다.
위쪽 **헤더(제목·부제)는 고정**이고, 아래 **콘텐츠 슬롯**에 위젯 내용을 넣습니다.

| 속성 | 값 |
|---|---|
| Type | `Dark`, `Light` |
| 구성 | Header (제목 + 부제) + Content slot |

## Role

- **Dark**: 기본 리포트 카드입니다. 수치, 차트, 리스트를 담습니다.
- **Light**: 이미지나 캐릭터처럼 시각 요소가 주인공인 카드(예: Listener card)에 씁니다. **한 행에 1개까지만** 둡니다.

## Tokens

| 항목 | Dark | Light |
|---|---|---|
| 배경 | `--mna-bg-surface` | `--mna-bg-surface-inverse` |
| 제목 색 | `--mna-text-primary` | `--mna-text-on-light` |
| 부제 색 | `--mna-text-secondary` | `--mna-text-on-light-secondary` |

| 항목 | 값 (공통) |
|---|---|
| 패딩 | 상하 `--mna-space-28` · 좌우 `--mna-space-20` |
| 모서리 | `--mna-radius-md` (20) |
| 헤더–콘텐츠 간격 | `--mna-space-24` |
| 제목 | MNA/S1 (Poppins 22 / 500 / 1.5) |
| 부제 | MNA/Description (Pretendard 13 / 400 / 1.5) |
| KPI 숫자 | MNA/H2 (Poppins 48 / 500) · `--mna-text-accent`, 카드 하단 정렬 |

> Dark 카드 부제 색은 Figma 미리보기 기준으로 `text/secondary`로 적었습니다. Figma에서 한 번 확인이 필요합니다.

**Listener card (예외)**

캐릭터 이미지가 카드를 가득 채우는 Light 카드라서, 헤더는 이미지 위에 놓입니다.

| 항목 | 값 |
|---|---|
| 헤더 | 다른 카드와 같음: 제목(MNA/S1, 캐릭터 이름) 위 · 부제(MNA/Description) 아래 |
| 제목 / 부제 색 | `--mna-text-primary` / `--mna-text-secondary` (Dark 카드와 같은 쌍) |
| 딤드 | 카드 위쪽 160px, `--mna-bg-dim-strong`(검정 50%) → 아래로 투명. 이미지 위 · 글자 아래 |
| 헤더 오른쪽 버튼 | [Button](button.md) Icon S(다운로드), 배경 `--mna-bg-surface` · 아이콘 `--mna-text-primary`(`#FEFEFE`). Hover 때는 배경 `--mna-bg-surface-muted` · 아이콘 원래 색 |

**배치 (카드 그리드)**

- 카드 사이 간격: 가로 `--mna-space-24`, 세로 `--mna-space-32`
- 같은 행에 있는 카드는 높이를 맞춥니다.

## Features

- 제목과 부제로 위젯이 무엇을 보여주는지 설명하고, 콘텐츠 슬롯에 아무 위젯이나 넣을 수 있습니다.
- 부제는 **한 줄로 끝나는 길이**로 씁니다.
- 텍스트 색은 배경에 맞는 토큰 쌍만 씁니다 (Dark ↔ `text/*`, Light ↔ `text/on-light*`).
- **카드 안에 다시 카드를 넣지 않습니다.**
- 이미지가 카드를 가득 채울 때는 이미지도 같은 `--mna-radius-md`로 잘라냅니다.
- KPI 숫자를 넣는 카드는 숫자를 카드 하단에 정렬합니다. 증감은 [Badge](badge.md)로 숫자 아래에 붙입니다.

## Figma

- 컴포넌트 문서 전체: [MNA / Components](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-9&m=dev)
- Card 섹션: [Card](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=204-33&m=dev)
- 컴포넌트 세트(Variants): [Card](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=204-32&m=dev)
