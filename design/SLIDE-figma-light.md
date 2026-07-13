# SLIDE.md — Figma Light

HTML 16:9 슬라이드 덱용 디자인 명세 · **Light Native + Pastel Blocks**
Figma의 본질: 흑백 에디토리얼 프레임을 거대 파스텔 컬러 블록이 끊는 구조. 라이트가 베이스 ("rigorously monochrome marketing canvas").

> **3-tier**: `🔒 LOCKED` / `🟡 GUIDED` / `🟢 FREE`

**시그니처**: figmaSans variable 미세 weight (320~700) · 흑백 + 풀-새튜레이션 파스텔 블록 교대 · pill CTA · Mono UPPERCASE eyebrow · weight로 위계 표현 (size 아닌) · sticky note paste-up

---

## 🔒 LOCKED — 절대 변경 불가

### 색상 토큰 (Mono Light + Saturated Blocks, WCAG AAA)
| 역할 | Hex | Contrast |
|------|-----|------|
| Canvas Mono | `#FFFFFF` | — (Pure White) |
| Surface | `#FAFAFA` | — (카드·패널) |
| Surface Elevated | `#F4F4F4` | — (호버) |
| Primary Text | `#000000` | **21:1 ✓ AAA** (순흑 OK — kern으로 부드러움 확보) |
| Secondary Text | `#555555` | **7.7:1 ✓ AAA** |
| Tertiary Text | `#888888` | **3.5:1 ✓ AA Large** |
| Hairline | `rgba(0,0,0,0.12)` | — |

### Pastel Blocks (풀블리드 슬라이드 배경 전용, 1장 1색 — 원본 채도)
| 이름 | Hex | 텍스트 색 | Contrast |
|------|-----|---------|---------|
| Lime | `#D5E83C` | `#000000` | **15:1 ✓ AAA** |
| Lavender | `#C8B8E8` | `#000000` | **12.5:1 ✓ AAA** |
| Cream | `#F0E5C8` | `#000000` | **17:1 ✓ AAA** |
| Mint | `#BFE5D5` | `#000000` | **15.5:1 ✓ AAA** |
| Pink | `#F0C8D5` | `#000000` | **14:1 ✓ AAA** |

**원칙**: 파스텔 블록은 **풀블리드 슬라이드 배경**으로만. UI 요소(버튼·일반 텍스트)에 액센트로 사용 금지.

### 폰트
- **Sans**: `figmaSans` (proprietary)
- **Sans 실용 폴백**: `Inter Variable` → `SF Pro Display` → `system-ui`
- **Mono**: `figmaMono` 폴백 `JetBrains Mono` → `SF Mono`
- **한글**: `Pretendard Variable`
- **OpenType `"kern"` 전역 활성 필수** (Figma 시그니처)

### 본문 최소 크기
- **28px** 미만 절대 금지

### 시그니처 기법
- **Variable weight 미세 증분**: 320 / 330 / 340 / 450 / 480 / 540 / 700 사용
- **Weight로 위계 표현**: 같은 28px에서 weight 330 (read) vs 480 (link/emphasis) — size로만 구분 금지
- **Mono UPPERCASE eyebrow + positive tracking**: figmaMono / JetBrains Mono 시그니처
- **Pill CTA**: 9999px radius — Figma의 친근한 인상
- **흑백 ↔ 파스텔 블록 교대**: 모노 슬라이드 사이에 파스텔 블록 슬라이드 paste-up (sticky note 효과)
- **순흑 사용 OK**: Figma는 kern 처리로 `#000000`이 부드럽게 보임 (다른 라이트 컨셉과의 차별점)

---

## 🟡 GUIDED — 권장

### Typography 스케일 (1920×1080)
| 역할 | 크기 | weight | line-height | tracking |
|------|------|--------|-------------|----------|
| Display XL | 192px | 540 | 0.95 | -8px |
| Cover Title | 144px | 540 | 1.00 | -6px |
| Section Title | 96px | 480 | 1.05 | -4px |
| Slide H1 | 72px | 480 | 1.08 | -2.5px |
| Slide H2 | 48px | 450 | 1.15 | -1.2px |
| Body Large | 36px | 340 | 1.45 | -0.3px |
| Body | 28px | 330 | 1.50 | normal |
| Body Link/Emphasis | 28px | 480 | 1.50 | normal |
| Caption | 22px | 340 | 1.40 | normal |
| Metric | 280px | 700 | 0.90 | -14px |
| Mono Eyebrow | 22px | 450 | 1.40 | +2px / UPPERCASE |

**원칙**
- 같은 사이즈에서 weight 330 ↔ 480으로 위계 (Figma 시그니처 — size 아닌 weight)
- Body 기본 weight 330 (editorial 느낌)
- 700은 거대 metric에만

### Grid & Spacing
- 캔버스 1920×1080, Safe zone 96px
- 12 컬럼, 거터 32px

### 10 슬라이드 패턴
1. **Cover** — 화이트 캔버스 + 거대 Display weight 540 + Mono eyebrow UPPERCASE
2. **Section Divider (Pastel Block)** — 풀블리드 Lime/Lavender/Cream/Mint/Pink 중 1색 + 검정 거대 헤드라인 (sticky note 효과)
3. **Content (Mono)** — 흑백, 좌측 정렬
4. **Two Column** — 흑백 텍스트 / 파스텔 색 카드 또는 이미지
5. **Quote** — Mono eyebrow + H1 weight 480
6. **Metric** — 280px 숫자 (검정 또는 파스텔 색 가능)
7. **List** — Mono UPPERCASE 번호 + Body 28px weight 330
8. **Code/Mono** — Surface `#FAFAFA` + figmaMono 24px
9. **Image Full** — 풀블리드 또는 12px radius + hairline
10. **Closing** — Pastel block + 검정 weight 480 "Made with care"

### Motion

**베이스 슬라이드 전환** — Fade + 8px Y translate with spring ease:

```css
.slide {
  opacity: 0;
  transform: translateY(8px);
  transition: opacity 220ms cubic-bezier(0.32, 0.72, 0, 1),
              transform 220ms cubic-bezier(0.32, 0.72, 0, 1);
}
.slide.active { opacity: 1; transform: translateY(0); }
```

- 트랜지션 220ms fade + 8px Y
- easing `cubic-bezier(0.32, 0.72, 0, 1)` (spring-like)
- stagger 90ms (Figma는 약간 빠르게)

### Don't (이 층)
- 본문 28px 미만
- weight 700 본문 (Display 한정)
- 파스텔 색을 UI 요소에 (블록 배경만)
- 둥근 모서리 24~40px (8px 또는 pill 9999px만)

---

## 🟢 FREE — 자유

### 시그니처 슬라이드 아이디어
- **Lime 풀블리드 슬라이드**: `#D5E83C` 풀블리드 + 검정 거대 헤드라인 — Figma의 가장 인상적인 슬라이드
- **5색 파스텔 그리드**: 한 슬라이드에 5개 색 블록 (Lime/Lavender/Cream/Mint/Pink)
- **Display XL "Made"**: 화면 한가운데 192px 단어 한 줄
- **Variable weight 애니메이션**: weight 320 → 700 transition (FREE만)
- **Mono terminal**: 화이트 위 figmaMono로 가득찬 슬라이드
- **Sticky note 메타포**: 슬라이드 위에 비스듬한 파스텔 카드 (실제 점착메모처럼 5도 회전)
- **거대 흑백 일러스트** + 파스텔 색 1개 액센트 포인트

### 자유 영역
- 컬러 블록의 비율·배치 자유
- 일러스트레이션·차트는 흑백 + 1파스텔 색

---

## 70/20/10 분배 (20장)
- 14장 baseline (mono 위주)
- **4장 변주 (파스텔 Section Divider 필수 — Figma 핵심 시각 리듬)**
- 2장 시그니처 (Lime 풀블리드 또는 5색 그리드)
