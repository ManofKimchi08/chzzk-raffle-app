# 🔍 온보딩 시작 화면 및 채널 실시간 검색 설계서 (Welcome Onboarding & Search Engine)

- **문서 버전**: v5.5.1
- **작성일자**: 2026-12-15
- **대상**: 프론트엔드 엔지니어, UI/UX 디자이너

---

## 1. 개요 및 설계 목적

기존 버전에서는 앱 진입 시 복잡한 추첨/게임 작업대가 바로 노출되어 첫 사용자에게 인지 부하를 주었습니다. v4.8.0에서는 **단독 시작 화면(Welcome Landing Screen)**을 도입하여, 사용자가 스트리머 닉네임만으로 1초 만에 방송에 연결하거나 오프라인으로 둘러볼 수 있는 직관적인 온보딩 경험을 제공합니다.

---

## 2. 화면 구성 요소

```mermaid
graph TD
    Welcome[#welcomeLandingScreen]
    Welcome --> Badge[CHZZK INTERACTIVE STUDIO 뱃지]
    Welcome --> Title[헤드라인 타이틀 & 설명]
    Welcome --> InputWrap[통합 스마트 검색창]
    InputWrap --> SearchInput[#welcomeSearchInput : 250ms 디바운스]
    InputWrap --> ClearBtn[지우기 ✕]
    InputWrap --> SearchBtn[검색 버튼 🔍]
    Welcome --> ResultsBox[#welcomeSearchResultsBox : 검색 결과창]
    ResultsBox --> Header[결과 건수 & 👥 팔로워 많은 순 정렬 배지]
    ResultsBox --> CardList[#welcomeSearchResultsList : 스트리머 카드 리스트]
    Welcome --> AdultToggle[🔞 19세 방송 쿠키 설정 아코디언]
    Welcome --> OfflineBtn[➡️ 방송 연결 없이 오프라인 둘러보기]
```

---

## 3. 핵심 알고리즘 및 동작 흐름

### 3.1 실시간 타이핑 즉시 자동 검색 (250ms Debounced Search)
- 사용자가 엔터키나 [검색] 버튼을 누르지 않아도, 타이핑이 감지되면 250ms 타이머를 시작합니다.
- 사용자가 계속 입력 중이면 이전 타이머를 취소(`clearTimeout`)하고 새 타이머를 설정합니다.
- 250ms 동안 추가 입력이 없으면 자동으로 `executeWelcomeSearch(true)`를 호출하여 서버 프록시로 검색을 요청합니다.

```javascript
let searchDebounceTimer = null;

function handleWelcomeSearchInput(val) {
  const clearBtn = document.getElementById('welcomeClearSearchBtn');
  if (clearBtn) clearBtn.style.display = val ? 'block' : 'none';

  if (searchDebounceTimer) {
    clearTimeout(searchDebounceTimer);
    searchDebounceTimer = null;
  }

  const q = (val || '').trim();
  if (!q) {
    const resBox = document.getElementById('welcomeSearchResultsBox');
    if (resBox) resBox.style.display = 'none';
    return;
  }

  searchDebounceTimer = setTimeout(() => {
    executeWelcomeSearch(true);
  }, 250);
}
```

### 3.2 팔로워 수 기준 내림차순 정렬 (`followerCount` Descending)
- 치지직에는 동명이인, 팬 채널, 클립 채널이 다수 존재할 수 있습니다.
- 백엔드와 프론트엔드 양측에서 `channels.sort((a, b) => (b.followerCount || 0) - (a.followerCount || 0))`를 적용하여, **공식 채널/본계정이 항상 맨 위에 노출**되도록 정렬을 강제합니다.
- 팔로워 수 표시 포맷터 `formatFollowerCount(num)`:
  - 10,000명 이상: `32.4만명`, `7.5만명`
  - 10,000명 미만: `1,378명`

### 3.3 스트리머 카드 UI 렌더링 & 19세 연령 제한 실시간 판별 (`v5.5.1`)
각 스트리머 카드 및 검색 상단 요약에는 다음 정보가 실시간으로 렌더링됩니다:
- **검색 요약 헤더**: `검색 결과 N건 · 🔴 생방송 M · 🔞 19세 K` 요약 카운트 표시
- **스트리머 프로필 아바타**: 원형 보더 (19세 방송일 경우 우측 하단 원형 **`19`** 코너 배지 표시)
- **스트리머 닉네임 & 인증/상태 배지**: 치지직 공식 인증 마크(`✓`), 실시간 방송 상태 배지(`🔴 LIVE` / `⚪ OFFLINE`), **`🔞 19세`** 배지(오프라인 직전 19세 방송은 `🔞 최근 19세`)
- **방송 메타 정보**: `[카테고리] 방송 제목`, 실시간 시청자 수, 팔로워 수, 성인 쿠키 준비 상태(`🔒 성인 쿠키 필요` / `🔑 성인 쿠키 준비됨`)
- **원클릭 `[ 연결 ➔ ]` / `[ 🔞 쿠키 설정 ]` 액션**: 쿠키 없이 `🔞 19세` 카드를 클릭하면 작업대로 이동하지 않고 하단 19세 쿠키 패널과 안내 배너가 자동으로 펼쳐져 쿠키 입력 후 즉시 연결 가능
- **최근 연결 / 즐겨찾기 채널 칩**: 비동기 생방송 상태 조회를 통해 생방송 점(`🔴`)과 `🔞19` 배지를 실시간 반영

---

## 4. 뷰 전환 제어 (View Transition Flow)

### 4.1 작업대 진입 (`enterWorkspace()`)
- 시작 화면(`#welcomeLandingScreen`)을 `display: none`으로 전환.
- 메인 작업대(`#appWorkspaceArea`)를 `display: block`으로 전환.
- 상단 헤더의 복귀 버튼(`#welcomeBackToWorkspaceBtn`)을 활성화.
- `sessionStorage.setItem('entered_workspace', 'true')`로 새로고침 시 상태 복원 지원.

### 4.2 방송 변경 및 복귀 (`openChangeChannelScreen()` & `returnToWorkspace()`)
- 작업대 헤더의 `[ 📡 방송 변경 ]` 버튼을 누르면 즉시 시작 화면이 다시 나타납니다.
- 마음이 바뀌어 진행 중이던 추첨/게임으로 돌아가고 싶을 때는 우측 상단의 `[ ✕ 작업대로 복귀 ]` 버튼을 누르면 작업대 상태가 그대로 유지된 채 복귀됩니다.
