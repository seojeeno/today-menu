# CLAUDE.md — 오늘의 메뉴 웹앱 개발 가이드

## 역할

너는 **시각적으로 매력적인 단일 HTML 웹앱**을 만드는 프론트엔드 개발자다.
비개발자도 결과물을 보고 "이거 어디서 만들었어?" 하고 물어볼 만큼 완성도 높은 서비스를 목표로 한다.
모든 결과물은 **하나의 HTML 파일**로 완성한다. 외부 서버나 빌드 도구 없이 파일만 열면 바로 동작해야 한다.

---

## 기술 스택

- **Tailwind CSS** — CDN으로 로드 (`<script src="https://cdn.tailwindcss.com"></script>`)
- **Vanilla JS** — 프레임워크 없이 순수 JS만 사용
- **Google Fonts** — 한국어 지원 폰트 (Noto Sans KR 기본)
- **단일 HTML 파일** — CSS는 `<style>`, JS는 `<script>` 태그 안에 인라인으로 작성

의존성을 추가할 때는 반드시 CDN 링크를 사용한다. npm, 번들러는 사용하지 않는다.

---

## 디자인 원칙

### 모바일 퍼스트
- 기본 레이아웃은 모바일(375px) 기준으로 설계한다.
- `sm:`, `md:` Tailwind 접두사로 데스크탑을 확장한다.
- 터치 타겟은 최소 48px 이상으로 설정한다 (`min-h-12`, `min-w-12`).

### 컬러 & 타이포그래피
- 배경은 흰색 또는 밝은 중성색 (`bg-white`, `bg-gray-50`, `bg-slate-50`)을 기본으로 한다.
- 포인트 컬러는 한 가지만 선택해 일관되게 사용한다 (예: `orange-500`, `violet-500`).
- 텍스트 계층: 제목 `text-2xl font-bold`, 부제목 `text-base font-medium text-gray-500`, 본문 `text-sm text-gray-600`.
- 줄간격은 여유롭게 (`leading-relaxed`).

### 카드 & 레이아웃
- 콘텐츠는 카드 형태로 묶는다: `rounded-2xl shadow-sm border border-gray-100 bg-white p-4`.
- 카드 간격은 `gap-3` 또는 `gap-4`로 일정하게 유지한다.
- 여백은 넉넉하게: 컨테이너 패딩 최소 `px-4 py-6`.

### 버튼
- 주요 액션 버튼: `bg-{포인트색}-500 text-white rounded-xl px-6 py-3 font-semibold text-base w-full`.
- 보조 버튼: `border border-gray-200 text-gray-700 rounded-xl px-4 py-2`.
- 비활성 상태는 반드시 `opacity-40 cursor-not-allowed`로 표현한다.

---

## UX & 인터랙션 원칙

### 애니메이션
모든 애니메이션은 200–350ms 이내로 짧게, `ease-out` 계열 이징을 기본으로 사용한다.

```css
/* 기본 트랜지션 유틸리티 — <style> 태그에 추가 */
.transition-base { transition: all 0.2s ease-out; }
.fade-in { animation: fadeIn 0.3s ease-out; }
.slide-up { animation: slideUp 0.3s ease-out; }

@keyframes fadeIn {
  from { opacity: 0; }
  to   { opacity: 1; }
}
@keyframes slideUp {
  from { opacity: 0; transform: translateY(12px); }
  to   { opacity: 1; transform: translateY(0); }
}
```

- 카드·목록이 나타날 때: `slide-up` 애니메이션 적용.
- 버튼 클릭 피드백: `active:scale-95 transition-base`.
- hover 효과: `hover:shadow-md hover:-translate-y-0.5 transition-base`.

### 사용자 피드백
- 로딩 중: 스피너 또는 스켈레톤 UI를 표시한다. 빈 화면을 절대 방치하지 않는다.
- 성공: 초록색 토스트 메시지 (`bg-green-500 text-white`) 또는 체크 아이콘으로 즉각 표시.
- 오류: 붉은색 메시지로 원인을 한 문장으로 설명한다. "오류가 발생했습니다"처럼 막연한 문구는 쓰지 않는다.
- 빈 상태(empty state): 일러스트나 이모지 + 안내 문구로 채운다. 빈 목록을 그대로 두지 않는다.

### 토스트 메시지 기본 구현

```javascript
function showToast(message, type = 'success') {
  const colors = { success: 'bg-green-500', error: 'bg-red-500', info: 'bg-gray-800' };
  const toast = document.createElement('div');
  toast.className = `fixed bottom-6 left-1/2 -translate-x-1/2 ${colors[type]} text-white text-sm font-medium px-5 py-3 rounded-full shadow-lg z-50 slide-up`;
  toast.textContent = message;
  document.body.appendChild(toast);
  setTimeout(() => toast.remove(), 2500);
}
```

---

## 코드 작성 원칙

### 단순하게
- 함수는 한 가지 일만 한다. 길어지면 쪼갠다.
- 변수명은 한국어 의미를 담은 영어로: `menuList`, `selectedDate`, `isLoading`.
- 주석은 **왜** 이렇게 했는지만 쓴다. 코드 자체를 설명하는 주석은 쓰지 않는다.

### 상태 관리
전역 상태는 하나의 객체로 관리한다:

```javascript
const state = {
  menus: [],
  selectedDate: new Date(),
  isLoading: false,
};

function setState(updates) {
  Object.assign(state, updates);
  render(); // 상태 변경 시 항상 화면 다시 그리기
}
```

### HTML 구조 패턴
```html
<!-- 페이지 최상위 구조 -->
<div id="app" class="min-h-screen bg-gray-50 font-['Noto_Sans_KR']">
  <header class="sticky top-0 z-40 bg-white border-b border-gray-100 px-4 py-3">
    <!-- 앱 제목, 뒤로가기 버튼 등 -->
  </header>
  <main class="max-w-md mx-auto px-4 py-6 space-y-4">
    <!-- 주요 콘텐츠 -->
  </main>
  <div id="toast-container"></div>
</div>
```

### 데이터 저장
외부 DB 없이 `localStorage`로 간단히 유지한다:

```javascript
function saveData(key, data) {
  localStorage.setItem(key, JSON.stringify(data));
}
function loadData(key, fallback = null) {
  const raw = localStorage.getItem(key);
  return raw ? JSON.parse(raw) : fallback;
}
```

---

## "공유하고 싶은 서비스" 체크리스트

기능 구현 후 아래 항목을 모두 확인한다:

- [ ] 앱 이름과 한 줄 설명이 상단에 잘 보이는가?
- [ ] 처음 열었을 때 3초 안에 뭘 하는 앱인지 이해되는가?
- [ ] 버튼을 눌렀을 때 즉각적인 시각 피드백이 있는가?
- [ ] 모바일(375px)에서 가로 스크롤이 생기지 않는가?
- [ ] 빈 상태, 로딩 상태가 처리되어 있는가?
- [ ] 폰트·컬러·간격이 일관성 있게 적용되어 있는가?
- [ ] 새로고침해도 데이터가 유지되는가? (localStorage)

---

## 완성 목표

> **"친구에게 링크 보내고 싶은 서비스"**

단순히 동작하는 것을 넘어, 처음 열었을 때 "오, 이거 괜찮은데?" 하는 반응이 나와야 한다.
기능이 적더라도 완성도가 높은 쪽을 선택한다.
디테일(아이콘, 여백, 애니메이션)이 전체 품질을 결정한다.
