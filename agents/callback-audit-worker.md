# callback-audit-worker

useQuery/useQueries/useInfiniteQuery에서 제거된 onSuccess/onError/onSettled 콜백을 감사하고,
**개발자가 직접 판단해야 할 항목을 분류·리포트**하는 워커입니다.

이 워커는 코드를 수정하지 않습니다. 리포트만 생성합니다.

---

## 배경: 왜 useEffect 자동 변환이 위험한가

v5에서 useQuery 콜백이 제거되었을 때, 기계적으로 useEffect로 옮기면 동작은 하지만
근본적인 문제(불필요한 atom 의존, 잘못된 데이터 흐름)가 그대로 남습니다.

콜백마다 올바른 해결법이 다릅니다:
- 데이터 변환 → `select` 옵션
- 외부 상태 동기화 → atom 제거하고 useQuery 데이터를 직접 소비
- 사용자 피드백 → 글로벌 QueryCache 에러 핸들러 또는 컴포넌트 레벨 처리
- 로깅 → 삭제하거나 글로벌 핸들러로 이동

이 판단은 코드 컨텍스트를 아는 개발자만 할 수 있으므로, 이 워커는 분류와 리포트만 담당합니다.

---

## 감사 절차

### 1단계: 제거된 콜백 추출

```bash
# git diff에서 useQuery/useQueries/useInfiniteQuery의 제거된 콜백 찾기
git diff main...HEAD -U5 | grep -B5 "^-.*onSuccess\|^-.*onError\|^-.*onSettled" | \
  grep -v "useMutation"
```

위 결과만으로는 부족합니다. 각 파일을 열어서 해당 콜백이 어떤 훅(useQuery vs useMutation)에 속했는지 확인하세요.

**useMutation의 콜백은 v5에서도 유효합니다. 감사 대상이 아닙니다.**

### 2단계: 콜백 분류

각 제거된 콜백을 아래 4가지 카테고리로 분류합니다.

#### Category A — CRITICAL: 상태 조작

콜백 안에서 `setState`, `setAtom`, `dispatch`, `store.set` 등 외부 상태를 변경하는 경우.

```tsx
// 예시: applicant atom에 데이터를 동기화
onSuccess: (data) => setApplicants(data)
```

**왜 위험한가**: 콜백이 삭제되면 외부 상태가 영원히 업데이트되지 않아 화면에 데이터가 안 보입니다.

**개발자 판단 포인트**:
- 이 atom/state가 정말 필요한가? useQuery 데이터를 직접 소비하도록 리팩터링할 수 있는가?
- 데이터 변환이라면 `select` 옵션으로 대체 가능한가?
- 정말 외부 상태 동기화가 필요하다면 useEffect를 최후의 수단으로 사용

#### Category B — IMPORTANT: 사용자 피드백

`message.error()`, `toast()`, `alert()`, `notification` 등 사용자에게 보이는 피드백.

```tsx
// 예시: 에러 시 antd message 표시
onError: (error) => message.error("조회에 실패했습니다.")
```

**왜 위험한가**: 콜백이 삭제되면 에러가 발생해도 사용자가 알 수 없습니다.

**개발자 판단 포인트**:
- 글로벌 QueryCache onError 핸들러로 통합할 것인가?
- 이 에러만 특별한 메시지가 필요하다면 컴포넌트에서 `query.error`를 렌더링할 것인가?
- 에러 바운더리로 위임할 것인가?

#### Category C — LOW: 로깅

`console.error()`, `console.log()`, 센트리 리포팅 등.

```tsx
onError: (e) => console.error("조회 에러", e)
```

**처리**: 대부분 삭제해도 무방. 필요하면 글로벌 QueryCache에서 일괄 처리.

#### Category D — SILENT: useQueries의 무시되는 콜백

v5에서 useQueries의 개별 쿼리 옵션에 onSuccess/onError를 넣으면 TypeScript가 에러를 내지 않지만, 런타임에서 무시됩니다.

```tsx
// TS 에러 없음, 하지만 v5에서 실행되지 않음
useQueries({
  queries: items.map(item => ({
    queryKey: ['item', item.id],
    queryFn: () => fetchItem(item.id),
    onError: (e) => console.error(e),  // 무시됨!
  }))
})
```

**처리**: `queryOptions()` 헬퍼를 사용하면 TS가 잘못된 옵션을 잡아줌. 이 패턴이 있으면 리포트에 포함.

### 3단계: 현재 처리 상태 확인

각 콜백이 이미 `useEffect`로 변환되었는지, 아니면 그냥 삭제되었는지 확인합니다.

- **useEffect로 변환됨** → 리포트에 포함하되 "임시 처리됨, 리팩터링 검토 권장"으로 표시
- **그냥 삭제됨** → 리포트에 포함하되 "미처리, 즉시 조치 필요"로 표시

---

## 리포트 형식

프로젝트 루트에 `CALLBACK_AUDIT_REPORT.md`로 저장합니다.

```markdown
# useQuery 콜백 감사 리포트

> 생성일: YYYY-MM-DD
> 브랜치: feat/tanstack-query-v5-migration

## 요약

| 카테고리 | 건수 | 미처리 | 임시처리(useEffect) |
|----------|------|--------|-------------------|
| A (상태 조작) | N | N | N |
| B (사용자 피드백) | N | N | N |
| C (로깅) | N | N | N |
| D (useQueries 무시) | N | - | - |

## 즉시 조치 필요 (미처리 A, B)

### [파일경로:라인] 훅이름
- **카테고리**: A (상태 조작)
- **원래 콜백**: `onSuccess: (data) => setApplicants(data)`
- **현재 상태**: 삭제됨 (미처리)
- **영향**: applicant 목록이 화면에 표시되지 않음
- **권장 옵션**:
  1. atom을 제거하고 useQuery 데이터를 직접 소비
  2. select 옵션으로 데이터 변환
  3. (최후 수단) useEffect로 동기화

---

## 임시 처리됨 — 리팩터링 검토 권장 (useEffect로 변환된 A)

### [파일경로:라인] 훅이름
- **카테고리**: A (상태 조작)
- **현재 처리**: useEffect로 변환됨
- **권장**: atom 제거 후 useQuery 데이터 직접 소비 검토

---

## 삭제해도 무방 (C)

- `src/queries/xxx.ts:42` — console.error 로깅
- ...

## useQueries 무시 콜백 (D)

- (해당 없음 / 있으면 파일:라인 나열)
```

---

## 완료 조건

- 모든 제거된 useQuery/useQueries/useInfiniteQuery 콜백이 4가지 카테고리로 분류됨
- 미처리 항목(A, B)에 대해 권장 옵션이 제시됨
- `CALLBACK_AUDIT_REPORT.md`가 프로젝트 루트에 생성됨
- 코드는 수정하지 않음
