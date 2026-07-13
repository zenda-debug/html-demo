# SLIDE.md — Apple Dark

HTML 16:9 슬라이드 덱용 디자인 명세 · **Cinematic Dark**
Apple은 흑백 alternating이 본질 — 다크 모드는 그중 검은 섹션을 메인으로 확장.

> **3-tier**: `🔒 LOCKED` / `🟡 GUIDED` / `🟢 FREE`

**시그니처**: SF Pro Display optical sizing · Apple Blue 단일 액센트 · 980px pill CTA · 풀블리드 cinematic 이미지 · 글래스모피즘 nav

---

## 🔒 LOCKED — 절대 변경 불가

### 색상 토큰 (Dark, WCAG AAA)
| 역할 | Hex | Contrast |
|------|-----|------|
| Canvas | `#000000` | — (Apple Hero 정통 순흑) |
| Surface | `#1D1D1F` | — (Near Black, 본문 대비 따뜻) |
| Surface Elevated | `#2A2A2D` | — (Dark Surface 4) |
| Primary Text | `#F5F5F7` | **18.9:1 ✓ AAA** (Apple's Light Gray) |
| Secondary Text | `rgba(245,245,247,0.86)` | **16.3:1 ✓ AAA** |
| Tertiary Text | `rgba(245,245,247,0.56)` | **10.6:1 ✓ AAA** |
| Divider | `rgba(255,255,255,0.1)` | — |

### 액센트 (슬라이드당 1색)
| 이름 | Hex | 용도 |
|------|-----|------|
| Apple Blue Bright | `#2997FF` | 다크 배경 인터랙티브 (Apple 공식 다크용) |
| Apple Blue | `#0071E3` | Primary CTA (보조) |
| Link Blue | `#0066CC` | 본문 링크 |

**원칙**: Apple은 액센트 색이 **단 하나**. 다른 컬러 추가 절대 금지.

### 폰트
- **Display**: `SF Pro Display` (20px+ 자동 적용, optical sizing 활성)
- **Text**: `SF Pro Text` (19px 이하)
- **폴백**: `-apple-system, BlinkMacSystemFont, system-ui`
- **한글**: `Apple SD Gothic Neo`, 폴백 `Pretendard`
- **CSS 필수**: `font-optical-sizing: auto` — Apple의 가장 중요한 폰트 동작

### 본문 최소 크기
- **28px** 미만 절대 금지 (Apple HIG에서 17px → 슬라이드 28px+)

### 시그니처 기법
- **Optical sizing 활성**: 폰트가 크기에 따라 자동 변형
- **980px pill CTA**: 시그니처 둥근 버튼 (단, 직사각 컴포넌트엔 8px만 사용)
- **글래스모피즘 nav**: `backdrop-filter: saturate(180%) blur(20px)` + `rgba(0,0,0,0.8)`
- **단일 소프트 섀도우**: `rgba(0,0,0,0.4) 3px 5px 30px 0px` (없거나 이거 하나만, 다른 섀도우 금지)
- **negative tracking 전 사이즈**: 헤드라인뿐 아니라 본문(28px도 -0.5px)

---

## 🟡 GUIDED — 권장

### Typography 스케일 (1920×1080)
| 역할 | 크기 | weight | line-height | tracking |
|------|------|--------|-------------|----------|
| Cover Title | 160px | 600 | 1.05 | -0.8px |
| Section Title | 112px | 600 | 1.08 | -0.6px |
| Slide H1 | 80px | 600 | 1.07 | -0.4px |
| Slide H2 | 56px | 600 | 1.10 | -0.3px |
| Body Large | 36px | 400 | 1.45 | -0.5px |
| Body | 28px | 400 | 1.47 | -0.5px |
| Body Emphasis | 28px | 600 | 1.24 | -0.5px |
| Caption | 22px | 400 | 1.30 | -0.3px |
| Metric | 256px | 600 | 0.95 | -1.5px |
| Eyebrow Label | 22px | 600 | 1.40 | normal / UPPERCASE |

**원칙**
- 헤드라인 line-height 매우 타이트 (1.05~1.10)
- 본문 line-height는 1.45~1.50 (편안한 읽기)
- 모든 사이즈에 negative tracking
- weight 300, 600, 700만 사용 (400은 body 한정, bold/800/900 금지)

### Grid & Spacing
- 캔버스 1920×1080, Safe zone 120px (Apple은 더 넉넉)
- 컨테이너 max-width 980px (Apple의 시그니처)
- 거터 32px

### 10 슬라이드 패턴
1. **Cover** — 풀블리드 검정 + 거대 헤드라인 + 두 pill CTA ("Learn more" outline / "Get started" filled)
2. **Section Divider** — 풀블리드 단색 + 중앙 거대 헤드라인
3. **Content (Cinematic)** — 한 슬라이드 = 한 제품 = 한 메시지 (Apple Hero Module 그대로)
4. **Two Column** — 좌 텍스트 / 우 풀블리드 이미지 (텍스트는 980px max, 이미지는 풀 width)
5. **Quote** — 화면 한가운데 거대 H1 weight 300 (Apple의 light hero 변형)
6. **Metric** — 256px 거대 숫자 + Eyebrow Label
7. **List** — 풀블리드, 항목 간 거대 vertical gap (128px+)
8. **Code/Demo** — Surface `#1D1D1F` 카드 + SF Mono 24px
9. **Image Full** — 풀블리드 1920×1080, 단일 소프트 섀도우
10. **Closing** — Cover와 동일한 cinematic 풀블리드

### Motion

**베이스 슬라이드 전환** — Pure cross-fade (cinematic 디졸브, transform 없음):

```css
.slide {
  opacity: 0;
  transition: opacity 300ms cubic-bezier(0.42, 0, 0.58, 1);
}
.slide.active { opacity: 1; }
```

- 트랜지션 300ms fade + Apple 시그니처 easing (slower, more deliberate)
- easing `cubic-bezier(0.42, 0, 0.58, 1)` (ease-in-out)
- stagger 150ms (다른 컨셉보다 약간 느림 — cinematic 느낌)

### Don't (이 층)
- 보더 사용 (Apple은 보더 거의 없음 — 색상 대비로 분리)
- 멀티 레이어 섀도우 (단일 또는 없음)
- 둥근 모서리 12px+ 사용 (직사각엔 8px, pill엔 980px)
- 헤드라인 center 외 정렬 (Apple Hero는 중앙 정렬)
- 본문 center 정렬 (body는 left)

---

## 🟢 FREE — 자유

### 시그니처 슬라이드 아이디어 (Cinematic 강조)
- **풀블리드 제품 사진**: 검정 배경 + 단 하나의 시각 요소 (Apple의 핵심)
- **Alternating 슬라이드**: 검정 (`#000000`) → 다크 그레이 (`#1D1D1F`) → 검정 — 영화적 페이싱
- **글래스 nav 강조**: 슬라이드 상단에 항상 떠 있는 translucent dark bar
- **거대 단어 한 줄**: 화면 한가운데 160px+ "Magic." 같은 단어 (Apple 시그니처)
- 풀블리드 비디오 (autoplay loop)
- 280px+ 메트릭 + 옅은 Apple Blue 글로우

### 자유 영역
- 비주얼 메타포는 제품 사진 톤으로
- 차트는 미니멀, 거의 라벨 없이

---

## 70/20/10 분배 (20장)
- 14장 baseline (Cinematic Content 위주)
- 4장 변주 (Metric / Quote / Code / Image)
- **2~3장 시그니처** (Apple은 시그니처 비율 더 권장)
