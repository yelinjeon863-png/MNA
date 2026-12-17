# Top bar

## Overview

페이지 최상단에 고정되는 바입니다.
왼쪽 **로고**와 **메뉴 항목(Nav item)** 으로 구성되고, 현재 페이지의 메뉴만 Active로 표시합니다.

| 하위 요소 | 속성 |
|---|---|
| Logo (MNA) | 브랜드 에셋 |
| Nav item | State: `Default`, `Hover`, `Active` |

## Role

- 대시보드의 주요 화면(예: 리포트, 라이브러리, 설정) 사이를 이동하는 기본 내비게이션입니다.
- 사용자가 지금 어느 화면에 있는지 알려줍니다.

## Tokens

**Top bar**

| 항목 | 값 |
|---|---|
| 폭 | 화면 전체 (1440 기준) |
| 높이 | 108 |
| 패딩 | 상하 `--mna-space-40` · 좌우 `--mna-space-60` |
| 배경 | `--mna-bg-page` |
| 로고 | MNA/S2 (Poppins 20 / 500) · `--mna-text-accent` |
| 로고–메뉴 간격 | `--mna-space-60` |
| 메뉴 사이 간격 | `--mna-space-24` |

**Nav item**

| 상태 | 라벨 색 | 표시 |
|---|---|---|
| Default | `--mna-text-primary` | — |
| Hover | `--mna-text-secondary` | — |
| Active | `--mna-text-accent` | 라벨 아래 4px 점 (`--mna-text-accent`) |

- 라벨 타이포: MNA/S2 (Poppins 20 / 500 / 1.5)

> 로고는 텍스트 스타일이 아닌 브랜드 에셋으로 다룹니다. 지금은 S2에 맞춰 두었고, 원본은 SemiBold(600)였습니다 ([foundation.md](../foundation.md) 참고).

## Features

- **로고**를 누르면 대시보드 홈으로 이동합니다.
- **메뉴**를 누르면 해당 화면으로 이동하고, 현재 위치의 메뉴를 Active로 표시합니다 (`aria-current="page"`).
- 스크롤해도 **상단에 고정**됩니다 (`position: sticky; top: 0`).
- 메뉴는 **3–5개**까지, **한 단어 라벨**로 씁니다.
- 오른쪽 영역(프로필, 검색 등)이 필요하면 메뉴 오른쪽 끝에 [Icon 버튼](button.md) 크기(60×60)로만 추가합니다.

## Figma

- 컴포넌트 문서 전체: [MNA / Components](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-9&m=dev)
- Top bar 섹션: [Top bar](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=205-72&m=dev)
- Nav item 컴포넌트 세트(Variants): [Nav item](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=205-59&m=dev)
- Top bar 컴포넌트: [Top bar](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=205-60&m=dev)
