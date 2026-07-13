# SLIDE.md — Stripe Dark

HTML 16:9 슬라이드 덱용 디자인 명세 · **Dark Variant**
Stripe는 원래 라이트가 메인이지만 `#1C1E54` Brand Dark 섹션이 시그니처 — 그걸 베이스로 다크 변형.

> **3-tier**: `🔒 LOCKED` / `🟡 GUIDED` / `🟢 FREE`

**시그니처**: weight 300의 우아함 · 블루 틴트 그라데이션 · sohne-var의 ss01 stylistic set · 보수적 4-8px 라디우스

---

## 🔒 LOCKED — 절대 변경 불가

### 색상 토큰 (Dark, WCAG AAA)
| 역할 | Hex | Contrast |
|------|-----|------|
| Canvas | `#0A0E27` | — (Stripe Brand Dark `#1C1E54` 베이스, 더 어둡게 조정) |
| Surface | `#1C1E54` | — (Brand Dark, 시그니처 immersive 배경) |
| Surface Elevated | `#2E2B8C` | — (Purple Deep) |
| Primary Text | `#F5F7FB` | **16.2:1 ✓ AAA** |
| Secondary Text | `#B9B9F9` | **9.1:1 ✓ AAA** (Purple Light) |
| Tertiary Text | `#A1A4E0` | **6.5:1 ✓ AA Large** |
| Divider | `rgba(255,255,255,0.1)` | — |

### 액센트 (슬라이드당 1색)
| 이름 | Hex | 용도 |
|------|-----|------|
| Stripe Purple | `#665EFD` | Primary CTA (다크 배경에서 잘 보이는 밝은 버전) |
| Purple Bright | `#7A6FFF` | 강조·하이라이트 |
| Magenta | `#F96BEE` | 그라데이션·장식 |
| Ruby | `#EA2261` | 강조·결과 |
| Success Green | `#15BE53` | 긍정 (제한적) |

### 폰트
- **Sans**: `sohne-var` (OpenType `"ss01"` 전역 활성 필수 — Stripe 정체성)
- **Sans 폴백**: `SF Pro Display` → `Inter`
- **Mono**: `SourceCodePro` (폴백 `SFMono-Regular`)
- **한글**: `Pretendard` (sohne 없을 시 대체)
- **숫자**: `"tnum"` 활성 (재무 데이터)

### 본문 최소 크기
- **28px** 미만 절대 금지

### 시그니처 기법
- **Weight 300 헤드라인** — Stripe의 트레이드마크 "whisper authority"
- **블루 틴트 멀티-레이어 섀도우**: `rgba(50, 50, 130, 0.4) 0px 30px 60px -30px, rgba(0,0,0,0.3) 0px 18px 36px -18px` (다크용으로 조정)
- **보수적 라디우스**: 4~8px (pill 9999px 금지, 매우 큰 라디우스 금지)
- **마젠타 그라데이션**: `#EA2261 → #F96BEE` (FREE 슬라이드만)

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
- weight 300이 default (헤드라인·본문 모두) — 라이트가 시그니처
- 400은 버튼·인터랙티브에만
- 모든 sohne-var 텍스트에 `font-feature-settings: "ss01"`
- 숫자가 표/메트릭에 들어가면 `"tnum"`

### Grid & Spacing
- 캔버스 1920×1080, Safe zone 96px
- 12 컬럼, 거터 32px

### 10 슬라이드 패턴
1. **Cover** — Canvas `#0A0E27`, weight 300 거대 헤드라인
2. **Section Divider** — Purple 거대 챕터 넘버 (`#665EFD`, 40% 톤다운)
3. **Content** — 좌측 정렬, 블루 틴트 그라데이션 배경 (선택)
4. **Two Column** — 좌 텍스트 / 우 카드 (블루 틴트 섀도우)
5. **Quote** — H1 weight 300 + Stripe Purple 4px 막대
6. **Metric** — 280px tnum 숫자, Purple 액센트
7. **List** — Mono UPPERCASE 라벨 + Body
8. **Code** — Surface `#1C1E54` 카드 + SourceCodePro
9. **Image Full** — 블루 틴트 섀도우 + 6~8px radius
10. **Closing** — Cover 골격 + "Thank you" weight 300

### Motion
- 트랜지션 240ms fade + 12px Y (Stripe는 약간 더 우아하게)
- easing `cubic-bezier(0.4, 0, 0.2, 1)`

---

## 🟢 FREE — 자유

### 시그니처 슬라이드
- **Brand Dark 풀블리드**: `#1C1E54` 위 weight 300 화이트 거대 헤드라인
- **Ruby → Magenta 그라데이션 메시**: `radial-gradient(at 30% 50%, #EA2261, transparent 60%), radial-gradient(at 70% 50%, #F96BEE, transparent 60%)`
- **Purple 글로우**: 화면 한가운데 단어 + `text-shadow: 0 0 60px #665EFD`
- **블루프린트 다이어그램**: dashed `#362BAA` 보더 + Mono 좌표 라벨
- 재무 차트 슬라이드 (`tnum` + 블루 틴트 섀도우)

---

## 70/20/10 분배 (20장)
- 14장 baseline
- 4장 변주
- 2장 시그니처 (그라데이션 메시 추천)

---

## Generation Prompt

```
Stripe SLIDE.md Dark 컨셉으로 발표자료를 만들어줘.

기본:
- 16:9 1920×1080, Canvas #0A0E27, Surface #1C1E54 (Brand Dark)
- Text #F5F7FB (Primary) / #B9B9F9 (Secondary) — WCAG AAA
- sohne-var + font-feature-settings 'ss01' 전역
- 한글 폴백 Pretendard
- **weight 300이 default** (헤드라인·본문)
- 블루 틴트 multi-layer 섀도우 (브랜드 시그니처)
- 보수적 라디우스 4~8px, pill/9999px 금지
- 본문 28px 이상

액센트: Stripe Purple #665EFD (밝은 다크용 버전) 슬라이드당 1색
모션: 240ms fade + 12px Y

시그니처 슬라이드: Ruby→Magenta 그라데이션 메시 또는 Brand Dark 풀블리드 추천

주제: [주제]
청중: [청중]
슬라이드 수: [n]장
```
