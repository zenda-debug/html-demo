# SLIDE.md — Vercel Light

HTML 16:9 슬라이드 덱용 디자인 명세 · **Light Native**
Vercel은 원래 라이트가 메인 ("overwhelmingly white canvas") — 갤러리적 미니멀의 본질.

> **3-tier**: `🔒 LOCKED` / `🟡 GUIDED` / `🟢 FREE`

**시그니처**: 갤러리적 여백 · Shadow-as-border · Geist 공격적 negative tracking · 워크플로 액센트 3색 · 75%+ 화이트 스페이스

---

## 🔒 LOCKED — 절대 변경 불가

### 색상 토큰 (Light Native, WCAG AAA)
| 역할 | Hex | Contrast vs 배경 |
|------|-----|------|
| Canvas | `#FFFFFF` | — (Pure White) |
| Surface | `#FAFAFA` | — (inner card glow, 미세 cool tint) |
| Surface Elevated | `#F4F4F4` | — (호버·강조 카드) |
| Primary Text | `#171717` | **18.5:1 ✓ AAA** (Vercel Black, 순흑 아닌 미세 warm) |
| Secondary Text | `#4D4D4D` | **9.2:1 ✓ AAA** |
| Tertiary Text | `#666666` | **6.4:1 ✓ AAA** |
| Quaternary Text | `#808080` | **4.5:1 ✓ AA Large** |
| Divider | `rgba(0,0,0,0.08)` | — (shadow-as-border) |
| Light Ring | `#EBEBEB` | — (이미지·탭 보더) |

### 액센트 (슬라이드당 1색)
| 이름 | Hex | 용도 |
|------|-----|------|
| Develop Blue | `#0A72EF` | 데이터·로직·기술 |
| Preview Pink | `#DE1D8D` | 강조·하이라이트 |
| Ship Red | `#FF5B4F` | 결과·임팩트 |
| Link Blue | `#0072F5` | 인터랙티브 링크 |
| Badge Blue Bg | `#EBF5FF` | 배지 배경 |

### 폰트
- **Sans**: `Geist` (필수, OpenType `"liga"` 전역 활성)
- **Mono**: `Geist Mono` (UPPERCASE 라벨용)
- **한글 폴백**: `Pretendard Variable` (같은 metrics)
- `"tnum"` 활성 (숫자·메트릭)

### 본문 최소 크기
- **28px** 미만 절대 금지

### 시그니처 기법
- **Shadow-as-border (라이트 특화)**: 모든 경계선은 `box-shadow: 0 0 0 1px rgba(0,0,0,0.08)` — CSS `border` 금지
- **카드 멀티-레이어 섀도우**: 라이트 모드에서는 섀도우가 더 풍부하게 보임
  - `box-shadow: rgba(0,0,0,0.08) 0 0 0 1px, rgba(0,0,0,0.04) 0 2px 2px, rgba(0,0,0,0.04) 0 8px 8px -8px, inset 0 0 0 1px #FAFAFA`
- **순흑 금지**: 텍스트는 `#171717` (미세 warm — 갤러리 톤)
- **공격적 negative tracking**: 헤드라인 -5% 트래킹 (Vercel의 "minified code" 정체성)

---

## 🟡 GUIDED — 권장

### Typography 스케일 (1920×1080)
| 역할 | 크기 | weight | line-height | tracking |
|------|------|--------|-------------|----------|
| Cover Title | 140px | 600 | 0.95 | -7px |
| Section Title | 96px | 600 | 1.00 | -4.8px |
| Slide H1 | 72px | 600 | 1.05 | -3.6px |
| Slide H2 | 48px | 600 | 1.15 | -2px |
| Body Large | 36px | 400 | 1.45 | -0.5px |
| Body | 28px | 400 | 1.55 | normal |
| Caption | 20px | 500 | 1.40 | normal |
| Metric | 240px | 600 | 0.90 | -10px |
| Mono Label | 22px | 500 | 1.40 | 1.2px / UPPERCASE |
| Page Number | 18px | 500 | 1.00 | normal / Mono |

**원칙**
- weight 3개: 400 / 500 / 600 (Bold 700 금지)
- 모든 Geist 텍스트에 `"liga"` 활성
- 한글: Pretendard로 폴백 (헤드라인 Bold 700 허용)

### Grid & Spacing
- 캔버스 1920×1080, Safe zone 96px
- 12 컬럼, 거터 32px
- 수직: `32 / 48 / 64 / 96 / 128 / 192 / 256`

### 10 슬라이드 패턴
1. **Cover** — 화이트 캔버스 + 좌상단 Mono UPPERCASE 라벨 + 거대 Cover Title + 좌하단 메타
2. **Section Divider** — 좌상단 거대 챕터 넘버 (Mono 320px, `#EBEBEB` — 배경처럼 옅게)
3. **Content** — 좌측 정렬 8 컬럼, 우하단 페이지번호
4. **Two Column** — 6+6, 거터 64px, 우측 shadow-bordered 이미지/코드
5. **Quote** — H1 weight 400 + 4px 액센트 막대
6. **Metric** — 240px 숫자, 액센트 색 가능
7. **List** — Mono 번호 (`01`) + Body, gap 48px
8. **Code** — Surface 카드 + shadow-as-border + Geist Mono 24px
9. **Image Full** — 1px shadow-border + 12px radius
10. **Closing** — Cover 골격 + "Thank you" / 연락처

### Motion

**베이스 슬라이드 전환** — Sharp gallery fade + 8px Y translate:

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
- CSS `border` 사용 (항상 shadow로)
- 그라데이션 배경 (라이트 모드에선 더 어색함)
- 본문 28px 미만
- weight 700 bold body

---

## 🟢 FREE — 자유

### 시그니처 슬라이드 아이디어 (Light Native 보너스)
- **풀블리드 화이트 + 단어 한 줄**: 거대 240px Develop Blue 글자 한 단어
- **Soft pastel gradient hero**: 라이트 모드에서 자연스러운 hero gradient (`linear-gradient(135deg, #EBF5FF, #FFE5F1)`) + 상단에 둥둥 떠 있는 카드
- **그리드 부각 슬라이드**: 12 컬럼 그리드를 의도적으로 보여주는 디자인 슬라이드
- **워크플로 파이프라인**: Develop → Preview → Ship 3색 시그니처 컴포넌트
- **Mono terminal 카드**: 화이트 위 검정 카드 (Surface elevated 변형)
- 거대 카드 + 시그니처 inner `#FAFAFA` glow

### 자유 영역
- 비주얼은 미니멀 톤 유지
- 차트는 액센트 1색만 사용

---

## 70/20/10 분배 (20장)
- 14장 baseline
- 4장 변주
- 2장 시그니처
