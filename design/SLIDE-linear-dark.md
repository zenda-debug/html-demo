# SLIDE.md — Linear Dark

HTML 16:9 슬라이드 덱용 디자인 명세 · **Dark Native**
Linear는 원래 다크모드 네이티브 디자인 시스템이라 가장 자연스러운 변환.

> **3-tier 자유도 시스템**: `🔒 LOCKED` / `🟡 GUIDED` / `🟢 FREE`

**시그니처**: 울트라 미니멀 · 인디고-바이올렛 단일 액센트 · `rgba(255,255,255,0.05)` 헤어라인 보더 · 510 weight Inter Variable

---

## 🔒 LOCKED — 절대 변경 불가

### 색상 토큰 (Dark Native, WCAG AAA)
| 역할 | Hex | Contrast vs 배경 |
|------|-----|------|
| Canvas | `#08090A` | — (가장 깊은 검정에 미세 cool tone) |
| Panel | `#0F1011` | — (사이드바·패널) |
| Surface | `#191A1B` | — (카드·드롭다운) |
| Surface Elevated | `#28282C` | — (호버·강조) |
| Primary Text | `#F7F8F8` | **17.8:1 ✓ AAA** |
| Secondary Text | `#D0D6E0` | **12.5:1 ✓ AAA** |
| Tertiary Text | `#8A8F98` | **5.4:1 ✓ AA Large** |
| Hairline | `rgba(255,255,255,0.08)` | — |
| Hairline Subtle | `rgba(255,255,255,0.05)` | — |

### 액센트 (슬라이드당 1색)
| 이름 | Hex | 용도 |
|------|-----|------|
| Brand Indigo | `#5E6AD2` | Primary CTA·브랜드 |
| Accent Violet | `#7170FF` | 강조·하이라이트 |
| Accent Hover | `#828FFF` | 더 밝은 강조 |
| Success Green | `#27A644` | 긍정·완료 (제한적) |

### 폰트
- **Sans**: `Inter Variable` (필수, OpenType `"cv01", "ss03"` 전역 활성 — Linear 정체성)
- **Mono**: `Berkeley Mono` (폴백 `SF Mono`)
- **한글 폴백**: `Pretendard Variable` (같은 metrics)
- **시그니처 weight**: `510` (Inter Variable의 reg-medium 사이) — Linear의 트레이드마크

### 본문 최소 크기
- **28px** 미만 절대 금지
- Mono 캡션 18px 이상

### 시그니처 기법
- **Hairline border**: `1px solid rgba(255,255,255,0.08)` — 절대 솔리드 다크 보더 사용 금지
- **Luminance stacking**: 카드 배경 `rgba(255,255,255,0.02 → 0.04 → 0.05)` — 솔리드 컬러 금지
- **순백 금지**: 텍스트는 `#F7F8F8` (eye strain 방지)

---

## 🟡 GUIDED — 권장

### Typography 스케일 (1920×1080)
| 역할 | 크기 | weight | line-height | tracking |
|------|------|--------|-------------|----------|
| Cover Title | 144px | 510 | 0.95 | -7.2px |
| Section Title | 96px | 510 | 1.00 | -4.8px |
| Slide H1 | 72px | 510 | 1.00 | -3.6px |
| Slide H2 | 48px | 510 | 1.10 | -2.2px |
| Body Large | 36px | 400 | 1.45 | -0.5px |
| Body | 28px | 400 | 1.55 | normal |
| Body Emphasis | 28px | 510 | 1.55 | normal |
| Caption | 20px | 510 | 1.40 | normal |
| Metric | 240px | 590 | 0.90 | -10px |
| Mono Label | 22px | 510 | 1.40 | 1.2px / UPPERCASE |

**원칙**
- weight 510을 default emphasis로 (Linear 시그니처)
- weight 700(bold) 사용 금지 — 최대 590
- 모든 Inter 텍스트에 `font-feature-settings: "cv01", "ss03"`

### Grid & Spacing
- 캔버스 1920×1080, Safe zone 96px
- 12 컬럼, 거터 32px
- 수직: `32 / 48 / 64 / 96 / 128 / 192`

### 10 슬라이드 패턴
1. **Cover** — 좌상단 Mono 라벨 / 중앙 좌측 Cover Title + 부제 / 좌하단 메타
2. **Section Divider** — 거대 챕터 넘버 (Mono Berkeley 320px, `#28282C`)
3. **Content** — 8 컬럼 좌측 정렬
4. **Two Column** — 6+6 컬럼, 거터 64px
5. **Quote** — H1 weight 400 + Indigo 4px 세로 막대
6. **Metric** — 240px 숫자, Brand Indigo 액센트 가능
7. **List** — Mono 번호 + Body, gap 48px
8. **Code** — Surface 카드 + Berkeley Mono 24px
9. **Image Full** — 풀블리드 또는 12px radius + hairline
10. **Closing** — Cover 골격 + "Thank you"

### Motion

**베이스 슬라이드 전환** — Fade + 8px Y translate:

```css
.slide {
  opacity: 0;
  transform: translateY(8px);
  transition: opacity 200ms cubic-bezier(0.2, 0.8, 0.2, 1),
              transform 200ms cubic-bezier(0.2, 0.8, 0.2, 1);
}
.slide.active { opacity: 1; transform: translateY(0); }
```

- 트랜지션 200ms fade + 8px Y
- easing `cubic-bezier(0.2, 0.8, 0.2, 1)`
- stagger 100ms

### Don't (이 층)
- 솔리드 다크 보더 (`#23252A` 같은 솔리드) — 항상 semi-transparent
- 700 bold body
- 그라데이션 (FREE 층에서만)

---

## 🟢 FREE — 자유

### 시그니처 슬라이드 아이디어 (다크 네이티브 보너스)
- **Surface stacking**: `#08090A` 위 `#191A1B` 위 `#28282C` 거대 카드 — moonlight 효과
- 화면 한가운데 단 한 줄 + Brand Indigo `#7170FF` 글로우
- Berkeley Mono 터미널 슬라이드 (커서 깜빡임)
- Inset shadow로 sunken 효과: `inset 0 0 80px rgba(0,0,0,0.6)`
- Command palette 스타일 (key icon + label) 데모
- 인디고 그라데이션 메시 `#5E6AD2 → #7170FF` 라디얼

### 자유 영역
- 비주얼 메타포·다이어그램·차트
- 데이터 표현
- 1장 한정 타이포 실험 (시리프 Quote 슬라이드 등)

---

## 70/20/10 분배 (20장 기준)
- 14장 baseline (Content/List/Metric/Two Column)
- 4장 변주 (Section Divider/Quote/Code/Image)
- 2장 시그니처 (Cover + 핵심 메시지)
