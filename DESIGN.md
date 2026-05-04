# Design System -- MindFlow

## Product Context
- **What this is:** 팀 협업 PKM(Personal Knowledge Management) + AI RAG 검색 시스템
- **Who it's for:** 개발자, 연구원, 팀 리더 (지식 노동자)
- **Space/industry:** PKM / Note-taking (Obsidian, Notion, Logseq 경쟁)
- **Project type:** Web app (Flutter Web) + Mobile app (Flutter Android)
- **Memorable thing:** "함께 쓰는 지식 공간" -- 혼자 쓰는 도구가 아니라 팀이 함께 지식을 쌓는 공간

## Aesthetic Direction
- **Direction:** Industrial/Utilitarian
- **Decoration level:** Intentional (미세한 텍스쳐, 그레인, 레이어 분리)
- **Mood:** Obsidian보다 따뜻하고, Notion보다 깊이 있는 진지한 도구. 지식 노동자가 하루 종일 열어두는 공간.
- **Reference sites:** Obsidian (기능 참조), Linear (UI 품질 참조), Raycast (다크 모드 참조)
- **Anti-patterns:** 보라색 그라데이션, 3컬럼 아이콘 카드, 센터 정렬 남용, 버블 radius 통일, placeholder-as-label

## Typography
- **Display/Hero:** Pretendard Bold -- 한국어 최적화, 깔끔한 기하학적 산세리프
- **Body:** Pretendard Regular -- 16px, line-height 1.6, 장문 노트 가독성
- **UI/Labels:** Pretendard Medium -- 14px, 버튼/라벨/탭
- **Data/Tables:** JetBrains Mono -- tabular-nums, 고정폭 숫자 정렬
- **Code:** JetBrains Mono -- 코드 블록, 인라인 코드
- **Markdown rendering:** Pretendard Regular 18px/1.7 -- 읽기 모드에서 약간 더 큰 본문
- **Loading:** Pretendard는 CDN (https://cdn.jsdelivr.net/gh/orioncactus/pretendard/), JetBrains Mono는 Google Fonts
- **Dark mode adjustment:** 다크 모드에서 font-weight 한 단계 올림 (Regular→Medium, Medium→SemiBold)
- **Scale:**
  - xs: 12px (캡션, 타임스탬프)
  - sm: 14px (UI 라벨, 보조 텍스트)
  - base: 16px (본문)
  - lg: 18px (마크다운 렌더링 본문)
  - xl: 20px (섹션 제목)
  - 2xl: 24px (페이지 제목)
  - 3xl: 32px (대시보드 히어로)

## Color
- **Approach:** Restrained -- 단일 액센트 + warm neutral
- **Primary:** #3B82F6 (Blue 500) -- 링크, CTA, 활성 상태, 위키 링크
- **Surfaces:**
  - Light background: #FAFAF9 (Stone 50)
  - Light surface: #FFFFFF
  - Dark background: #171717 (Neutral 900)
  - Dark surface: #262626 (Neutral 800)
- **Text:**
  - Light primary: #1C1917 (Stone 900)
  - Light secondary: #78716C (Stone 500)
  - Dark primary: #E7E5E4 (Stone 200, off-white -- halation 방지)
  - Dark secondary: #A8A29E (Stone 400)
- **Semantic:**
  - Success: #22C55E (Green 500) -- 동기화 완료, 저장 성공
  - Warning: #EAB308 (Yellow 500) -- 충돌, 오프라인 상태
  - Error: #EF4444 (Red 500) -- 에러, dangling link
  - Info: #3B82F6 (Primary 재사용)
- **Special:**
  - Wiki link (존재): #3B82F6
  - Wiki link (dangling): #EF4444
  - AI RAG 답변 배경: #F0F9FF (Light) / #1E3A5F (Dark) -- 일반 검색과 시각적 구분
- **Dark mode strategy:** Dark-first 설계. 순수 검은색(#000) 사용 금지. Surface 간 미세한 elevation 차이로 깊이감. 채도 10-20% 감소.

## Spacing
- **Base unit:** 4px
- **Density:** Comfortable -- 지식 콘텐츠는 호흡이 있어야 함
- **Scale:**
  - 2xs: 2px (미세 간격)
  - xs: 4px (인라인 요소 간)
  - sm: 8px (관련 요소 간)
  - md: 16px (섹션 내 요소 간)
  - lg: 24px (섹션 간)
  - xl: 32px (주요 영역 간)
  - 2xl: 48px (페이지 영역 간)
  - 3xl: 64px (페이지 상/하단 여백)

## Layout
- **Approach:** Hybrid -- 앱 영역은 그리드 기반, 그래프/에디터는 자유형
- **Breakpoints:**
  - Mobile: < 600px (단일 컬럼, 하단 탭)
  - Tablet: 600-1024px (사이드바 접힘, 2컬럼)
  - Desktop: > 1024px (고정 사이드바, 3패널 가능)
- **Max content width:** 720px (본문 가독성 최적)
- **Sidebar width:** 260px (고정) / 48px (접힌 상태)
- **Border radius:**
  - sm: 4px (입력 필드, 인라인 코드)
  - md: 8px (버튼, 카드)
  - lg: 12px (모달, 드롭다운)
  - full: 9999px (아바타, 배지)

## Motion
- **Approach:** Intentional -- 기능적이면서 성격 있는
- **Easing:** enter(ease-out) exit(ease-in) move(ease-in-out)
- **Duration:**
  - micro: 50-100ms (호버, 토글)
  - short: 150-250ms (드롭다운, 툴팁)
  - medium: 250-400ms (페이지 전환, 모달)
  - long: 400-700ms (그래프 노드 물리, 검색 결과 슬라이드)
- **Specific animations:**
  - 그래프 노드: force-directed 물리 (spring constant 적용)
  - 페이지 전환: 크로스 페이드 (200ms)
  - 검색 결과: 위에서 슬라이드인 (stagger 50ms)
  - 동기화 상태: 펄스 애니메이션 (온라인 인디케이터)
  - 위키 링크 자동완성: 드롭다운 스케일인 (150ms)

## Team Presence (차별화 디자인)
- **아바타:** 32px 원형, 이니셜 or 이미지, 각 멤버에 고유 색상 할당
- **활동 표시:** 노트 편집 중 상단에 "OO님이 편집 중" + 작은 아바타
- **그래프 노드 색상:** 작성자별 색상 코딩 (선택적 ON/OFF)
- **커서 공유:** Yjs CRDT 활성 시 다른 멤버의 커서 위치 표시 (반투명 색상 커서)
- **온라인 상태:** 아바타 하단 녹색 점 (온라인), 회색 점 (오프라인)

## AI Search Distinction (차별화 디자인)
- **배경:** AI RAG 답변은 #F0F9FF(Light) / #1E3A5F(Dark) 배경으로 일반 검색과 구분
- **아이콘:** 답변 좌측에 AI 스파크 아이콘 (16px)
- **신뢰도:** 답변 하단에 "N개 노트 기반" 출처 표시
- **인터랙션:** AI 답변 내 노트 참조 클릭 시 해당 노트로 이동

## Accessibility
- **Color contrast:** WCAG AA (4.5:1 본문, 3:1 대형 텍스트)
- **Touch targets:** 최소 44x44px (Mobile)
- **Keyboard nav:** Tab 순서 논리적, 포커스 outline 2px Primary
- **Screen reader:** ARIA landmark + 라벨, 모든 인터랙티브 요소
- **Dark/Light mode:** 시스템 설정 추종 + 수동 토글

## Decisions Log
| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-05-04 | Initial design system created | /design-consultation: PKM 시장 리서치 기반, Industrial/Utilitarian 방향 |
| 2026-05-04 | Pretendard + JetBrains Mono 채택 | 한국어 최적화 + 코드 가독성 |
| 2026-05-04 | Dark-first workflow | 2026 PKM 표준, off-white로 halation 방지 |
| 2026-05-04 | Team presence UI 도입 | Obsidian 대비 핵심 차별화: 협업 공간의 시각적 증거 |
| 2026-05-04 | AI search visual distinction | RAG 답변 신뢰성 확보를 위한 시각적 분리 |
