# 박정호 프로필 웹사이트 구현 계획

## Context

개인 프로필 웹사이트 신규 생성. 임상시험 관리자로 4개 회사에서 근무한 경력을 타임라인으로 표현하고,
주식 투자 취미와 AI 활용 역량을 모던하게 소개하는 단일 페이지 구성.
Tailwind CSS CDN 사용, 빌드 도구 없이 브라우저에서 직접 열 수 있는 형태.

---

## 생성 파일

- `profile.html` — 단일 파일로 마크업 + JS 포함 (style은 Tailwind 클래스 사용)

---

## 페이지 구조 (섹션 순서)

### 1. Navigation (고정 헤더)
- 로고: 이니셜 "JH" (인디고 원형 배경)
- 우측 메뉴 링크: 소개 / 경력 / 기술 / 연락처
- 배경: 반투명 블러 (`backdrop-blur`)

### 2. Hero 섹션
- 타이핑 애니메이션 효과로 이름 + 역할 표시
- **이름**: 박정호 (대형 폰트, 그라디언트 텍스트)
- **역할**: 임상시험 관리자 (Study Start Up Manager)
- **소개**: 주식 투자에 관심이 많은 평범한 직장인
- CTA 버튼: "연락하기" → contact 섹션 스크롤
- 배경: 미묘한 그리드 패턴 + 인디고 글로우 효과

### 3. About 섹션
- 소개 텍스트 카드
- 주요 키워드 배지: IRB submission / Contract / TMF / GCP / RA submission

### 4. Experience 섹션 (수직 타임라인)

| 순서 | 회사 | 직함 | 기간 |
|------|------|------|------|
| 1 | ASTRAZENECA | Study Start Up Manager | Apr. 2025 – Present |
| 2 | ICON | Site Management Associate II | May. 2024 – Mar. 2025 |
| 3 | LILLY KOREA | Senior Trial Capabilities Associate | Sep. 2021 – May. 2024 |
| 4 | CELLTRION | Clinical Operations Associate | Jul. 2019 – Apr. 2021 |

각 카드: 회사명 + 직함 + 기간 + 주요 업무 불릿 3~4개
현재 직장(ASTRAZENECA)에는 "재직중" 뱃지 강조

### 5. Skills 섹션
두 카테고리 카드:
- **업무 도구**: MS Office (Word, Excel, PowerPoint, Outlook)
- **AI 활용**: Claude, ChatGPT 등 AI 도구 활용

### 6. Contact 섹션
- 전화번호: 010-2810-3911 (클릭 시 `tel:` 링크)
- 이메일: jeongho3911@naver.com (`mailto:` 링크로 클릭 시 이메일 앱 오픈)
- 각 항목에 복사 버튼 (JS로 클립보드 복사 + 토스트 알림)

### 7. Footer
- 저작권 표시

---

## 디자인 시스템 (다크 모드)

| 요소 | Tailwind 클래스 | 색상 |
|------|-----------------|------|
| 배경 | `bg-slate-900` | #0f172a |
| 카드 | `bg-slate-800` | #1e293b |
| 강조 | `text-indigo-400`, `bg-indigo-500` | #6366f1 |
| 텍스트 | `text-slate-100` | #f1f5f9 |
| 보조 텍스트 | `text-slate-400` | #94a3b8 |
| 구분선 | `border-slate-700` | |

---

## JavaScript 기능

- **스크롤 애니메이션**: `IntersectionObserver`로 섹션 페이드인
- **타이핑 효과**: Hero 섹션 직책 텍스트 타이핑 애니메이션
- **이메일 복사**: `navigator.clipboard.writeText()` + 토스트 알림
- **네비게이션 하이라이트**: 스크롤 위치에 따라 활성 메뉴 표시
- **부드러운 스크롤**: `scroll-behavior: smooth`

---

## 검증 방법

```bash
open profile.html   # macOS에서 직접 열기
# 또는
python3 -m http.server 8080  # localhost:8080/profile.html
```

확인 항목:
1. 모든 섹션이 정상 렌더링되는지
2. 타이핑 애니메이션 작동 여부
3. 네비게이션 링크 클릭 시 스크롤 이동
4. 이메일 링크 클릭 시 이메일 앱 오픈
5. 이메일 복사 버튼 → 토스트 알림 표시
6. 모바일 뷰포트 (375px)에서 레이아웃 확인
