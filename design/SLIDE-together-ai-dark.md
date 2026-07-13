# SLIDE.md — Together AI Dark

HTML 16:9 슬라이드 덱용 디자인 명세 · **Blueprint Dark**
Together AI의 시그니처: "Technical, blueprint-style design" — 다크 모드는 청사진을 검은 종이에 그린 느낌으로 가장 자연스러움.

> **3-tier**: `🔒 LOCKED` / `🟡 GUIDED` / `🟢 FREE`

**시그니처**: 청사진(blueprint) 시각 언어 · 그리드 라인 배경 · 기술 라벨 · 모노 폰트 강조 · 측정값/좌표 표시 · cyan/electric blue 액센트

---

## 🔒 LOCKED — 절대 변경 불가

### 색상 토큰 (Blueprint Dark, WCAG AAA)
| 역할 | Hex | Contrast |
|------|-----|------|
| Canvas | `#0B1220` | — (deep blueprint navy, 순흑 아닌 미세 블루) |
| Surface | `#141E33` | — (카드, blueprint paper effect) |
| Surface Elevated | `#1E2A45` | — (호버·강조) |
| Primary Text | `#E8EEFA` | **16.8:1 ✓ AAA** (warm white with subtle blue) |
| Secondary Text | `#A8B5CC` | **8.4:1 ✓ AAA** |
| Tertiary Text | `#6E7B94` | **4.5:1 ✓ AA Large** |
| Grid Line | `rgba(120,170,255,0.08)` | — (blueprint grid 시그니처) |
| Hairline | `rgba(255,255,255,0.1)` | — |

### 액센트 (슬라이드당 1색)
| 이름 | Hex | 용도 |
|------|-----|------|
| Blueprint Cyan | `#3DD9F0` | Primary CTA·인터랙티브·기술 데이터 |
| Electric Blue | `#4D8AFF` | 강조·하이라이트 |
| Schematic Yellow | `#FFC53D` | 경고·주의 측정값 |
| Build Green | `#3DDC91` | 빌드 성공·긍정 |

### 폰트
- **Sans**: `Inter Variable` (또는 사이트 정확 추정 어려움 — 기술 페이지에 흔한 폰트)
- **Mono (필수, 시그니처)**: `JetBrains Mono` 또는 `IBM Plex Mono` (blueprint 라벨용)
- **한글**: `Pretendard Variable`
- **OpenType**: `"tnum"` 활성 (숫자·데이터)

### 본문 최소 크기
- **28px** 미만 절대 금지

### 시그니처 기법
- **Blueprint 그리드 배경**: 모든 슬라이드 베이스에 미세 그리드 라인 (`background-image: linear-gradient(rgba(120,170,255,0.08) 1px, transparent 1px), linear-gradient(90deg, rgba(120,170,255,0.08) 1px, transparent 1px); background-size: 32px 32px`)
- **Mono UPPERCASE 라벨**: 모든 메타 정보 (`SECTION 01`, `MODEL_ID_873`, `BENCHMARK / Q3`)
- **좌표 표시**: 카드 모서리에 `[X: 100, Y: 200]` 또는 `↳ section_02.slide_05`
- **Crosshair / 측정선**: 키 요소 옆에 dashed line으로 측정값 표시
- **Cyan 글로우**: 액센트 텍스트에 `text-shadow: 0 0 20px rgba(61,217,240,0.4)`

---

## 🟡 GUIDED — 권장

### Typography 스케일 (1920×1080)
| 역할 | 크기 | weight | line-height | tracking |
|------|------|--------|-------------|----------|
| Cover Title | 140px | 600 | 0.95 | -7px |
| Section Title | 96px | 600 | 1.00 | -4.8px |
| Slide H1 | 72px | 600 | 1.05 | -3.5px |
| Slide H2 | 48px | 500 | 1.15 | -2px |
| Body Large | 36px | 400 | 1.45 | -0.5px |
| Body | 28px | 400 | 1.55 | normal |
| Body Mono | 28px | 400 | 1.45 | normal / Mono |
| Caption | 20px | 500 | 1.40 | normal |
| **Metric (Mono Tabular)** | 256px | 600 | 0.90 | -6px / `"tnum"` Mono |
| Mono Label | 22px | 500 | 1.40 | +2px / UPPERCASE |
| Mono Coord | 18px | 400 | 1.30 | +1px / 좌표 라벨용 |

**원칙**
- **거대 메트릭은 반드시 Mono `"tnum"`** — 청사진의 핵심
- weight 3-tier: 400 (read) / 500 (UI) / 600 (announce)
- 모든 UPPERCASE 라벨은 positive tracking

### Grid & Spacing
- 캔버스 1920×1080, Safe zone 96px
- 12 컬럼, 거터 32px
- **베이스 그리드 32px 단위** (모든 요소가 32px 그리드에 스냅 — blueprint 정신)

### 10 슬라이드 패턴
1. **Cover (Blueprint)** — Canvas + grid 배경 + Mono UPPERCASE 라벨 (`TOGETHER AI / 2026.05`) + 거대 Cover Title + 좌측 하단 좌표 (`origin: 0,0`)
2. **Section Divider** — 거대 챕터 넘버 Mono (`01.0`) + dashed crosshair
3. **Content** — 좌측 정렬 + 우상단 Mono UPPERCASE 메타 + 우하단 좌표
4. **Two Column (Schematic)** — 좌 텍스트 / 우 다이어그램 (dashed 측정선)
5. **Quote** — 따옴표 대신 Mono `> ` prompt 또는 ASCII 박스
6. **Metric (Benchmark)** — 거대 Mono `"tnum"` 숫자 + cyan 글로우 + 측정 라벨
7. **List (Spec)** — Mono 번호 + Body, gap 32px
8. **Code/Data** — Surface 카드 + Mono 24px + 라인 넘버
9. **Diagram (Schematic)** — dashed 보더 + 좌표·측정값 라벨 (가장 Together-like)
10. **Closing** — `[END_OF_TRANSMISSION]` 또는 `← awaiting questions`

### Motion

**베이스 슬라이드 전환** — Quick technical fade + 4px Y translate (sharp, snappy):

```css
.slide {
  opacity: 0;
  transform: translateY(4px);
  transition: opacity 180ms cubic-bezier(0.2, 0.8, 0.2, 1),
              transform 180ms cubic-bezier(0.2, 0.8, 0.2, 1);
}
.slide.active { opacity: 1; transform: translateY(0); }
```

- 트랜지션 180ms (기술적·빠른 느낌)
- easing `cubic-bezier(0.2, 0.8, 0.2, 1)`
- stagger 80ms
- **모션 보너스**: 그리드 라인이 천천히 페이드인하면서 슬라이드 등장 (FREE)

---

## 🟢 FREE — 자유

### 시그니처 슬라이드 아이디어 (Blueprint 극대화)
- **풀 다이어그램 슬라이드**: 텍스트 거의 없이 schematic 도면 (dashed border, 좌표, 측정선)
- **벤치마크 메트릭**: 거대 256px Mono `"tnum"` 숫자 + cyan 글로우 + Mono caption (`tokens/sec @ batch=32`)
- **터미널 슬라이드**: 검정 카드 + 모노 prompt + 깜빡이는 커서 + 출력 로그
- **인프라 아키텍처**: 박스 + 화살표 + Mono 라벨 (시스템 다이어그램)
- **Cyan 그라데이션 메시**: `radial-gradient(at 30% 40%, #3DD9F0, transparent 50%)` (1장만)
- **ASCII art**: Mono로 그린 큰 로고나 도형

### 자유 영역
- 차트는 dashed grid + cyan accent
- 코드 슬라이드의 syntax highlight (cyan/yellow/green)

---

## 70/20/10 분배 (20장)
- 14장 baseline (Content + Spec list + Metric)
- **4장 변주 (Diagram 추천 — Together-like)**
- 2장 시그니처 (벤치마크 메트릭 또는 터미널)
