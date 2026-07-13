# SLIDE.md — Stripe Light

HTML 16:9 슬라이드 덱용 디자인 명세 · **Light Native**
Stripe는 라이트가 본질 — fintech의 신뢰감과 우아함이 화이트 캔버스 + weight 300 헤드라인의 결합.

> **3-tier**: `🔒 LOCKED` / `🟡 GUIDED` / `🟢 FREE`

**시그니처**: weight 300의 whisper authority · 블루 틴트 멀티-레이어 섀도우 · sohne-var "ss01" stylistic set · 화이트 → Brand Dark `#1C1E54` alternation · 보수적 4-8px 라디우스

---

## 🔒 LOCKED — 절대 변경 불가

### 색상 토큰 (Light Native, WCAG AAA)
| 역할 | Hex | Contrast |
|------|-----|------|
| Canvas | `#FFFFFF` | — (Pure White) |
| Brand Dark | `#1C1E54` | — (alternation 섹션 배경 — 시그니처) |
| Surface Subtle | `#F6F9FC` | — (탭·배지 배경) |
| Primary Heading | `#061B31` | **17.5:1 ✓ AAA** (Deep Navy — 순흑 대신) |
| Label | `#273951` | **13.2:1 ✓ AAA** |
| Body | `#64748D` | **5.9:1 ✓ AA Large / AAA Body** |
| Border | `#E5EDF5` | — (soft blue-tint border) |
| Border Purple | `#B9B9F9` | — (active 상태) |

### 액센트 (슬라이드당 1색)
| 이름 | Hex | 용도 |
|------|-----|------|
| Stripe Purple | `#533AFD` | Primary CTA·링크·인터랙티브 |
| Purple Hover | `#4434D4` | 호버·강조 |
| Ruby | `#EA2261` | 그라데이션·장식 |
| Magenta | `#F96BEE` | 그라데이션·장식 |
| Success Green | `#15BE53` | 긍정 |

### 폰트
- **Sans**: `sohne-var` (OpenType `"ss01"` 전역 활성 필수 — Stripe 정체성)
- **Sans 폴백**: `SF Pro Display` → `Inter Variable` → `system-ui`
- **Mono**: `SourceCodePro` (폴백 `SFMono-Regular`)
- **한글**: `Pretendard Variable`
- **숫자**: `"tnum"` 활성 (재무·메트릭)

### 본문 최소 크기
- **28px** 미만 절대 금지

### 시그니처 기법
- **Weight 300 헤드라인 (whisper authority)** — Stripe의 가장 강력한 트레이드마크
- **블루 틴트 멀티-레이어 섀도우 (라이트 특화)**:
  - `box-shadow: rgba(50,50,93,0.25) 0 30px 45px -30px, rgba(0,0,0,0.1) 0 18px 36px -18px`
  - 라이트 모드에서 가장 인상적인 시그니처
- **딥 네이비 헤딩**: `#061B31` — 순흑 `#000000` 절대 금지
- **보수적 라디우스 4~8px**: pill 9999px 금지 (배지만 예외)
- **화이트 ↔ Brand Dark 섹션 alternation**: Cinematic 페이싱 — 슬라이드 사이에 `#1C1E54` 다크 슬라이드 끼워넣기

---

## 🟡 GUIDED — 권장

### Typography 스케일 (1920×1080)
| 역할 | 크기 | weight | line-height | tracking |
|------|------|--------|-------------|----------|
| Cover Title | 168px | **300** | 1.00 | -8.4px |
| Section Title | 112px | **300** | 1.05 | -5.6px |
| Slide H1 | 84px | **300** | 1.10 | -4.2px |
| Slide H2 | 56px | **300** | 1.12 | -2.8px |
| Body Large | 36px | 300 | 1.40 | normal |
| Body | 28px | 300 | 1.45 | normal |
| Body Emphasis | 28px | 400 | 1.45 | normal |
| Caption | 22px | 400 | 1.40 | normal |
| **Metric (Tabular)** | 280px | **300** | 0.90 | -14px / `"tnum"` |
| Mono Label | 22px | 500 | 1.40 | UPPERCASE |

**원칙**
- weight 300이 default (헤드라인·본문 모두) — Stripe의 본질
- 400은 버튼·인터랙티브에만
- 모든 sohne-var 텍스트에 `"ss01"`
- 표·메트릭 숫자는 `"tnum"`

### Grid & Spacing
- 캔버스 1920×1080, Safe zone 96px
- 12 컬럼, 거터 32px
- max content width 1080px (Stripe 표준)

### 10 슬라이드 패턴
1. **Cover (Light)** — 화이트 캔버스 + 거대 weight 300 헤드라인 + Stripe Purple 부제
2. **Section Divider (Brand Dark)** — `#1C1E54` 풀블리드 + 화이트 weight 300 헤드라인 (시그니처 alternation 모먼트)
3. **Content** — 좌측 정렬, 풍부한 블루 틴트 섀도우
4. **Two Column** — 좌 텍스트 / 우 카드 (멀티-레이어 블루 틴트 섀도우 적용)
5. **Quote** — H1 weight 300 + Stripe Purple 4px 막대
6. **Metric** — 280px tnum 숫자, Purple 액센트
7. **List** — Mono UPPERCASE 라벨 + Body weight 300
8. **Code** — `#F6F9FC` Surface 카드 + SourceCodePro
9. **Image Full** — 블루 틴트 섀도우 + 6~8px radius
10. **Closing** — Cover 골격 + weight 300 "Thank you"

### Motion

**베이스 슬라이드 전환** — Elegant fade + 12px Y translate (fintech 우아함):

```css
.slide {
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 240ms cubic-bezier(0.4, 0, 0.2, 1),
              transform 240ms cubic-bezier(0.4, 0, 0.2, 1);
}
.slide.active { opacity: 1; transform: translateY(0); }
```

- 트랜지션 240ms fade + 12px Y (Stripe는 약간 더 우아하게)
- easing `cubic-bezier(0.4, 0, 0.2, 1)`
- stagger 120ms

### Don't (이 층)
- 헤드라인에 weight 600+ (Stripe 정체성 위반)
- 라디우스 12px 이상 (pill 절대 금지)
- 뉴트럴 그레이 섀도우 (반드시 블루 틴트 `rgba(50,50,93,...)`)
- 순흑 `#000000` 헤딩 (`#061B31` 사용)

---

## 🟢 FREE — 자유

### 시그니처 슬라이드 아이디어
- **Brand Dark `#1C1E54` 풀블리드 인터럽트**: 라이트 슬라이드 사이에 다크 슬라이드 끼워넣기 (시그니처 cinematic 페이싱)
- **Ruby → Magenta 그라데이션 메시**: `radial-gradient(at 30% 50%, #EA2261, transparent 60%), radial-gradient(at 70% 50%, #F96BEE, transparent 60%)` 위에 weight 300 헤드라인
- **Stripe Purple 글로우 단어**: 화이트 위 거대 `#533AFD` weight 300 "Trust." 또는 "Scale."
- **재무 차트 슬라이드**: `tnum` + 블루 틴트 섀도우 + 보수적 4px radius
- **블루프린트 dashed**: dashed `#362BAA` 보더로 placeholder 표시
- 280px+ 메트릭 + 미세한 블루 틴트 글로우

### 자유 영역
- 차트는 fintech 스타일 (정밀, 데이터 dense)
- 액센트 색은 weight 300 사이로 절제

---

## 70/20/10 분배 (20장)
- 14장 baseline (화이트)
- **4장 변주 (Brand Dark `#1C1E54` 풀블리드 추천 — 시그니처 alternation)**
- 2장 시그니처
