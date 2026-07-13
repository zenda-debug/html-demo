# base-rule.md

`SLIDE-{design}.md` 디자인 명세 전체에 공통 적용되는 규칙. 슬라이드 생성 요청 시 선택한 디자인 명세와 **함께 첨부**하여 시각 시스템 + 구현 안전성을 동시에 보장.

---

## 1. 공통 보장 사항

모든 디자인이 만족해야 하는 baseline:

- **캔버스**: 16:9 1920×1080
- **본문 대비**: WCAG AAA, 최소 12:1
- **본문 최소 크기**: 28px (3m 거리 가독성)
- **밀도**: 한 슬라이드 80단어 이하
- **한글 폴백**: `Pretendard Variable` — 한글이 들어가는 모든 요소의 `font-family` 스택에 반드시 포함 (§3 폰트 계약 참조)
- **자유도 3-tier**: 🔒 LOCKED (절대 변경 불가) / 🟡 GUIDED (권장) / 🟢 FREE (자유)
- **분배**: 70 / 20 / 10 (baseline / 변주 / 시그니처)

각 디자인별 토큰(컬러·폰트·시그니처 기법)은 해당 `SLIDE-*-dark.md` 참조.

---

## 2. HTML 구조

슬라이드는 **베이스 클래스 + 변주 클래스** 두 클래스 조합:

```html
<div class="deck">
  <div class="stage">
    <section class="slide cover active">…</section>
    <section class="slide section-divider">…</section>
    <section class="slide metric">…</section>
    <!-- … -->
  </div>
</div>
<div class="hud"><span class="counter">1 / 6</span></div>
```

- `.slide` = **베이스** (모든 슬라이드 공통, 풀블리드 보장)
- `.cover`, `.section-divider`, `.metric` 등 = **변주** (디자인 시그니처)

### 🔒 슬라이드 카운터 위치 (LOCKED)

`.hud`(슬라이드 번호 카운터)는 **반드시 우측 상단** 고정. 어떤 디자인에서도 좌측·하단·중앙으로 옮기지 않는다.

- 모든 슬라이드에서 동일한 위치 — 청중이 진행률을 한 곳에서 추적
- 우측 상단은 슬라이드 콘텐츠(헤드라인·메트릭) 시선 흐름과 거의 겹치지 않음
- 발표자 노트·로고는 통상 좌측에 배치되므로 우측 상단이 가장 충돌 적음
- 색상·배경·블러·라디우스 등 시각 스타일은 디자인별 자유 (🟢 FREE)

```css
.hud {
  position: fixed;
  top: 24px; right: 32px;   /* 좌측·하단·중앙 금지 */
  z-index: 100;
}
```

슬라이드 내부에 별도의 "XX / N" 페이지 마커를 디자인 요소로 둘 수 있으나, 이는 변주 디자인 자유. **공통 `.hud` 카운터는 위 위치 계약을 깨면 안 됨**.

---

## 3. CSS 계약 (Implementation Contract)

### 🔒 베이스 `.slide` 규칙 (LOCKED)

```css
.slide {
  position: absolute; inset: 0;     /* 1920×1080 풀블리드 보장 */
  opacity: 0;
  transition: opacity var(--slide-transition, 240ms) var(--slide-ease, ease);
  pointer-events: none;
  overflow: hidden;
  background: var(--canvas);
}
.slide.active { opacity: 1; pointer-events: auto; }
```

### 🔒 변주 클래스에서 재선언 금지

다음 속성을 변주에서 재선언하면 베이스의 풀블리드 계약이 깨짐:

- `position`
- `inset` / `top` / `right` / `bottom` / `left`
- `width` / `height`

**가장 자주 발생하는 안티패턴**: 자식 `position: absolute` 자리잡기를 위해 변주에 `position: relative` 추가
→ **불필요**. `.slide`가 이미 `position: absolute`라서 자식의 positioning context로 충분히 작동.

```css
/* ❌ 안티패턴 — .slide의 absolute를 cascade에서 덮어써서 inset:0 무력화 → 풀블리드 깨짐 */
.section-divider {
  background: var(--accent);
  display: grid;
  position: relative;
}

/* ✅ 정답 — position 재선언 없음. 자식 absolute는 .slide의 context를 그대로 활용 */
.section-divider {
  background: var(--accent);
  display: grid;
}
```

### 🟢 변주에서 자유롭게 override 가능

- **시각**: `background`, `color`, `padding`, `border`, `box-shadow`, `border-radius`
- **레이아웃**: `display`, `grid-*`, `flex-*`, `gap`, `align-*`, `justify-*`
- **타이포**: `font-*`, `letter-spacing`, `line-height`, `text-*`
- **자식 효과**: 자식 요소의 `transform`, `position: absolute` (베이스를 context로 사용)

### 🔒 모든 폰트 토큰에 한글 폴백 포함 (LOCKED)

> **모든 `--font` 토큰 스택은 마지막에 `'Pretendard Variable'`을 한글 폴백으로 포함해야 한다.**
> generic(`sans-serif`/`monospace`)은 그 뒤에 둔다.

발표자료에 쓰는 영문 폰트(`Archivo Black`, `Inter`, `JetBrains Mono` 등)와 모노 폴백(`IBM Plex Mono`, `ui-monospace`)은 **한글 글리프가 없다**. 스택에 Pretendard가 없으면 브라우저가 한글 지원 폰트를 못 찾고 **OS 기본 폰트(맑은 고딕/굴림 등)로 fallback** → 나머지 텍스트와 톤이 어긋나 "폰트가 이상한" 결과가 된다.

폰트 폴백은 **글자 단위**로 동작하므로, 스택에 Pretendard를 넣어두면 `"01 — 현실"` 같은 혼합 텍스트도 `01 —`은 모노, `현실`은 Pretendard로 자동 렌더된다. 라벨·eyebrow·스텝 등에 모노 톤을 유지하면서 한글도 안전하게 표시되고, 나중에 한글을 추가해도 깨지지 않는다.

```css
:root{
  --display:'Archivo Black','Pretendard Variable',system-ui,sans-serif;             /* ✅ */
  --body:   'Inter','Pretendard Variable',system-ui,sans-serif;                     /* ✅ */
  --kr:     'Pretendard Variable','Inter',system-ui,sans-serif;                     /* ✅ 한글 우선 */
  --mono:   'JetBrains Mono','IBM Plex Mono','Pretendard Variable',ui-monospace,monospace; /* ✅ Pretendard를 generic 앞에 */
}

/* ❌ 안티패턴 — 모노 스택 끝에 generic만 두고 Pretendard 누락 → 한글이 OS 폰트로 깨짐 */
--mono:'JetBrains Mono','IBM Plex Mono',ui-monospace,monospace;
```

- **순수 한글 라벨**(예: "사람이 가장 개입하는 단계")은 `--kr`을 쓰면 의도가 더 명확하다. 단 위 계약대로 `--mono`여도 Pretendard 폴백으로 정상 렌더된다.
- **`text-transform:uppercase`는 한글에 무효** — 한글이 섞인 라벨엔 자간(letter-spacing)만으로 라벨 톤을 낸다.
- **오프라인(로컬 폰트) 환경에서도 동일** — `./fonts`의 로컬 woff2도 라틴 폰트는 한글 글리프가 없으므로, 로컬 `@font-face`에 반드시 `Pretendard Variable`을 함께 번들하고 스택에 포함시킨다.

---

## 4. 슬라이드 스테이지 (뷰포트 스케일링)

캔버스는 항상 1920×1080. 뷰포트에 맞춰 비례 축소:

```css
.deck {
  position: fixed; inset: 0;
  display: flex; align-items: center; justify-content: center;
  background: var(--canvas);
}
.stage {
  width: 1920px; height: 1080px;
  position: relative;
  transform-origin: center;
}
```

### 🔒 F11 전체화면 견고화 (LOCKED)

> **F11 전환은 `resize`가 "확정 전 중간 크기"로 발생하거나 최종 크기 확정 후 `resize`가 누락될 수 있다. 단발 `resize→fit`만으로는 stage가 전환 직전 창 크기로 남아 "전체화면인데 4:3 박스로만 보이는" 현상이 생긴다.** 특히 고DPI(2560×1600·2880×1800 등, OS 배율 150~200%) 환경에서 리사이즈 안정이 늦어 잘 드러난다.

세 가지를 반드시 지킨다:

1. **더블 `requestAnimationFrame`으로 측정** — 레이아웃이 확정된 뒤에 `innerWidth/innerHeight`를 읽는다.
2. **지연 재보정** — F11의 늦거나 누락되는 최종 리사이즈를 잡기 위해 전환 후 `setTimeout`으로 한두 번 더 `fit()`.
3. **`fullscreenchange`·`orientationchange`·`visualViewport`에도 연결** — JS Fullscreen API 경로·화면 회전·배율 변화까지 커버.

```js
function fit() {
  const s = Math.min(innerWidth / 1920, innerHeight / 1080);
  document.querySelector('.stage').style.transform = `scale(${s})`;
}

let _fitRAF;
function refit() {
  cancelAnimationFrame(_fitRAF);
  _fitRAF = requestAnimationFrame(() => requestAnimationFrame(fit)); // ① 레이아웃 확정 후 측정
  setTimeout(fit, 120);   // ② F11 전환 타이밍 보정
  setTimeout(fit, 400);   //    (늦거나 누락되는 최종 resize 대비)
}

addEventListener('resize', refit);
addEventListener('fullscreenchange', refit);   // ③ JS Fullscreen API 경로
addEventListener('orientationchange', refit);
if (window.visualViewport) visualViewport.addEventListener('resize', refit); // 배율/줌
fit();
```

```js
/* ❌ 안티패턴 — 단발 resize→fit. F11 중간/누락 resize에 취약해 고DPI에서 4:3 박스로 남음 */
addEventListener('resize', fit); fit();
```

---

## 5. 네비게이션 & 레이저 포인터 (공통 패턴)

**키보드 전용** (클릭 네비게이션 없음 — 발표 중 의도치 않은 슬라이드 이동 방지).

| 키 | 동작 |
|----|------|
| `→` / `Space` / `PageDown` | 다음 슬라이드 |
| `←` / `PageUp` | 이전 슬라이드 |
| `Home` / `End` | 처음 / 마지막 |
| `L` | 레이저 포인터 토글 |
| `Esc` | 레이저 포인터 끄기 |

```css
/* 레이저 포인터 (디자인 공통, 색상 변경 금지 — 발표 도구 컨벤션) */
.laser {
  position: fixed;
  width: 22px; height: 22px;
  border-radius: 50%;
  background: radial-gradient(circle, #ff2d2d 0%, #ff2d2d 30%, rgba(255,45,45,0.55) 55%, rgba(255,45,45,0) 80%);
  box-shadow: 0 0 28px 8px rgba(255,45,45,0.45);
  pointer-events: none;
  transform: translate(-50%, -50%);
  z-index: 9999;
  display: none;
}
.laser.active { display: block; }
body.laser-mode, body.laser-mode * { cursor: none !important; }
```

```js
const slides = document.querySelectorAll('.slide');
const counter = document.querySelector('.hud .counter');
let i = 0;

function go(n) {
  i = Math.max(0, Math.min(slides.length - 1, n));
  slides.forEach((s, idx) => s.classList.toggle('active', idx === i));
  counter.textContent = `${i + 1} / ${slides.length}`;
}

// Laser pointer (L 키로 토글, Esc로 끄기)
const laser = document.createElement('div');
laser.className = 'laser';
document.body.appendChild(laser);
let laserOn = false;
function toggleLaser(state) {
  laserOn = (state === undefined) ? !laserOn : state;
  laser.classList.toggle('active', laserOn);
  document.body.classList.toggle('laser-mode', laserOn);
}

addEventListener('mousemove', (e) => {
  if (!laserOn) return;
  laser.style.left = e.clientX + 'px';
  laser.style.top  = e.clientY + 'px';
});

addEventListener('keydown', (e) => {
  if (e.key === 'ArrowRight' || e.key === ' ' || e.key === 'PageDown') { e.preventDefault(); go(i + 1); }
  if (e.key === 'ArrowLeft'  || e.key === 'PageUp')                    { e.preventDefault(); go(i - 1); }
  if (e.key === 'Home') go(0);
  if (e.key === 'End')  go(slides.length - 1);
  if (e.key === 'l' || e.key === 'L') toggleLaser();
  if (e.key === 'Escape' && laserOn)  toggleLaser(false);
});
```

각 디자인별 트랜지션 시간/이징은 다음 섹션과 해당 `SLIDE-*.md` 의 Motion 섹션 참조.

---

## 6. 전환 효과 (Transition Visibility)

> 🔒 **원칙: 슬라이드 전환은 발표자도 청중도 "지금 넘어갔다"가 또렷이 인지되어야 한다.**
> 단순 fade-only는 변화를 놓치기 쉬움. 발표 환경(스크린·프로젝터·줌)에서는 더더욱.

### 🔒 LOCKED — 모든 디자인 공통 baseline

1. **이중 모션 조합 필수**: `opacity` 변화 단독 금지. `opacity + translate` / `opacity + scale` / `opacity + blur` 중 최소 1조합.
2. **슬라이드 자체 전환 + 자식 stagger 진입**의 2단 구조.
   - 슬라이드 자체는 `opacity`만 (부모 `transform` + 자식 `transform`은 좌표계가 겹쳐 충돌 위험).
   - 자식 stagger가 "확실히 보이는" 변화량을 담당.
3. **총 진입 시간 0.9 ~ 1.5초** (슬라이드 fade-in + 마지막 자식 stagger 도착까지).
4. **슬라이드 자체 트랜지션 최소 360ms** — 그 이하는 발표 환경에서 인지 불가.

### 🔒 베이스 CSS 패턴

```css
:root {
  --slide-transition: 400~600ms;   /* 디자인별 자유, 최소 360ms */
  --slide-ease: ...;                /* 디자인별 — spring / easeOut / linear 등 */
  --child-ease:  cubic-bezier(0.16, 1, 0.3, 1);  /* 권장: easeOutExpo — 도착감 또렷 */
}

/* 슬라이드 자체 (opacity만) */
.slide {
  position: absolute; inset: 0;
  opacity: 0;
  transition: opacity var(--slide-transition) var(--slide-ease);
  pointer-events: none;
}
.slide.active { opacity: 1; pointer-events: auto; }

/* 직계 자식 stagger 진입 (시그니처 요소는 :not()으로 제외하고 별도 처리) */
.slide > *:not(.sticky) {
  opacity: 0;
  transform: translateY(36~48px);
  transition: opacity 700ms var(--child-ease),
              transform 700ms var(--child-ease);
}
.slide.active > *:not(.sticky) { opacity: 1; transform: translateY(0); }

.slide.active > *:nth-child(1) { transition-delay: 140ms; }
.slide.active > *:nth-child(2) { transition-delay: 310ms; }
.slide.active > *:nth-child(3) { transition-delay: 480ms; }
.slide.active > *:nth-child(4) { transition-delay: 650ms; }
.slide.active > *:nth-child(5) { transition-delay: 820ms; }
```

### 🔒 재현 패턴 (Re-entry Replay)

> **모든 슬라이드 진입 효과는 매 진입마다 처음부터 다시 재현되어야 한다.**
> 발표 중 질문·되돌아가기로 같은 슬라이드를 두 번 거치는 경우가 흔하다. "최초 1회만" 작동하는 효과는 발표 환경에 부적합.

**CSS 효과 — 자동 양방향. 추가 작업 불필요**:

`.active` 클래스가 토글되면 CSS transition이 자동으로 양방향 재생된다. 위의 베이스 CSS 패턴이 이미 이를 만족.

```css
/* 비활성·활성 양쪽에 opacity/transform 정의되어 있어야 자동 양방향 작동 */
.slide > *:not(.sticky)        { opacity: 0; transform: translateY(44px); transition: ... 720ms ...; }
.slide.active > *:not(.sticky) { opacity: 1; transform: translateY(0); }
```

- 슬라이드를 떠나면 자식들이 다시 `opacity: 0` + `translateY(44px)`로 역재생 (페이드아웃)
- 다시 진입하면 fresh하게 stagger 재시작

**JS 효과 — 명시적 reset + retrigger 필수**:

JS로 구현한 효과(카운트업·차트·SVG draw·typewriter 등)는 CSS와 달리 클래스 토글을 자동으로 감지하지 않는다. `go()` 안에서 매번 트리거 함수를 호출하고, 트리거 함수는 ① 상태 reset ② 이전 timer/RAF 취소 ③ 새로 시작의 3단계를 반드시 수행.

```js
function go(n) {
  i = Math.max(0, Math.min(slides.length - 1, n));
  slides.forEach((s, idx) => s.classList.toggle('active', idx === i));
  counter.textContent = `${i + 1} / ${slides.length}`;
  triggerCounters(slides[i]);     // ← 매 진입마다 명시적 호출
  // 추가 JS 효과가 있다면 여기에 함께 트리거 (triggerCharts, triggerTypewriter 등)
}

function triggerCounters(slide) {
  slide.querySelectorAll('[data-count-to]').forEach(host => {
    const target   = parseFloat(host.dataset.countTo);
    const duration = parseInt(host.dataset.countDuration) || 1400;
    const decimals = parseInt(host.dataset.countDecimals) || 0;
    const delay    = parseInt(host.dataset.countDelay)    || 380;
    const valueEl  = host.querySelector('.count-value') || host;

    valueEl.textContent = decimals > 0 ? (0).toFixed(decimals) : '0';  // ① 상태 reset
    clearTimeout(host._countTO);                                       // ② 이전 timer 취소
    host._countTO = setTimeout(() => {
      animateCount(valueEl, target, duration, decimals);               // ③ 새 시작
    }, delay);
  });
}

function animateCount(el, target, duration, decimals) {
  const start = performance.now();
  const ease = t => 1 - Math.pow(1 - t, 4);    // easeOutQuart
  function tick(now) {
    const t = Math.min(1, (now - start) / duration);
    const v = target * ease(t);
    el.textContent = decimals > 0
      ? v.toFixed(decimals)
      : Math.round(v).toLocaleString('en');
    if (t < 1) el._countRAF = requestAnimationFrame(tick);
  }
  if (el._countRAF) cancelAnimationFrame(el._countRAF);                // ← 이전 RAF 취소
  el._countRAF = requestAnimationFrame(tick);
}
```

**시작 delay 동기화**: JS 효과의 시작 delay는 슬라이드 stagger 첫 자식의 도착(140 + 720 ≈ 860ms) 이전, 보통 **300~500ms** 사이에서 시작하도록 맞춘다. 너무 빠르면 자식이 아직 보이지 않은 상태에서 숫자만 돌고, 너무 늦으면 정적인 0이 오래 보여 어색.

### 🟡 GUIDED — 디자인별 권장

- **방향성은 디자인 톤에 맞춰 선택**:
  - 미니멀·에디토리얼(Notion/Stripe/Figma) → `translateY(36~48px)` + fade
  - 시네마틱·다크(Apple/Verge/Linear) → `translateY` + 미세 `scale(0.96→1)` 또는 `blur(6px→0)`
  - 블루프린트·테크(Together) → `translateY` + 미세 `scale` + 격자 fade
- **시그니처 요소는 baseline과 다르게 등장**:
  - sticky note / paste-up → 회전 각도 0° → 최종 각도, `scale(0.85→1)`
  - 거대 메트릭 숫자 → `scale(0.94→1)` 또는 더 큰 `translateY`로 무게감 표현
  - 풀블리드 컬러 블록 → 색상 자체는 `opacity`만, 위 텍스트는 stagger
- **easing은 디자인 톤의 일부**:
  - spring-like `cubic-bezier(0.32, 0.72, 0, 1)` — 친근·생기
  - easeOutExpo `cubic-bezier(0.16, 1, 0.3, 1)` — 도착감·고급
  - easeOutQuint `cubic-bezier(0.22, 1, 0.36, 1)` — 부드러움
  - linear — 의도적 무미·블루프린트

### 🚫 금지 패턴 (Don't)

| 안티패턴 | 왜 금지 |
|---------|---------|
| `transition: opacity 200ms` 단독 | 너무 빠르고 너무 약함 — 변화를 인지 못함 |
| 슬라이드 자체에 `transform: translateY(...)` 적용 후 자식에도 `transform` | 좌표계 충돌 — 자식 모션이 부모 모션에 흡수되어 사라지는 듯 보임 |
| stagger 없이 슬라이드 통째로 한 번에 fade-in | "단계가 보이는" 시그니처를 살리지 못함 — 정적 느낌 |
| 모든 자식에 같은 `transition-delay` | stagger의 의미 없음 — 순차 인지 효과 소실 |
| 자식 `transform`에 시그니처 요소(`.sticky` 등)의 회전 각도 무시하고 일률 `translateY` | 시그니처 요소의 paste-up 회전이 풀려버림 — `:not()` 으로 제외하고 별도 진입 정의 |
| JS 효과를 `IntersectionObserver` 로 "최초 1회만" 트리거 | 슬라이드 재진입 시 효과 사라짐 — 발표 중 되돌아가기가 흔함 |
| JS 효과를 `go()` 안에서 트리거하지 않고 페이지 로드 시 한 번만 실행 | 같은 문제 — 최초 활성 슬라이드만 작동, 나머지는 정적 |
| JS 효과 트리거에서 이전 timer / RAF 취소 누락 | 빠르게 슬라이드를 왔다갔다하면 카운터가 겹쳐 돌면서 숫자가 튐 |

---

## 7. 호출 패턴

```
[base-rule.md + SLIDE-{name}-dark.md 첨부]

주제: ...
청중: ...
슬라이드 수: ...장
핵심 메시지: ...
```

- `base-rule.md`: 구조 + 구현 계약 (이 파일)
- `SLIDE-{name}-dark.md`: 디자인 토큰 (컬러·폰트·시그니처)

---

## 라이센스 / 출처

`SLIDE-*-dark.md`는 [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (MIT) 의 DESIGN.md에서 슬라이드용으로 추출·재가공. 공개된 브랜드의 시각 토큰을 reverse-engineering한 자료로, 상업적 사용 시 각 브랜드의 트레이드마크 정책 확인 필요 (개인·학습 목적 사용은 자유).
