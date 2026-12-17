# List item / Rank

## Overview

Favorite Artist 카드 오른쪽에 있는 **순위 리스트의 한 행**입니다.
순위 번호, 이름, 재생 수로 구성되고, 행 사이는 구분선으로 나눕니다.

| 속성 | 값 |
|---|---|
| State | `Default`, `Hover` |
| 구성 | 순위 번호 · (이름 + 재생 수) |
| 크기 | 360 × 80 (Figma 기준) |

## Role

- 순위가 있는 아티스트나 곡을 위에서부터 보여줍니다.
- **1위는 왼쪽 대표 이미지 카드**로 보여주고, 리스트는 **2위부터** 시작합니다.
- 행을 누르면 해당 아티스트 상세 화면으로 이동합니다.

## Tokens

| 항목 | 값 |
|---|---|
| 행 패딩 | 상하 `--mna-space-12` (좌우 0) |
| 번호–정보 간격 | `--mna-space-20` |
| 이름–재생 수 간격 | 0 |
| 번호 · 이름 | MNA/S2 (Poppins 20 / 500 / 1.5) · `--mna-text-primary` |
| 재생 수 | MNA/Description (Pretendard 13 / 400 / 1.5) · `--mna-text-secondary` |
| 헤드폰 아이콘 | 12px, 재생 수와의 간격 `--mna-space-4` |
| 구분선 | 각 행 하단 1px · `--mna-border-divider` |

> Hover 상태는 Figma 미리보기에서 행 배경이 조금 밝아지는 것으로 보입니다. 정확한 색과 토큰은 Figma에서 확인이 필요합니다.

## Features

- 순위 번호, 이름, 재생 수(헤드폰 아이콘 포함)를 한 행에 보여줍니다.
- 행 전체가 클릭 영역이며, Hover 상태를 제공합니다. 키보드로도 이동할 수 있도록 링크(`<a>`)나 버튼으로 만듭니다.
- **최대 4행(2–5위)** 까지만 보여주고, 더 많으면 "더보기"로 넘깁니다.
- 이름이 길면 **한 줄 말줄임(…)** 처리합니다.
- 마지막 행에도 하단 구분선을 유지합니다.

## Figma

- 컴포넌트 문서 전체: [MNA / Components](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=203-9&m=dev)
- List 섹션: [Lists](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=204-69&m=dev)
- 컴포넌트 세트(Variants): [List item / Rank](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=204-68&m=dev)
- 사용 예시(Rank list): [Example](https://www.figma.com/design/4848orVV2EHFiMaBbtFiq7/labvoid-2026-2?node-id=204-90&m=dev)
