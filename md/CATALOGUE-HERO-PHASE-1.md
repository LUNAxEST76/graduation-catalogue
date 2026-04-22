# Claude Code 작업 지시 · Catalogue Hero 섹션

## 배경

Claude Design 에서 Hero 디자인 시도했지만 refinement 반복으로 결과 품질 저하됨.
Claude Design 포기하고 Claude Code 에서 직접 Three.js 로 구현.

## 프로젝트 현재 상태

- 위치: `C:/Graduation Catalogue/`
- 프레임워크: Astro 6.1 + React 19 + Tailwind 4 + Three.js 0.184
- GitHub: `LUNAxEST76/graduation-catalogue` · main 브랜치
- `@react-three/fiber 9`, `@react-three/drei 10` 설치 완료
- 현재 `src/pages/index.astro` 는 Astro 기본 빈 페이지

## 참조 자료 위치

`C:/_cpj-reference/` 에 CPJ 디자인 시스템 백업됨:
- `src/styles/tokens.css` · 색 · 간격 · 타이포 토큰
- `src/styles/global.css` · 전역 스타일
- `src/styles/fonts.css` · 폰트 설정
- `tailwind.config.mjs` · Tailwind 3 config (Tailwind 4 로 이식 필요)
- `src/components/ui/` · 38 개 컴포넌트 참조용

## 작업 목표

`src/pages/index.astro` 를 Catalogue Hero 섹션으로 구현.
Sandra AI 랜딩 페이지 스타일의 고급 시각 디자인.

## Hero 섹션 사양

### 레이아웃 구조

- 전체 viewport 검정 배경 (#000000)
- 중앙에 rounded card container (border-radius 24px)
- 카드 크기: 90vw × 100vh, max-width 1600px, 중앙 정렬
- 카드 내부 패딩: 상하 40px, 좌우 60px

### 카드 내부 구조 (위에서 아래로)

1. **상단 nav pill** · 카드 상단 중앙, 고정 glass morphism
2. **중앙 텍스트 영역** · 세로 중앙 정렬
   - Chapter label (작음)
   - 메인 타이틀 (아주 큼)
   - Subtitle (중간)
   - Credits (작음)
3. **파티클 구체** · 화면 중앙 하단부, 큼 (viewport 높이의 50~60%)
4. **CTA 버튼** · sphere 아래
5. **Bottom glow** · 카드 최하단 강한 saffron 광원

### 색 팔레트

```css
--bg-outer: #000000;
--card-bg-top: #1F1A24;      /* deep warm plum */
--card-bg-mid: #2A1F30;      /* deeper plum */
--glow-saffron: #EBA668;      /* bottom glow */
--glow-gold: #F4C989;         /* gold shimmer highlight */
--text-cream: #F5EBD9;        /* primary text */
--text-dim: rgba(245, 235, 217, 0.58);   /* subtitle */
--text-tertiary: rgba(245, 235, 217, 0.40); /* credits */
--accent-saffron: #EBA668;    /* buttons · highlights */
```

### 타이포그래피

폰트:
- Display: 고급 sans-serif (Inter Display · Neue Haas Grotesk Display · 또는 Inter variable)
- 시스템 폰트 fallback

크기 및 weight:
- 메인 타이틀 "Where Sounds Breathe":
  - "Where" · weight 200 · font-size clamp(4rem, 10vw, 9rem)
  - "Sounds" · weight 700 · italic · saffron-to-gold gradient
  - "Breathe" · weight 200
  - letter-spacing: -0.02em
  - line-height: 1

- Subtitle: font-size 18px · weight 400 · opacity 0.7
- Credits: font-size 13px · weight 500 · uppercase · letter-spacing 0.15em · opacity 0.5
- Chapter label: font-size 12px · uppercase · letter-spacing 0.2em · saffron dot 앞에

### Nav Pill

구조:
- display: flex · justify-content: space-between · align-items: center
- padding: 10px 14px
- border-radius: 999px
- background: rgba(245, 235, 217, 0.04)
- backdrop-filter: blur(24px) saturate(180%)
- border: 1px solid rgba(245, 235, 217, 0.08)

내부:
- 좌측: 작은 로고 mark (16×16 rounded square, saffron glow) + "Where Sounds Breathe" (weight 500, 14px)
- 우측: 두 버튼
  - "Watch" · solid saffron fill · saffron glow (box-shadow)
  - "About" · outlined glass

### CTA 버튼

"Begin the experience"
- padding: 16px 32px
- border-radius: 999px
- background: linear-gradient(plum → saffron)
- border: 1px solid saffron
- saffron glow (box-shadow: 0 0 40px rgba(235, 166, 104, 0.4))
- 왼쪽에 작은 saffron dot indicator

### Bottom Glow

카드 하단 강한 radial gradient:
- position: absolute, bottom 0
- 높이: 40~50% of card height
- background: radial-gradient(ellipse at bottom, rgba(235, 166, 104, 0.6) 0%, rgba(235, 166, 104, 0.2) 40%, transparent 80%)
- blur 필터로 부드럽게

## 파티클 구체 구현 · Three.js

### 설치 확인 (이미 설치됨)

```
three
@react-three/fiber
@react-three/drei
```

### 구현 방식

새 React 컴포넌트 생성:
- 경로: `src/components/ParticleSphere.tsx`
- Astro 페이지에서 `client:load` 로 로드

### 파티클 사양

- 파티클 수: 3000~5000
- 구체 반지름: 3 units
- 파티클 크기: 0.02~0.04 units (랜덤)
- 분포: Fibonacci sphere 알고리즘으로 균등 분포
- 각 파티클마다 미세 랜덤 offset

### 파티클 색

- Base color: `#EBA668` (saffron)
- 일부 파티클 (5~10%) 은 밝은 gold `#F4C989`
- 가장자리 파티클은 glow 효과 강함

### 애니메이션

Frame loop 에서:
- 전체 구체 slow rotation (Y축 0.1 rad/s)
- 각 파티클 개별 pulse (sin 함수 기반, 0.8~1.2 scale)
- breathing 효과: 전체 scale 주기 6초로 0.95 ↔ 1.05

### 중앙 Play 버튼

구체 정확히 중앙에 HTML 오버레이로:
- 48×48 원형
- glass morphism
- 흰색 play 삼각형 아이콘

### Glow 효과

- Three.js BufferGeometry + PointsMaterial + transparent blending
- sizeAttenuation true
- Additive blending 으로 겹침 시 더 밝아짐
- PostProcessing 은 일단 생략 (성능 우선)

### 반응성 (나중에)

- Audio reactivity: 나중에 Web Audio API 연결
- Mouse interaction: 나중에 추가
- 지금은 정적 breathing 만

## 컴포넌트 파일 구조

```
src/
├── pages/
│   └── index.astro              · Hero 섹션 메인
├── components/
│   ├── ParticleSphere.tsx       · Three.js R3F 파티클 구체
│   ├── NavPill.astro            · 상단 nav
│   ├── HeroTitle.astro          · 메인 타이틀 영역
│   └── CTAButton.astro          · 버튼
└── styles/
    ├── global.css               · Tailwind directives + 변수
    └── tokens.css               · CPJ 에서 이식한 토큰
```

## 단계별 구현 순서

### Step 1 · Styles 이식

1. `C:/_cpj-reference/src/styles/tokens.css` 읽어서 색 · 간격 · 타이포 값 파악
2. Tailwind 4 방식으로 이식 (`@theme` 블록 사용)
3. `src/styles/global.css` 에 기본 설정 + 변수 정의
4. `src/styles/fonts.css` 참조해서 폰트 설정 (필요 시 Google Fonts 대안 사용)

### Step 2 · 기본 레이아웃

`src/pages/index.astro` 를 다음으로 교체:
- 전체 화면 검정 배경
- 중앙 card container
- 카드 안 세 영역 (top nav · center text · bottom with sphere + CTA)
- Bottom glow
- 이 단계에서는 파티클 구체 자리에 placeholder div

### Step 3 · 타이포그래피 완성

- "Where Sounds Breathe" 3 단어 각각 다른 weight
- "Sounds" 에 saffron-to-gold gradient 적용
- Subtitle · credits 완성

### Step 4 · Nav + CTA

- Nav pill 컴포넌트
- CTA button 컴포넌트
- Glass morphism 효과 (backdrop-filter)

### Step 5 · 파티클 구체

- `ParticleSphere.tsx` 컴포넌트 작성
- Fibonacci sphere 알고리즘으로 3000 파티클 배치
- breathing animation
- `client:load` 로 index.astro 에 로드
- 중앙 play 버튼 오버레이

### Step 6 · Bottom glow

- Radial gradient
- Blur 효과
- Saffron 팔레트

### Step 7 · 최종 조정

- 반응형 (mobile · tablet · desktop)
- 성능 체크
- 접근성 (ARIA, focus states)

## 검증

각 step 완료 후:
- `npm run dev` 로 브라우저 확인
- 스크린샷 찍어서 공유
- 다음 step 진행 전 확인 받기

## 중요 원칙

1. Step 하나씩 진행. 한 번에 여러 step 묶지 말 것.
2. 각 step 완료 시 git commit.
3. CPJ 컴포넌트 ui/ 폴더의 코드는 참조만. 직접 import 하지 말 것. (Tailwind 버전 차이로 안 됨)
4. Three.js 성능 체크: 파티클 수는 성능 안 좋으면 2000 까지 줄여도 됨.
5. 모바일에서 파티클 구체는 resolution 낮추거나 static 이미지로 대체 고려.

## 참고 이미지

Sandra AI 랜딩 페이지 레퍼런스 · 이미 Claude Design 에 업로드됨.
필요하면 사용자가 Claude Code 에 직접 업로드 가능.

## 작업 시작

Step 1 · Styles 이식 부터 시작.
`C:/_cpj-reference/src/styles/tokens.css` 파일 읽고 내용 확인 후 Tailwind 4 구조로 어떻게 이식할지 계획 먼저 공유.
계획 승인 후 실제 파일 생성 진행.
