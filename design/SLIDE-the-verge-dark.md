# SLIDE.md — The Verge Dark

HTML 16:9 슬라이드 덱용 디자인 명세 · **Hazard Tape Editorial**
The Verge는 원래 다크 네이티브 (라이트 모드 없음). 디자인 자체가 "신문지 네거티브에 hazard tape를 두른" 컨셉.

> **3-tier**: `🔒 LOCKED` / `🟡 GUIDED` / `🟢 FREE`

**시그니처**: 거대 Manuka 900 industrial sans · acid-mint + ultraviolet hazard tape · 풀-새튜레이션 컬러 블록 (rave flyer timeline) · 다른 컨셉과 정반대인 **maximalist** 톤

> "Serious enough to cover a congressional hearing, loud enough to review a synthesizer."

---

## 🔒 LOCKED — 절대 변경 불가

### 색상 토큰 (Newsprint Negative Dark, WCAG AAA)

**Surface (베이스)**
| 역할 | Hex | Contrast |
|------|-----|------|
| Canvas | `#131313` | — (almost-black, warm — 순흑 `#000000` 아님. 신문지 네거티브 느낌) |
| Surface | `#1F1F1F` | — (카드·StoryStream tile 베이스) |
| Surface Elevated | `#2A2A2A` | — (호버) |
| Primary Text | `#FAFAFA` | **17.6:1 ✓ AAA** |
| Secondary Text | `#B5B5B5` | **8.2:1 ✓ AAA** |
| Tertiary Text | `#7A7A7A` | **4.6:1 ✓ AA Large** |
| Hairline | `rgba(255,255,255,0.12)` | — |

**Hazard 액센트 (시그니처 — slogan, 인덱스, key 모먼트)**
| 이름 | Hex | Contrast vs Canvas | 용도 |
|------|-----|--------|------|
| Acid Mint | `#3CFFD0` | **15.8:1 ✓ AAA** | Primary 하이라이트·CTA·키 단어 |
| Ultraviolet | `#5200FF` | **3.2:1** (큰 텍스트만) | 두 번째 hazard 컬러·디바이더 |

**Story Tile 컬러 블록 (풀블리드 슬라이드 배경으로만, 1장 1색)**
| 이름 | Hex | 텍스트 색 |
|------|-----|---------|
| Tile Mint | `#3CFFD0` | `#131313` (검정) |
| Tile Purple | `#5200FF` | `#FAFAFA` (흰색) |
| Tile Yellow | `#FFEC3D` | `#131313` |
| Tile Pink | `#FF3DC8` | `#131313` |
| Tile Orange | `#FF6B1F` | `#131313` |

**원칙**: Hazard 액센트는 hazard tape처럼 — 멀리서 봐도 즉시 보여야 함. UI 장식용 X, 강조용 O. Story tile은 풀블리드 슬라이드 배경으로만.

### 폰트
- **Display (필수, 시그니처)**: `Manuka` 900 (Klim Type Foundry, 유료)
- **Display 폴백**: `Druk Wide Heavy` → `Archivo Black` → `Anton` → `Inter Variable` weight 900 + condensed
- **Body**: `PolySans` (유료) → 폴백 `Inter Variable` → `Söhne` → `system-ui`
- **Mono (UPPERCASE 라벨)**: `PolySans Mono` → 폴백 `JetBrains Mono` → `IBM Plex Mono`
- **Serif (rare print-voice 인용)**: `FK Roman Standard` → 폴백 `Source Serif Pro` → `Lyon Display`
- **한글**: `Pretendard Variable` (헤드라인 Black 900, 본문 Regular 400)

### 본문 최소 크기
- **28px** 미만 절대 금지

### 시그니처 기법
- **Manuka 900 화면을 들이박는 디스플레이**: 헤드라인은 항상 brutally heavy industrial sans
- **Mint/Ultraviolet hazard tape**: 액센트가 brand color가 아닌 hazard tape처럼 — 위험·긴급·중요 신호
- **Color-as-elevation**: 깊이는 섀도우가 아니라 풀-새튜레이션 컬러 블록의 등장으로 표현
- **Rave flyer paste-up**: 컬러 블록 슬라이드를 흑백 슬라이드 사이에 paste-up처럼 끼워넣음
- **Mono UPPERCASE 모든 곳에**: 메타·라벨·캡션은 항상 Mono UPPERCASE (PolySans Mono)
- **타이프라이터 태그 → 풀-필 CTA**: radius 2px (타이프라이터 라벨) 또는 40px (풀-필 outlined pill) — 중간값 거의 사용 안 함

---

## 🟡 GUIDED — 권장

### Typography 스케일 (1920×1080)

| 역할 | 폰트 | 크기 | weight | line-height | tracking |
|------|------|------|--------|-------------|----------|
| Display Hero (Manuka 시그니처) | Manuka | **240px** | **900** | 0.92 | -8px |
| Cover Title | Manuka | 192px | 900 | 0.95 | -6px |
| Section Title | Manuka | 128px | 900 | 1.00 | -4px |
| Slide H1 | Manuka | 88px | 900 | 1.05 | -3px |
| Slide H2 | Manuka | 56px | 900 | 1.10 | -2px |
| Body Large | PolySans | 36px | 400 | 1.40 | -0.3px |
| Body | PolySans | 28px | 400 | 1.50 | normal |
| Body Emphasis | PolySans | 28px | 600 | 1.50 | normal |
| Quote (Serif print-voice) | FK Roman Standard | 56px | 400 | 1.20 | -1.5px |
| Caption | PolySans | 22px | 500 | 1.40 | normal |
| **Metric (Manuka)** | Manuka | **320px** | 900 | 0.90 | -16px |
| Mono Tag/Eyebrow | PolySans Mono | 22px | 500 | 1.40 | +1.5px / UPPERCASE |
| Mono Timestamp | PolySans Mono | 20px | 400 | 1.30 | +1px / UPPERCASE |

**원칙**
- 헤드라인은 Manuka 900 외 사용 금지 (300/400 light weight 절대 X)
- Body는 PolySans 400~600
- 모든 메타·시간·라벨은 PolySans Mono UPPERCASE
- 인용/시리프는 1장 한정 (rare print-voice — 차분한 순간)

### Grid & Spacing
- 캔버스 1920×1080, Safe zone 80px (The Verge는 더 빡빡 — newsprint density)
- 14-step 스페이싱 스케일 (8px 베이스): `4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128 / 192 / 256 / 320 / 480`
- 12 컬럼, 거터 24px

### Radius 스케일 (시그니처 — 중간값 거의 안 씀)
- `2px` (typewriter tag)
- `40px` (outlined CTA pill — 길고 납작한 알약)
- 중간값 (8px / 16px) 사용 최소화

### 10 슬라이드 패턴
1. **Cover (Manuka 헤드)** — Canvas `#131313` + 240px Manuka 900 헤드라인 + Mint `#3CFFD0`로 핵심 단어 1개 강조 + Mono UPPERCASE eyebrow (`THE VERGE / 2026.05.28`)
2. **Section Divider (Color Block)** — 풀블리드 컬러 블록 (Mint/Purple/Yellow/Pink/Orange 중 1색) + 그 위 거대 Manuka 헤드라인 (검정 또는 흰색)
3. **Content (Editorial)** — 좌측 정렬 8 컬럼, 상단 Mono UPPERCASE 카테고리, 본문 PolySans
4. **Two Column (StoryStream)** — 좌 텍스트 / 우 풀블리드 컬러 블록 또는 이미지
5. **Quote (Print Voice)** — **FK Roman Standard** 56px 인용 + Mono attribution (시그니처 — 잠시 차분한 모먼트)
6. **Metric (Massive Manuka)** — 320px Manuka 숫자 + Mint 또는 Ultraviolet 글로우 + Mono unit (`MS RESPONSE TIME`)
7. **List (Tagged)** — Mono UPPERCASE 번호 (`01 / 02 / 03`) + Body, 2px radius tag 스타일
8. **Code/Data** — Surface `#1F1F1F` 카드 + PolySans Mono 24px + acid-mint syntax highlight
9. **Image Full** — 풀블리드 또는 컬러 블록 위에 paste-up처럼 비스듬 (rave flyer 효과)
10. **Closing** — 풀블리드 Ultraviolet `#5200FF` + 거대 Manuka "END." 또는 "THANKS." + Mono URL

### Motion

**베이스 슬라이드 전환** — Quick punchy fade + scale 1.02 → 1 (newsprint kick):

```css
.slide {
  opacity: 0;
  transform: scale(1.02);
  transition: opacity 160ms cubic-bezier(0.4, 0, 0, 1),
              transform 160ms cubic-bezier(0.4, 0, 0, 1);
}
.slide.active { opacity: 1; transform: scale(1); }
```

- 트랜지션 160ms (매우 빠르고 punchy)
- easing `cubic-bezier(0.4, 0, 0, 1)` (앞에서 끊어지듯 빠르게)
- stagger 70ms
- **컬러 블록 슬라이드 등장 시**: scale 1.02 → 1 + 빠른 fade (베이스와 동일 — 모든 슬라이드에 일관)

### Don't (이 층)
- 헤드라인에 라이트 weight (300/400)
- 차분한 그라데이션 (그라데이션은 acid-mint → ultraviolet hard transition만)
- 둥근 카드 12~24px radius (2 또는 40만)
- 따뜻한 톤의 액센트 (warm coral 등) — hazard tape는 차가운 mint + violet
- 컬러 블록 위 본문 텍스트 (컬러 블록은 헤드라인 전용)

---

## 🟢 FREE — 자유

### 시그니처 슬라이드 아이디어 (Maximalist + Rave Editorial)

- **거대 Manuka 단어**: 화면 한가운데 320px+ Manuka로 단 한 단어 ("WTF.", "WHY?", "FINALLY.")
- **Acid-mint slogan 슬라이드**: 검정 배경 + mint `#3CFFD0` 거대 텍스트 + 흰색 부가 설명
- **Ultraviolet 풀블리드**: `#5200FF` 위 거대 검정 Manuka 헤드라인 (가장 강렬)
- **Color Block grid**: 한 슬라이드에 5색 풀블리드 그리드 (mint/purple/yellow/pink/orange) + Mono UPPERCASE 라벨
- **Hazard tape divider**: `repeating-linear-gradient(45deg, #3CFFD0 0 40px, #5200FF 40px 80px)` 비스듬 줄무늬
- **Print-voice Quote**: 한 장만 FK Roman Standard 시리프로 — Manuka 폭격 사이의 정적인 모먼트
- **Paste-up 콜라주**: 비스듬한 각도의 컬러 카드 여러 개 (실제 rave flyer처럼 겹침)
- **Chiptune 효과**: 텍스트에 8-bit 픽셀 노이즈 또는 scanline overlay (FREE 한정)
- **Metric 320px + 글로우**: `text-shadow: 0 0 40px #3CFFD0` Manuka 거대 숫자

### 자유 영역
- 비주얼은 maximalist — 미니멀리즘 금지
- 차트는 hazard 컬러 (acid-mint + ultraviolet) + Mono 라벨
- 일러스트레이션은 거칠고 즉흥적 (paste-up 톤)

---

## 70/20/10 분배 (20장 기준)

The Verge는 컬러 블록 비율을 더 권장:

- **12장 baseline** (Editorial Content + Metric + List)
- **6장 변주** (Section Divider 컬러 블록 + Quote print-voice + Image)
- **2~3장 시그니처** (Ultraviolet 풀블리드 또는 거대 Manuka 단어)
