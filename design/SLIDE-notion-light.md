# SLIDE.md — Notion Light

HTML 16:9 슬라이드 덱용 디자인 명세 · **Light Native (가장 자연스러움)**
Notion의 본질: "blank canvas that gets out of your way" — warm minimalism의 정수. 라이트가 핵심 정체성.

> **3-tier**: `🔒 LOCKED` / `🟡 GUIDED` / `🟢 FREE`

**시그니처**: Warm 뉴트럴 팔레트 (cool gray 절대 금지) · NotionInter · Whisper hairline · 4-layer 부드러운 ambient 섀도우 · 화이트 ↔ Warm White `#F6F5F4` alternation · 일러스트레이션 친화

---

## 🔒 LOCKED — 절대 변경 불가

### 색상 토큰 (Warm Light, WCAG AAA)
| 역할 | Hex | Contrast |
|------|-----|------|
| Canvas | `#FFFFFF` | — (Pure White) |
| Alt Canvas (alternation) | `#F6F5F4` | — (**warm white** — yellow-brown undertone, 시그니처) |
| Warm Dark Section | `#31302E` | — (dark feature 섹션, warm) |
| Primary Text | `rgba(0,0,0,0.95)` | **18.6:1 ✓ AAA** (warm near-black, 순흑 아님) |
| Secondary Text | `#615D59` | **6.5:1 ✓ AAA** (warm gray 500) |
| Tertiary Text | `#A39E98` | **3.1:1 ✓ AA Large** (warm gray 300) |
| Whisper Border | `rgba(0,0,0,0.1)` | — |
| Soft Divider | `#DDDDDD` | — |

### 액센트 (슬라이드당 1색)
| 이름 | Hex | 용도 |
|------|-----|------|
| Notion Blue | `#0075DE` | Primary CTA·링크 |
| Deep Navy | `#213183` | 강조·dark feature |
| Teal | `#2A9D99` | 긍정·과정 |
| Orange | `#DD5B00` | 주의·강조 |
| Pink | `#FF64C8` | 장식·하이라이트 |
| Badge Blue Bg | `#F2F9FF` | 배지 배경 |
| Badge Blue Text | `#097FE8` | 배지 텍스트 |

### Pastel Surface 컬러 (Feature Card용 — 시그니처)
| 이름 | Hex | 텍스트 |
|------|-----|---------|
| Peach Card | `#FFE5D9` | warm near-black |
| Rose Card | `#FAD5DD` | warm near-black |
| Mint Card | `#D6F0E5` | warm near-black |
| Lavender Card | `#E3DCF5` | warm near-black |
| Sky Card | `#D7E9F7` | warm near-black |
| Yellow Card | `#FFF3C8` | warm near-black |

### 폰트
- **Sans**: `NotionInter` (modified Inter, CDN 없음)
- **Sans 실용 폴백**: `Inter Variable` → `-apple-system` → `system-ui`
- **한글**: `Pretendard Variable`
- **OpenType**: `"lnum"`, `"locl"` 활성 (디스플레이·헤딩)
- **시리프 옵션** (FREE 슬라이드만): `Lyon Display` → `Source Serif Pro`

### 본문 최소 크기
- **28px** 미만 절대 금지

### 시그니처 기법
- **Warm neutral DNA**: 모든 그레이가 yellow-brown undertone. cool blue-gray 절대 금지
- **순흑 금지**: 텍스트 `rgba(0,0,0,0.95)` — 5% 투명도가 가독성 부드러움 만들어냄
- **Whisper hairline**: `1px solid rgba(0,0,0,0.1)` — 너무 두꺼운 보더 금지
- **4-layer ambient 섀도우 (라이트 특화)**:
  - `box-shadow: rgba(0,0,0,0.04) 0 4px 18px, rgba(0,0,0,0.027) 0 2.025px 7.85px, rgba(0,0,0,0.02) 0 0.8px 2.925px, rgba(0,0,0,0.01) 0 0.175px 1.04px`
  - 각 레이어 opacity 0.05 이하 누적 — 자연 광선 같은 부드러운 깊이
- **Warm white alternation**: 슬라이드 간 `#FFFFFF` ↔ `#F6F5F4` 교대 (시각 리듬)
- **Body weight 400 + Headline weight 700** — 4-tier weight 활용

---

## 🟡 GUIDED — 권장

### Typography 스케일 (1920×1080)
| 역할 | 크기 | weight | line-height | tracking |
|------|------|--------|-------------|----------|
| Cover Title | 168px | 700 | 1.00 | -8.5px |
| Section Title | 112px | 700 | 1.00 | -5.5px |
| Slide H1 | 80px | 700 | 1.00 | -3.5px |
| Slide H2 | 56px | 700 | 1.10 | -2px |
| Body Large | 36px | 600 | 1.40 | -0.5px |
| Body | 28px | 400 | 1.50 | normal |
| Body Emphasis | 28px | 600 | 1.50 | normal |
| Caption | 22px | 500 | 1.43 | normal |
| Metric | 256px | 700 | 0.95 | -10px |
| Badge | 22px | 600 | 1.33 | +0.5px / UPPERCASE |

**원칙**
- 4-tier weight: 400 / 500 / 600 / 700
- Body 400 (light reading) ↔ Emphasis 600 ↔ Headline 700
- Light 300 사용 금지 (Notion은 weighty)
- Badge만 positive tracking (Notion 유일 예외)

### Grid & Spacing
- 캔버스 1920×1080, Safe zone 96px, 컨테이너 max 1200px
- 12 컬럼, 거터 32px
- 수직: `32 / 48 / 64 / 96 / 128 / 192`

### 10 슬라이드 패턴
1. **Cover** — 화이트 캔버스 + warm near-black 거대 헤드라인 + 일러스트 (옵션)
2. **Section Divider** — Warm White `#F6F5F4` 풀블리드 + 거대 챕터 넘버 (`#A39E98`)
3. **Content** — 좌측 정렬 8 컬럼, 충분한 line-height 1.50
4. **Two Column** — 6+6, 우측 Pastel Card (Peach/Mint/Sky 등)
5. **Quote** — 시리프 H1 + Notion Blue 4px 막대 (FREE 보너스)
6. **Metric** — 256px 숫자, Teal/Orange/Pink 중 1색
7. **List** — Pill Badge 번호 (`#F2F9FF` 배경, UPPERCASE) + Body
8. **Code** — 화이트 카드 + whisper border + JetBrains Mono 24px + 12px radius
9. **Image Full** — whisper border 12px radius, 4-layer 섀도우
10. **Closing** — Warm "Thank you" + 손그림 화살표 또는 일러스트

### Motion

**베이스 슬라이드 전환** — Soft fade + 6px Y translate (warm cross-dissolve):

```css
.slide {
  opacity: 0;
  transform: translateY(6px);
  transition: opacity 240ms cubic-bezier(0.4, 0, 0.2, 1),
              transform 240ms cubic-bezier(0.4, 0, 0.2, 1);
}
.slide.active { opacity: 1; transform: translateY(0); }
```

- 트랜지션 240ms fade + 6px Y
- easing `cubic-bezier(0.4, 0, 0.2, 1)`
- stagger 120ms (편안한 페이스)

### Don't (이 층)
- Cool blue-gray 톤 (모든 뉴트럴은 warm)
- Light weight 300 (Notion은 weighty)
- 두꺼운 보더 (whisper만)
- Pure black 텍스트
- 9999px pill을 일반 버튼에 (배지만)

---

## 🟢 FREE — 자유

### 시그니처 슬라이드 아이디어 (Warm DNA 극대화)
- **Pastel Feature Card grid**: 6색 (Peach/Rose/Mint/Lavender/Sky/Yellow) 카드 그리드 — Notion 시그니처
- **시리프 헤딩 슬라이드**: Lyon Display 또는 Source Serif Pro로 인용/메시지 — Notion의 warm minimalism 본질을 극대화
- **손그림 일러스트 + 캐릭터**: doodle 스타일 (Notion 시그니처 시각)
- **거대 metric** + warm orange `#DD5B00` 또는 teal `#2A9D99` 글로우
- **Quote 슬라이드**: 시리프 + warm 액센트 (가장 Notion-like 차분한 모먼트)
- **Warm dark `#31302E` 풀블리드 인터럽트**: 라이트 사이에 다크 한 장 (cinematic alternation)
- **"Get started" hero**: 거대 헤드라인 + 둥근 Pastel CTA + 손그림 화살표
- 일러스트레이션 캐릭터 (The Great Wave 같은 art-directed visual)

### 자유 영역
- 일러스트레이션 (캐릭터·doodle·art-directed)
- 차트는 친근한 톤 (둥근 모서리, 부드러운 Pastel 색)
- 손그림 화살표·체크표·강조

---

## 70/20/10 분배 (20장)
- 14장 baseline (화이트, alternating Warm White)
- 4장 변주 (Pastel Card grid 또는 Section Divider)
- 2장 시그니처 (시리프 Quote 또는 일러스트)
