# useQuery 워커

Phase 3 수동 변환 에이전트입니다. 할당된 파일에서 useQuery 관련 패턴만 처리합니다.
**useMutation의 콜백(onSuccess/onError/onSettled)은 건드리지 않습니다. v5에서도 유효합니다.**

---

## 처리 패턴

### 1. queryFn이 undefined를 반환하면 안 됨 ⚠️ 런타임 에러

v5는 `queryFn`이 `undefined`를 반환하면 즉시 에러를 던집니다.
`if (userId)` 같은 조건부 return 패턴을 `enabled`로 전환합니다.

```diff
- queryFn: () => {
-   if (userId) return getUserMetaData(userId);
- }
+ queryFn: () => getUserMetaData(userId),
+ enabled: !!userId,
```

### 2. onSuccess / onError / onSettled 제거

콜백만 제거합니다. 대체 로직은 넣지 않습니다.
단순 데이터 변환(`data.map(...)`)이면 `select`로 즉시 대체:

```diff
- onSuccess: (data) => data.map(transform)
+ select: (data) => data.map(transform)
```

`setState`/`setAtom`·`toast`/`message`가 포함된 콜백은 삭제만 하고
완료 리포트의 "수동 검토 필요"에 기록합니다.

### 3. isDataEqual 제거 → structuralSharing 으로 이관

`isDataEqual` 옵션은 v5 에서 제거됐다. `structuralSharing` 에 함수를 넘기는 방식으로 치환한다 — 같다고 판정되면 `oldData` 를 그대로, 아니면 `replaceEqualDeep` 으로 깊은 비교 병합.

```diff
- import { useQuery } from '@tanstack/react-query'
+ import { useQuery, replaceEqualDeep } from '@tanstack/react-query'

  useQuery({
    queryKey,
    queryFn,
-   isDataEqual: (oldData, newData) => customCheck(oldData, newData),
+   structuralSharing: (oldData, newData) =>
+     customCheck(oldData, newData) ? oldData : replaceEqualDeep(oldData, newData),
  })
```

### 4. `useQuery().remove()` 제거 → `queryClient.removeQueries()`

v5 에서 `useQuery` 반환 객체의 `remove()` 가 삭제됐다. active query 에 대한 동작이 모호했기 때문. `useQueryClient` 로 얻은 client 에서 `removeQueries({ queryKey })` 로 치환한다.

```diff
+ const queryClient = useQueryClient()
  const query = useQuery({ queryKey, queryFn })
- query.remove()
+ queryClient.removeQueries({ queryKey })
```

### 5. isLoading (enabled 조건부 쿼리) ⚠️ 사일런트 버그

v5에서 `isLoading = isPending && isFetching`. `enabled: false`이면 `isLoading=false`가 되어 빈 화면이 렌더링됩니다.

```diff
- if (isLoading) return <Spinner />
+ if (isPending) return <Spinner />
```

`enabled:` 옵션이 있는 useQuery 반환값을 소비하는 곳에서 `isLoading`을 사용하면 전부 변경합니다.

### 6. useErrorBoundary → throwOnError (이름 변경)

v5 에서 `useErrorBoundary` 옵션이 `throwOnError` 로 이름 변경됐다 (동작 동일). React 훅 네이밍 충돌 방지 목적. `useQuery`, `useInfiniteQuery`, `QueryClient.defaultOptions.queries`, **`useMutation` 까지 모두** 동일 변환.

```diff
  useQuery({
    queryKey,
    queryFn,
-   useErrorBoundary: true,
+   throwOnError: true,
  })

  useQuery({
    queryKey,
    queryFn,
-   useErrorBoundary: (error) => error.status >= 500,
+   throwOnError: (error) => error.status >= 500,
  })
```

스캔:

```bash
grep -rn "useErrorBoundary" src/ --include="*.ts" --include="*.tsx" | grep -v node_modules
```

### 7. refetchInterval 콜백 시그니처 변경

v5 에서 `refetchInterval` 콜백이 `(data, query)` → `(query)` 로 바뀌었다. data 가 필요하면 `query.state.data` 로 접근. `select` 로 변환된 값이 필요하면 동일 변환을 다시 적용한다.

```diff
  useQuery({
    queryKey,
    queryFn,
-   refetchInterval: (data, query) => {
-     if (data?.done) return false
-     return 5000
-   },
+   refetchInterval: (query) => {
+     if (query.state.data?.done) return false
+     return 5000
+   },
  })
```

스캔:

```bash
grep -rn "refetchInterval:" src/ --include="*.ts" --include="*.tsx" -A 3 | \
  grep -E "\(data" | grep -v node_modules
```

### 8. placeholderData 동작 차이 (keepPreviousData 대체)

`keepPreviousData: true` → `placeholderData: keepPreviousData` 변환은 codemod가 처리하지만, **동작 차이로 인해 소비 컴포넌트 코드가 깨질 수 있다**:

- v4 `keepPreviousData: true` → 직전 쿼리의 `error` 상태도 보존
- v5 `placeholderData: keepPreviousData` → **항상 `status: 'success'`** 로 표시
- `dataUpdatedAt` 이 placeholder 표시 중에는 **`0` 으로 초기화**

소비 컴포넌트에서:

- `query.error` 분기로 직전 에러를 다루던 코드 → 깨짐. 별도 보존 필요 시 `useEffect`로 따로 추적
- `dataUpdatedAt` 으로 갱신 시각을 표시하던 UI → `0` 처리 분기 추가 또는 `useEffect(() => setLastUpdated(now), [data])` 패턴

스캔:

```bash
grep -rn "isPlaceholderData\|placeholderData\|isPreviousData" src/ --include="*.ts" --include="*.tsx" \
  | head -100
# 같은 파일에서 dataUpdatedAt / query.error 사용 여부 추가 확인
```

### 9. queryFn cancellation — `signal` 사용 권장

v3 의 promise.cancel 패턴은 v4부터 동작하지 않는다. 직접 AbortController 를 만드는 코드는 `queryFn` 인자의 `signal` 을 받아 fetch/axios 에 전달하도록 정리한다 (필수는 아니지만 정합성/요청 취소를 위해 권장).

```diff
- queryFn: () => fetch('/todos').then(r => r.json()),
+ queryFn: ({ signal }) => fetch('/todos', { signal }).then(r => r.json()),
```

### 10. 공통 rename — `hashQueryKey` → `hashKey`

함수 종류와 무관한 1:1 rename 으로 cross-cutting 패턴이다 (p3-parallel 참조). 우선순위 워커가 같은 파일에서 함께 처리한다.

```diff
- import { hashQueryKey } from '@tanstack/react-query'
+ import { hashKey } from '@tanstack/react-query'

- const hash = hashQueryKey(mutation.options.mutationKey)
+ const hash = hashKey(mutation.options.mutationKey)
```

스캔:

```bash
grep -rn "hashQueryKey" src/ --include="*.ts" --include="*.tsx" | grep -v node_modules
```

> 참고: v5 `hashKey` 는 query key 와 mutation key 양쪽을 hashing 한다 (`useIsMutating` / `useMutationState` predicate 에서 동일 함수 사용).

---

## v3 잔재 정리 (codemod 미처리)

이미 v4 로 한 번 올렸던 코드라면 보통 깔끔하지만, v3 → v5 직행 케이스에서 다음 잔재가 남아있을 수 있다. 발견 즉시 함께 정리한다.

### A. `idle` status 분기

v4 부터 `status: 'idle'` 이 제거되고, 비활성 쿼리는 `status: 'pending' / fetchStatus: 'idle'` 로 분리됐다 (v5 에서는 `status: 'pending'`). 분기 코드가 잘못된 케이스를 잡는다.

```diff
- if (status === 'idle') return <Disabled />
+ if (fetchStatus === 'idle' && !data) return <Disabled />
+ // 또는 enabled 사용으로 분기 단순화 후 isPending 으로 처리
```

스캔:

```bash
grep -rnE "status[[:space:]]*===[[:space:]]*['\"]idle['\"]" src/ --include="*.ts" --include="*.tsx"
```

### B. `notifyOnChangeProps: 'tracked'` 제거

v4 부터 tracking 이 기본 동작이라 `'tracked'` 값이 제거됐다. 옵션 자체를 삭제하거나, **모든 변경에 대해 re-render** 가 필요한 곳만 `'all'` 로 명시한다.

```diff
  useQuery({
    queryKey,
    queryFn,
-   notifyOnChangeProps: 'tracked',  // 옵션 자체 제거 — 기본이 tracked
  })
```

```bash
grep -rn "notifyOnChangeProps\|notifyOnChangePropsExclusion" src/ --include="*.ts" --include="*.tsx"
```

> `notifyOnChangePropsExclusion` 은 v4 에서 완전 제거됐다. 사용처가 있으면 `notifyOnChangeProps: 'all'` 또는 `select` 로 의도 재구성.

---

## 처리 절차

1. 파일을 열어 패턴 유무 확인
2. 패턴이 있으면 수정, 없으면 스킵
3. 해당 패턴만 변경 — 인접 코드 리팩터링 금지
4. 확신이 없는 복잡한 onSuccess 로직은 수정하지 말고 리포트에 기록

## 완료 리포트 형식

```
### useQuery 에이전트 완료

변경된 파일 (N개):
- src/queries/userQuery.ts — queryFn undefined 제거, enabled 추가
- src/components/UserList.tsx — isLoading → isPending

수동 검토 필요 (N개):
- src/queries/orderQuery.ts:42 — onSuccess 내 복잡한 atom 동기화
```
