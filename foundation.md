# MNA Foundations

음악 감상 기록 대시보드의 디자인 기초 토큰입니다.
출처: Figma `labvoid-2026-2` › **MNA / Foundations** (node `201:9`)

- 토큰 접두사는 `--mna-` 입니다.
- 대시보드는 **다크 모드 전용**이라 모드는 Dark 하나입니다.
- 색은 **Primitives(원시값)** 와 **Semantic(용도)** 두 단계로 나눕니다. **컴포넌트에는 Semantic 토큰만 쓰고, Primitives는 직접 쓰지 않습니다.**

---

## 1. Colors

### 1.1 Primitives

| 토큰 | 값 |
|---|---|
| `--mna-navy-950` | `#0C0E26` |
| `--mna-navy-800` | `#1A1C29` |
| `--mna-slate-700` | `#2D2F3D` |
| `--mna-gray-500` | `#696969` |
| `--mna-gray-400` | `#7A7D8F` |
| `--mna-gray-300` | `#C3C3C5` |
| `--mna-gray-200` | `#D9D9D9` |
| `--mna-white` | `#FEFEFE` |
| `--mna-mint-400` | `#5CFFD6` |
| `--mna-mint-700` | `#00AE83` |
| `--mna-purple-500` | `#6158C1` |
| `--mna-magenta-500` | `#FF00FF` |
| `--mna-yellow-300` | `#FFE367` |
| `--mna-lime-400` | `#D8FF3E` |

### 1.2 Semantic — Background

| 토큰 | 참조 | 용도 |
|---|---|---|
| `--mna-bg-page` | navy-950 | 페이지 배경 |
| `--mna-bg-surface` | slate-700 | 카드 표면 |
| `--mna-bg-surface-inverse` | white | 밝은 카드, 아이콘 버튼 |
| `--mna-bg-surface-muted` | gray-200 | 비활성화(Disabled) 아이콘 버튼 *(Figma에 새로 추가)* |
| `--mna-bg-accent` | mint-400 | Primary 버튼 |
| `--mna-bg-accent-pressed` | mint-700 | Primary 버튼 Pressed *(코드에서 추가)* |
| `--mna-bg-dim` | black 40% | 이미지 위 딤드 (Hero 배경) *(코드에서 추가)* |
| `--mna-bg-dim-strong` | black 50% | 이미지 위 · 텍스트 아래 딤드 (Favorite Artist 1위) *(코드에서 추가)* |

> **`bg/surface-muted` 확인 필요**: Figma 견본의 설명은 `white`인데 실제 칠은 `#D9D9D9`(gray-200)이고, 아직 변수로 등록되지 않은 견본입니다. 여기서는 실제 색인 gray-200으로 적었습니다. 또 Button 컴포넌트의 Icon / Disabled는 아직 이 토큰 대신 `bg/surface-inverse` + 불투명도 40%를 씁니다.

### 1.3 Semantic — Text & Icon

| 토큰 | 참조 | 용도 |
|---|---|---|
| `--mna-text-primary` | white | 제목, 본문 |
| `--mna-text-secondary` | gray-200 | 부제, 라벨 |
| `--mna-text-tertiary` | gray-300 | 보조 설명 |
| `--mna-text-muted` | gray-500 | 비활성, 퍼센트 |
| `--mna-text-accent` | mint-400 | 강조 수치, 로고 |
| `--mna-text-positive` | mint-700 | 증가 표시 |
| `--mna-text-on-accent` | navy-950 | Primary 버튼 라벨 |
| `--mna-text-on-light` | navy-800 | 밝은 카드 제목 |
| `--mna-text-on-light-secondary` | gray-400 | 밝은 카드 부제 |
| `--mna-icon-accent` | mint-700 | 하트, 캐럿 아이콘 |

### 1.4 Semantic — Border

| 토큰 | 참조 | 용도 |
|---|---|---|
| `--mna-border-divider` | gray-500 | 리스트 구분선 (1px) |

### 1.5 Semantic — Chart

| 토큰 | 참조 | 용도 |
|---|---|---|
| `--mna-chart-1` | mint-400 | 시리즈 1 |
| `--mna-chart-2` | purple-500 | 시리즈 2 |
| `--mna-chart-3` | yellow-300 | 시리즈 3 |
| `--mna-chart-4` | magenta-500 | 시리즈 4 |
| `--mna-chart-5` | lime-400 | 시리즈 5 |
| `--mna-chart-bar-inactive` | gray-500 | 지난 요일 막대 |
| `--mna-chart-bar-active` | mint-400 | 오늘 막대 |

시리즈 색은 1→5 순서대로 배정합니다.

### 1.6 Gradient (Paint style)

| 스타일 | 값 | 용도 |
|---|---|---|
| `MNA/Gradient/Hero` | purple-500 → mint-400 | **Hero 영역 배경에만** 사용 |

> 방향은 Figma 미리보기 기준 왼쪽 → 오른쪽으로 보입니다. 정확한 각도와 색 정지점은 Figma에서 확인이 필요합니다.

---

## 2. Radius

원본 대시보드의 17.6 / 18 / 19.8 / 20px 값을 20px 하나로 통일했습니다.

| 토큰 | 값 | 용도 |
|---|---|---|
| `--mna-radius-md` | 20px | 카드, 앨범 아트, 아티스트 이미지 |
| `--mna-radius-lg` | 24px | 하단 Music Report 시트 (상단 모서리만) |
| `--mna-radius-full` | 999px | 버튼, 배지, 막대 차트 상단 (알약형) |

높이가 고정된 요소(버튼, 배지)는 `full`을 씁니다.

---

## 3. Typography

타이포그래피는 **7단계(H1–H3, S1–S2, Body, Description)** 로만 씁니다.
단계마다 크기·무게·자간을 변수로 정의했고(`MNA/Typography` 컬렉션), 텍스트 스타일(`MNA/H1` 등)이 이 변수에 연결돼 있어 **변수 값만 바꾸면 전체에 반영**됩니다.
**행간은 H1만 130% (`1.3`), 나머지 단계는 150% (`1.5`)** 입니다. 큰 제목은 행간이 넓으면 위아래 여백이 커 보여서 H1만 좁혔습니다.

| Level | Size | Weight | Letter spacing | 쓰임 (원본 값 → 정리) | Sample |
|---|---|---|---|---|---|
| **H1**<br>`type/h1/*` | 64px | Medium (500) | -2% (-1.28px) | Hero 곡 제목 (64) | Song Title |
| **H2**<br>`type/h2/*` | 48px | Medium (500) | -1.5% (-0.72px) | KPI 숫자 (48) | 42h 18m |
| **H3**<br>`type/h3/*` | 32px | Medium (500) | -1% (-0.32px) | 대표 아티스트 (32), Hero 아티스트 (40 → 32) | Artist |
| **S1**<br>`type/s1/*` | 22px | Medium (500) | 0 | 카드 제목 (22), 버튼 라벨 (24 → 22) | Total Listening time |
| **S2**<br>`type/s2/*` | 20px | Medium (500) | 0 | 섹션 라벨·메뉴·리스트 이름 (20), 로고 (19.2 → 20) | Music Report |
| **Body**<br>`type/body/*` | 16px | Regular (400) | 0 | 보조 설명·차트 축·범례 (16) | from last month · 장르 |
| **Description**<br>`type/description/*` | 13px | Regular (400) | 0 | 카드 부제 (13.2 → 13), 배지·차트 값·재생 수 (12 → 13) | 이번 달 총 감상 시간 |

### 텍스트 스타일 ↔ 폰트

| 텍스트 스타일 | 폰트 | CSS 클래스 |
|---|---|---|
| `MNA/H1` `MNA/H2` `MNA/H3` `MNA/S1` `MNA/S2` | Poppins Medium | `.mna-type-h1` … `.mna-type-s2` |
| `MNA/Body` `MNA/Description` | Pretendard Regular | `.mna-type-body`, `.mna-type-description` |

> Figma에서는 Pretendard를 불러올 수 없어 Body·Description이 **Noto Sans KR로 임시 지정**돼 있습니다. 코드에서는 Pretendard를 쓰고 Noto Sans KR을 대체 폰트로 둡니다.

### 변수 (`MNA/Typography` 컬렉션)

| 변수 | H1 | H2 | H3 | S1 | S2 | Body | Description |
|---|---|---|---|---|---|---|---|
| `--mna-type-{level}-size` | 64 | 48 | 32 | 22 | 20 | 16 | 13 |
| `--mna-type-{level}-weight` | 500 | 500 | 500 | 500 | 500 | 400 | 400 |
| `--mna-type-{level}-letter-spacing` | -1.28 | -0.72 | -0.32 | 0 | 0 | 0 | 0 |
| 행간 (line-height) | 1.3 (`--mna-type-h1-line-height`) | 1.5 | 1.5 | 1.5 | 1.5 | 1.5 | 1.5 |

(level = `h1` `h2` `h3` `s1` `s2` `body` `description`, 단위 px)

### 규칙

- **H1은 화면당 1번(Hero 곡 제목)만** 씁니다. **H2는 KPI 숫자 전용**입니다.
- **H1–S2는 Poppins**, **Body·Description은 Pretendard**(한글)를 씁니다.
- **자간은 큰 제목일수록 좁힙니다** (H1 -2%, H2 -1.5%, H3 -1%). S1 이하는 0입니다.
  - 원본 대시보드는 모두 0%였으니, 원본과 똑같이 하려면 letter-spacing 변수 3개(H1–H3)를 0으로 바꾸면 됩니다.
- **무게는 두 가지만** 씁니다: 제목 계열 Medium(500), 본문 계열 Regular(400).
- **로고(MNA)는 텍스트 스타일이 아닌 브랜드 에셋**으로 다룹니다. 현재 S2로 맞춰 두었고, 원본은 SemiBold였습니다.

---

## 4. Spacing & Padding

간격은 **4의 배수 스케일(4–60)** 로 정리했습니다. 원본의 10px·30px 간격은 가장 가까운 12·32로 맞춥니다.

### 4.1 Scale

| 토큰 | 값 | 대표 쓰임 |
|---|---|---|
| `--mna-space-4` | 4px | 배지 안의 아이콘–텍스트 간격 |
| `--mna-space-8` | 8px | 배지 좌우 패딩, 차트 막대 그룹 |
| `--mna-space-12` | 12px | 리스트 행 상하 패딩, 막대 간격 |
| `--mna-space-16` | 16px | 막대–요일 라벨 |
| `--mna-space-20` | 20px | 카드 좌우 패딩, 리스트 번호–텍스트 |
| `--mna-space-24` | 24px | 버튼 사이, 카드 사이, 메뉴 사이 |
| `--mna-space-28` | 28px | 카드 상하 패딩 |
| `--mna-space-32` | 32px | Primary 버튼 좌우, 카드 행 사이 |
| `--mna-space-40` | 40px | 상단 바 상하 패딩 |
| `--mna-space-60` | 60px | 페이지 좌우 여백, 로고–메뉴 |

> Figma 문서에 스케일로 정의돼 있지만 변수로 연결된 값은 아닙니다. 토큰 이름 `--mna-space-*`는 코드에서 쓰기 위해 붙인 이름입니다.

### 4.2 Padding presets

| 컴포넌트 | 패딩 (상·우·하·좌) | 토큰 | 비고 |
|---|---|---|---|
| Top bar | 40 · 60 · 40 · 60 | space-40 · space-60 | 높이 108, 로고–메뉴 60, 메뉴 사이 24 |
| Card | 28 · 20 · 28 · 20 | space-28 · space-20 | 모든 리포트 카드 공통 |
| Button / Primary L | 12 · 32 · 12 · 32 | space-12 · space-32 | 높이 60 |
| Button / Icon L | 18 (정사각) | — | 60×60, 아이콘 24 |
| Badge / Trend | 0 · 8 · 0 · 8 | space-8 | 높이 24, 아이콘–텍스트 4 |
| List item / Rank | 12 · 0 · 12 · 0 | space-12 | 번호–텍스트 20, 하단 구분선 1px |
| Page | 0 · 60 · 0 · 60 | space-60 | 콘텐츠 폭 1320 (화면 폭 1440 기준) |

### 레이아웃 폭 (고정)

- 대시보드는 **반응형이 아닌 고정 레이아웃**입니다. 페이지 폭은 `--mna-page-width: 1440px`이고, 콘텐츠 폭은 1320(좌우 `space-60`)입니다.
- 창이 1440보다 좁으면 가로 스크롤이 생기고, 넓으면 페이지가 가운데에 놓입니다.
- 카드와 이미지 폭도 Figma 값으로 고정합니다: 1행 382 · 432 · 458, 2행 488 · 808, Hero 앨범 커버 432 × 432, Favorite 1위 이미지 307, 요일 막대 42.
- 카드 높이: 1행 370, 2행(Genre distribution · Favorite Artist) 440 (도넛–범례 간격 32를 담기 위해 424에서 늘림).

---

## 5. CSS 변수

```css
:root {
  /* ---------- Primitives ---------- */
  --mna-navy-950: #0c0e26;
  --mna-navy-800: #1a1c29;
  --mna-slate-700: #2d2f3d;
  --mna-gray-500: #696969;
  --mna-gray-400: #7a7d8f;
  --mna-gray-300: #c3c3c5;
  --mna-gray-200: #d9d9d9;
  --mna-white: #fefefe;
  --mna-mint-400: #5cffd6;
  --mna-mint-700: #00ae83;
  --mna-purple-500: #6158c1;
  --mna-magenta-500: #ff00ff;
  --mna-yellow-300: #ffe367;
  --mna-lime-400: #d8ff3e;

  /* ---------- Semantic: Background ---------- */
  --mna-bg-page: var(--mna-navy-950);
  --mna-bg-surface: var(--mna-slate-700);
  --mna-bg-surface-inverse: var(--mna-white);
  --mna-bg-surface-muted: var(--mna-gray-200);
  --mna-bg-accent: var(--mna-mint-400);
  --mna-bg-accent-pressed: var(--mna-mint-700);
  --mna-bg-dim: rgba(0, 0, 0, 0.4);
  --mna-bg-dim-strong: rgba(0, 0, 0, 0.5);

  /* ---------- Semantic: Text & Icon ---------- */
  --mna-text-primary: var(--mna-white);
  --mna-text-secondary: var(--mna-gray-200);
  --mna-text-tertiary: var(--mna-gray-300);
  --mna-text-muted: var(--mna-gray-500);
  --mna-text-accent: var(--mna-mint-400);
  --mna-text-positive: var(--mna-mint-700);
  --mna-text-on-accent: var(--mna-navy-950);
  --mna-text-on-light: var(--mna-navy-800);
  --mna-text-on-light-secondary: var(--mna-gray-400);
  --mna-icon-accent: var(--mna-mint-700);

  /* ---------- Semantic: Border ---------- */
  --mna-border-divider: var(--mna-gray-500);

  /* ---------- Semantic: Chart ---------- */
  --mna-chart-1: var(--mna-mint-400);
  --mna-chart-2: var(--mna-purple-500);
  --mna-chart-3: var(--mna-yellow-300);
  --mna-chart-4: var(--mna-magenta-500);
  --mna-chart-5: var(--mna-lime-400);
  --mna-chart-bar-inactive: var(--mna-gray-500);
  --mna-chart-bar-active: var(--mna-mint-400);

  /* ---------- Gradient ---------- */
  --mna-gradient-hero: linear-gradient(90deg, var(--mna-purple-500), var(--mna-mint-400));

  /* ---------- Radius ---------- */
  --mna-radius-md: 20px;
  --mna-radius-lg: 24px;
  --mna-radius-full: 999px;

  /* ---------- Typography ---------- */
  --mna-font-display: "Poppins", sans-serif;
  --mna-font-text: "Pretendard", "Noto Sans KR", sans-serif;
  --mna-line-height: 1.5;

  --mna-type-h1-size: 64px;
  --mna-type-h1-weight: 500;
  --mna-type-h1-letter-spacing: -1.28px;
  --mna-type-h1-line-height: 1.3;

  --mna-type-h2-size: 48px;
  --mna-type-h2-weight: 500;
  --mna-type-h2-letter-spacing: -0.72px;

  --mna-type-h3-size: 32px;
  --mna-type-h3-weight: 500;
  --mna-type-h3-letter-spacing: -0.32px;

  --mna-type-s1-size: 22px;
  --mna-type-s1-weight: 500;
  --mna-type-s1-letter-spacing: 0;

  --mna-type-s2-size: 20px;
  --mna-type-s2-weight: 500;
  --mna-type-s2-letter-spacing: 0;

  --mna-type-body-size: 16px;
  --mna-type-body-weight: 400;
  --mna-type-body-letter-spacing: 0;

  --mna-type-description-size: 13px;
  --mna-type-description-weight: 400;
  --mna-type-description-letter-spacing: 0;

  /* ---------- Spacing ---------- */
  --mna-page-width: 1440px;
  --mna-space-4: 4px;
  --mna-space-8: 8px;
  --mna-space-12: 12px;
  --mna-space-16: 16px;
  --mna-space-20: 20px;
  --mna-space-24: 24px;
  --mna-space-28: 28px;
  --mna-space-32: 32px;
  --mna-space-40: 40px;
  --mna-space-60: 60px;
}
```
