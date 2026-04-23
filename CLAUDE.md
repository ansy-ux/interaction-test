# 링크셀러 메인 페이지 퍼블리싱

## 프로젝트 개요
- 기술 스택: HTML / CSS / Vanilla JS
- 반응형: Mobile-First, Tailwind 브레이크포인트 기준 (sm:640 / md:768 / lg:1024 / xl:1280)
- 피그마 파일: https://www.figma.com/design/4FwZPhReAqcTNu0m8F1RNP/Untitled?node-id=1-256

---

## 파일 구조
```
vscode-test/
├── index.html
├── style.css
├── main.js
└── public/
    └── images/
        ├── logo_linkseller.png
        ├── mainvisual_phone_bg.png
        ├── mainvisual_sch_box1.png   ← SCHEDULE 카드
        ├── mainvisual_sch_box2.png   ← 스킨케어 카드
        ├── mainvisual_sch_box3.png   ← BEST 상품 카드
        ├── mainvisual_sch_box4.png   ← 의자 플로팅 카드 + 점선
        ├── mainvisual_youtube.png
        ├── mainvisual_insta.png
        ├── mainvisual_blog.png
        └── 완성본.png                ← 비주얼 영역 레퍼런스 이미지
```

---

## 오늘 완료한 작업

### 1. 네비게이션
- 로고 (`logo_linkseller.png`) 이미지 적용
- 메뉴: 템플릿 / 고객센터(드롭다운 화살표 SVG)
- 로그인 버튼: `#7c20b0` 퍼플 pill 형태
- 모바일: 햄버거 버튼 → 풀스크린 오버레이 메뉴 (X 전환 애니메이션)
- `md(768px)+`: 인라인 가로 메뉴로 자동 전환
- `main.js`에서 열기/닫기 및 링크 클릭 시 닫힘 처리

### 2. 히어로 섹션 레이아웃
- 배경색: `#f7eafe` (라벤더)
- 모바일: 텍스트 → 비주얼 세로 스택
- `md(768px)+`: 텍스트 좌 / 비주얼 우 2컬럼
- `lg(1024px)+`: 비주얼이 히어로 섹션 하단에 여백 없이 정렬 (`align-self: flex-end`, `padding-bottom: 0`)
- 텍스트 영역: 수직 중앙 유지

### 3. 히어로 비주얼 합성 방식
- 모든 이미지가 동일한 **1366×1136px 캔버스** 공유 확인
- 투명 여백이 내장되어 있어 `position: absolute; top:0; left:0; width:100%`로 쌓기만 하면 완성본과 일치
- 개별 좌표 지정 불필요

### 4. 비주얼 레이어 구성 (z-index 순서)
| 레이어 | 파일 | 클래스 |
|--------|------|--------|
| 1 (맨 뒤) | mainvisual_phone_bg.png | `.vl--phone` |
| 2 | mainvisual_sch_box4.png | `.vl--box4` |
| 3 | mainvisual_sch_box3.png | `.vl--box3` |
| 4 | mainvisual_sch_box2.png | `.vl--box2` |
| 5 | mainvisual_sch_box1.png | `.vl--box1` |
| 6 | mainvisual_blog.png | `.vl--blog` |
| 7 | mainvisual_insta.png | `.vl--insta` |
| 8 (맨 앞) | mainvisual_youtube.png | `.vl--youtube` |

### 5. 애니메이션
- **폰**: 처음부터 표시 (애니메이션 없음)
- **카드 4종**: 위(-80px)→아래 페이드인, 10s 반복 사이클
  - 등장 순서: SCHEDULE(box1) → 스킨케어(box2) → BEST(box3) → 의자+점선(box4)
  - 각 카드 0.8s 간격으로 순차 등장, 1.2s 동안 페이드인
  - 전체 등장 후 2초 유지 → 동시 페이드아웃(1s) → 반복
  - 키프레임: `cycle-box1` ~ `cycle-box4` (각각 독립 정의)
- **소셜 아이콘 3종**: 둥실둥실 플로팅 (`float` 3s infinite, 각각 0 / 0.8s / 1.6s 딜레이)

---

## 내일 이어서 할 작업

### 우선순위 높음
- [ ] 콘텐츠 섹션 퍼블리싱 (피그마 시안 확인 후 작업)
- [ ] 푸터 퍼블리싱

### 추가 검토 필요
- [ ] 태블릿(md) 해상도에서 비주얼 크기 및 레이아웃 확인
- [ ] 고객센터 드롭다운 메뉴 실제 동작 구현 여부 결정
- [ ] 크로스 브라우저 확인 (Safari `aspect-ratio` 지원 등)
- [ ] 이미지 최적화 (1366×1136 PNG 파일 용량 확인)
