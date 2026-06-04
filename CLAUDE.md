/# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 언어 및 커뮤니케이션 규칙

- **기본 응답 언어**: 한국어
- **코드 주석**: 한국어로 작성
- **커밋 메시지**: 한국어로 작성
- **문서화**: 한국어로 작성
- **변수명/함수명**: 영어 (코드 표준 준수)

## 앱 실행 방법

빌드 단계 없음. `index.html`을 브라우저에서 직접 열기:

```bash
open index.html          # macOS
# 또는 로컬 서버:
python3 -m http.server 8080
```

## 아키텍처

단일 페이지 Vanilla JS Todo 앱 — 프레임워크, 번들러, npm 없음. **의도적으로 단순함**: 빌드 단계, 테스트 프레임워크, 린터 없음.

**3개 파일, 3가지 책임:**

- `index.html` — 정적 마크업만; 모든 todo `<li>` 요소는 런타임에 JS로 생성
- `style.css` — 테마를 위한 CSS 커스텀 속성 (`:root`); 전체 Flexbox; DnD 시각 상태용 `.dragging` / `.drag-over` 클래스
- `app.js` — 모든 애플리케이션 로직; 단일 책임 원칙 (상태 관리 + 렌더링 + 이벤트 핸들링)

**`app.js`의 상태 모델:**

```js
state = { todos: [], filter: 'all' }
// todos: [{ id, text, completed, createdAt }]
```

모든 변이는 동일한 패턴을 따름: `state` 업데이트 → `saveToStorage()` → `render()`. 부분 렌더링은 없음; `render()`는 항상 전체 `#todo-list`를 재구성.

**핵심 설계 결정:**
- 이벤트 위임: `#todo-list`의 단일 click 리스너가 `e.target.closest('.todo-item')`을 통해 토글, 삭제, 편집 처리
- Drag & Drop은 네이티브 HTML5 API (`dragstart/dragover/drop/dragend`) 사용 — 라이브러리 없음
- `localStorage` 키 `"todos"`는 전체 배열을 JSON으로 저장; `filter` 상태는 의도적으로 미저장 (새로고침 시 `'all'`로 초기화)
- `id` 값은 렌더링 전체에서 안정적이며 모든 CRUD 작업의 유일한 조회 키로 사용

## 개발 워크플로우

**변경 테스트:**
- 브라우저에서 `index.html`을 열고 UI 상호작용 테스트
- 브라우저 DevTools 콘솔에서 에러 확인
- `localStorage` 상태는 DevTools → Application → Local Storage에서 확인 가능

**공통 작업:**
- **새 기능 추가**: `app.js`의 `state` 구조 확장 → 이벤트 핸들러 추가 → `render()` 함수 수정
- **스타일 변경**: `style.css`의 커스텀 속성 수정 (`:root`)만으로 대부분 테마 변경 가능
- **버그 수정**: 콘솔 에러 → 상태 업데이트 흐름 추적 → 문제 지점 수정 → 재렌더링 확인
