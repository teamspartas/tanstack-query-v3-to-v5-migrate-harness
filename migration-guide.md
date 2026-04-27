# TanStack Query 마이그레이션 변환 규칙

> 각 패턴의 before/after를 보고 정확하게 변환합니다.
> 출처: [v4 가이드](https://tanstack.com/query/v4/docs/framework/react/guides/migrating-to-react-query-4) · [v5 가이드](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5) · [v5 codemod](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5#codemod)

---

## 1. Import 변경 (v3 → v4)

```diff
- import { useQuery, useMutation, QueryClient } from 'react-query'
+ import { useQuery, useMutation, QueryClient } from '@tanstack/react-query'

- import { ReactQueryDevtools } from 'react-query/devtools'
+ import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

# Hydration export — 'react-query/hydration' → 메인 패키지로 통합
- import { Hydrate, dehydrate } from 'react-query/hydration'
+ import { HydrationBoundary, dehydrate } from '@tanstack/react-query'

# Persistence — 패키지 분리 + 이름 변경
- import { persistQueryClient } from 'react-query/persistQueryClient-experimental'
- import { createWebStoragePersistor } from 'react-query/createWebStoragePersistor-experimental'
- import { createAsyncStoragePersistor } from 'react-query/createAsyncStoragePersistor-experimental'
+ import { persistQueryClient } from '@tanstack/react-query-persist-client'
+ import { createSyncStoragePersister } from '@tanstack/query-sync-storage-persister'
+ import { createAsyncStoragePersister } from '@tanstack/query-async-storage-persister'
```

> 인터페이스도 함께 변경: `Persistor` → `Persister`, `createWebStoragePersistor` → `createSyncStoragePersister`, `createAsyncStoragePersistor` → `createAsyncStoragePersister`.

---

## 2. useQuery 단일 객체 인자 (v4 → v5)

가장 많은 곳에서 발생하는 변경. 3가지 패턴 모두 처리 필요:

### 패턴 A: 2인자 호출
```diff
- const { data } = useQuery(['todos'], fetchTodos)
+ const { data } = useQuery({ queryKey: ['todos'], queryFn: fetchTodos })
```

### 패턴 B: 3인자 호출 (옵션 포함)
```diff
- const { data } = useQuery(['todos'], fetchTodos, {
-   staleTime: 5000,
-   enabled: !!userId,
- })
+ const { data } = useQuery({
+   queryKey: ['todos'],
+   queryFn: fetchTodos,
+   staleTime: 5000,
+   enabled: !!userId,
+ })
```

### 패턴 C: 인라인 queryFn
```diff
- const { data } = useQuery(['todo', id], () => fetchTodo(id))
+ const { data } = useQuery({
+   queryKey: ['todo', id],
+   queryFn: () => fetchTodo(id),
+ })
```

---

## 3. useMutation 단일 객체 인자

```diff
- const mutation = useMutation(
-   (data) => axios.post('/api/todos', data),
-   {
-     onSuccess: () => {
-       queryClient.invalidateQueries(['todos'])
-     },
-   }
- )
+ const mutation = useMutation({
+   mutationFn: (data) => axios.post('/api/todos', data),
+   onSuccess: () => {
+     queryClient.invalidateQueries({ queryKey: ['todos'] })
+   },
+ })
```

> **주의**: useMutation의 onSuccess/onError/onSettled는 v5에서도 유지됩니다!

---

## 4. useInfiniteQuery + initialPageParam

```diff
- const { data } = useInfiniteQuery(
-   ['projects'],
-   ({ pageParam = 0 }) => fetchProjects(pageParam),
-   { getNextPageParam: (lastPage) => lastPage.nextCursor }
- )
+ const { data } = useInfiniteQuery({
+   queryKey: ['projects'],
+   queryFn: ({ pageParam }) => fetchProjects(pageParam),
+   initialPageParam: 0,
+   getNextPageParam: (lastPage) => lastPage.nextCursor ?? null,
+ })
```

핵심:
- `pageParam = 0` 기본값 제거 → `initialPageParam: 0`으로 이동
- `getNextPageParam`에서 `null` 반환 가능 (더 이상 페이지 없음)

---

## 5. cacheTime → gcTime

```diff
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
-       cacheTime: 1000 * 60 * 5,
+       gcTime: 1000 * 60 * 5,
      },
    },
  })
```

개별 쿼리에서도 동일:
```diff
  useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
-   cacheTime: 0,
+   gcTime: 0,
  })
```

---

## 6. 상태 플래그 변경

```diff
- const { isLoading, data, error } = useQuery(...)
+ const { isPending, data, error } = useQuery(...)
```

### isLoading vs isPending 구분

| v4 | v5 | 의미 |
|----|-----|------|
| `isLoading` | `isPending` | 데이터 없음 & 쿼리 활성 상태 |
| `isInitialLoading` | `isLoading` | `isPending && isFetching` |

```diff
- if (isLoading) return <Spinner />
+ if (isPending) return <Spinner />

- if (isInitialLoading) return <Spinner />
+ if (isLoading) return <Spinner />
```

### ⚠️ enabled: false + isPending을 useEffect guard로 사용 시 무한 로딩

`isLoading → isPending` 교체 후, 커스텀 훅 내부에서 `isPending`을 `useEffect` guard로 사용하면 **무한 로딩**이 발생합니다.

```tsx
// ❌ 버그: enabled: false인 쿼리에서 isPending을 useEffect guard로 사용
export function useOrientationInfo(orientationId: string) {
  const { isPending, data } = useGetOrientationData(orientationId);
  // useGetOrientationData에 enabled: !!id && id !== "new" 조건 있음
  const [info, setInfo] = useState(null);

  useEffect(() => {
    if (isPending) return;  // orientationId === "new"이면 항상 true → 영원히 여기서 return!

    if (orientationId === "new") {
      setInfo(defaultLayout);  // ← 절대 도달 못함
    }
  }, [data, orientationId]);

  return { isPending, info, setInfo };
}
// 결과: isPending = true 고정 → 소비 컴포넌트에서 무한 로딩
```

**원인**: v5에서 `enabled: false` → `isPending = true`, `isFetching = false`이므로, useEffect 내부 로직이 영원히 실행되지 않음.

**fix 패턴**:
```tsx
// ✅ fix: "new" 케이스 초기화를 useState 초기값으로 이동 + isLoading 반환
export function useOrientationInfo(orientationId: string) {
  const { isLoading, data } = useGetOrientationData(orientationId);
  // isLoading = isPending && isFetching → enabled: false이면 false
  const [info, setInfo] = useState(
    orientationId === "new" ? defaultLayout : null  // 초기값으로 처리
  );

  useEffect(() => {
    if (data?.orientationViews) {
      setInfo(data.orientationViews);
    }
  }, [data]);

  return { isLoading, info, setInfo };
}
```

**적용 범위**: `enabled: false/!!var` + 로컬 state 초기화를 useEffect에서 하는 커스텀 훅.

---

### ⚠️ enabled 조건부 쿼리의 isLoading 함정 (가장 흔한 런타임 버그)

v5에서 `isLoading = isPending && isFetching`이므로, `enabled: false`이면 `isFetching=false` → `isLoading=false`.
v3에서는 `isLoading=true`였기 때문에 **로딩 UI가 사라지고 빈 화면이 렌더링**됨.

```diff
  // enabled 조건부 쿼리 — isLoading이 아닌 isPending 사용 필수
  const { data, isLoading } = useQuery({
    queryKey: ['todo', id],
    queryFn: () => fetchTodo(id),
    enabled: !!id,  // id가 없으면 fetch 안 함
  })
- if (isLoading) return <Spinner />  // v5: id 없으면 false → 빈 화면!
+ if (isPending) return <Spinner />   // v5: id 없으면 true → 로딩 표시
```

**적용 범위**: `enabled: false`, `enabled: !!variable`, `enabled: condition` 등 모든 조건부 쿼리.
커스텀 훅이 useQuery 결과를 래핑하여 `isLoading`을 반환하는 경우도 포함.

### useMutation의 isLoading → isPending (완전 제거)

useMutation에서는 `isLoading` 프로퍼티가 **완전히 제거**되었으므로 반드시 `isPending` 사용.
codemod가 처리하지 못하므로 수동으로 전체 변환 필요.

```diff
- const { mutate, isLoading } = useMutation({...})
+ const { mutate, isPending } = useMutation({...})

  // 별칭 사용 시
- const { mutate, isLoading: isSaving } = useMutation({...})
+ const { mutate, isPending: isSaving } = useMutation({...})
```

### status 문자열
```diff
- if (status === 'loading') { ... }
+ if (status === 'pending') { ... }
```

---

## 7. onSuccess / onError 콜백 제거 (useQuery)

### 패턴 A: 토스트 알림
```diff
- useQuery({
-   queryKey: ['todos'],
-   queryFn: fetchTodos,
-   onSuccess: () => toast.success('로딩 완료'),
-   onError: (err) => toast.error(err.message),
- })
+ const todosQuery = useQuery({
+   queryKey: ['todos'],
+   queryFn: fetchTodos,
+ })
+
+ useEffect(() => {
+   if (todosQuery.data) toast.success('로딩 완료')
+ }, [todosQuery.data])
+
+ useEffect(() => {
+   if (todosQuery.error) toast.error(todosQuery.error.message)
+ }, [todosQuery.error])
```

### 패턴 B: 전역 에러 처리 (권장)
```tsx
const queryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error, query) => {
      if (query.state.data !== undefined) {
        toast.error(`백그라운드 업데이트 실패: ${error.message}`)
      }
    },
  }),
})
```

### 패턴 C: 데이터 변환 → select 사용
```diff
- useQuery({
-   queryKey: ['todos'],
-   queryFn: fetchTodos,
-   onSuccess: (data) => setLocalState(data.map(transform)),
- })
+ const { data: transformedData } = useQuery({
+   queryKey: ['todos'],
+   queryFn: fetchTodos,
+   select: (data) => data.map(transform),
+ })
```

---

## 8. keepPreviousData → placeholderData

```diff
+ import { keepPreviousData } from '@tanstack/react-query'

- const { data, isPreviousData } = useQuery({
-   queryKey: ['todos', page],
-   queryFn: () => fetchTodos(page),
-   keepPreviousData: true,
- })
+ const { data, isPlaceholderData } = useQuery({
+   queryKey: ['todos', page],
+   queryFn: () => fetchTodos(page),
+   placeholderData: keepPreviousData,
+ })

- if (isPreviousData) { /* 이전 데이터 표시 중 */ }
+ if (isPlaceholderData) { /* 이전 데이터 표시 중 */ }
```

---

## 9. QueryClient 메서드 변경

```diff
- queryClient.invalidateQueries('todos')
- queryClient.invalidateQueries(['todos'])
+ queryClient.invalidateQueries({ queryKey: ['todos'] })

- queryClient.removeQueries('todos')
+ queryClient.removeQueries({ queryKey: ['todos'] })

- queryClient.cancelQueries(['todos'])
+ queryClient.cancelQueries({ queryKey: ['todos'] })

- queryClient.refetchQueries(['todos'])
+ queryClient.refetchQueries({ queryKey: ['todos'] })

- queryClient.getQueryState(['todos'], { active: true })
+ queryClient.getQueryState(['todos'])
```

---

## 10. 기타

### logger 제거
```diff
  const queryClient = new QueryClient({
-   logger: customLogger,
    defaultOptions: { ... },
  })
```

### custom context → custom queryClient
```diff
  const { data } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
-   context: customContext,
- })
+ }, customQueryClient)
```

### queryResult.remove() 제거
```diff
- const query = useQuery({ queryKey: ['todo', id], queryFn: fetchTodo })
- query.remove()  // v5에서 제거됨

+ const queryClient = useQueryClient()
+ queryClient.removeQueries({ queryKey: ['todo', id] })
```

### isDataEqual → structuralSharing
```diff
  useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
-   isDataEqual: (old, new) => old.id === new.id,
+   structuralSharing: (old, new) => old.id === new.id ? old : new,
  })
```

### useIsFetching / useIsMutating 필터 변경
```diff
- const count = useIsFetching(['todos'])
+ const count = useIsFetching({ queryKey: ['todos'] })

- const count = useIsMutating(['todos'])
+ const count = useIsMutating({ mutationKey: ['todos'] })
```

### useQueries 콜백 무시 (⚠️ TS가 허용하지만 v5 런타임에서 무시)

```tsx
// ❌ v5에서 실행되지 않음 — TS 에러도 안 남
useQueries({
  queries: items.map(item => ({
    queryKey: ['item', item.id],
    queryFn: () => fetchItem(item.id),
    onSuccess: (data) => handleSuccess(data),  // 무시됨!
    onError: (e) => handleError(e),            // 무시됨!
  }))
})

// ✅ queryOptions() 사용 시 TS가 잘못된 옵션을 잡아줌
import { queryOptions } from '@tanstack/react-query'

const itemQuery = (id: string) => queryOptions({
  queryKey: ['item', id],
  queryFn: () => fetchItem(id),
  // onSuccess: ...  ← TS 에러 발생!
})

useQueries({ queries: items.map(item => itemQuery(item.id)) })
```

---

## 11. useInfiniteQuery 추가 변경사항

### getNextPageParam 반환값 변경 (⚠️ 사일런트 버그)

v4에서는 `undefined` 반환이 "다음 페이지 없음"이었지만, v5에서는 `null` 반환이 필요합니다.
`undefined`를 반환하면 v5는 "아직 결정 안 됨"으로 해석하여 무한 fetch가 발생할 수 있습니다.

```diff
  useInfiniteQuery({
    queryKey: ['items'],
    queryFn: fetchItems,
    initialPageParam: 0,
    getNextPageParam: (lastPage) => {
-     return lastPage.hasMore ? lastPage.nextCursor : undefined
+     return lastPage.hasMore ? lastPage.nextCursor : null
    },
  })
```

### SSR dehydrate 기본 동작 변경

v5에서 `dehydrate`는 성공+실패 쿼리 모두 포함합니다 (v4: 성공만).
에러 상태가 클라이언트로 전달될 수 있으므로, 필요 시 필터링:

```tsx
// 에러 쿼리 제외하고 dehydrate
dehydrate(queryClient, {
  shouldDehydrateQuery: (query) => query.state.status === 'success',
})
```

---

## 13. queryFn이 undefined를 반환하면 안 됨 (⚠️ 런타임 에러)

v5에서는 `queryFn`이 `undefined`를 반환하면 즉시 에러를 던집니다.
v3/v4에서는 허용됐기 때문에 조건부 return 패턴이 코드베이스에 남아있을 수 있습니다.

```diff
// ❌ v5 에러: "Query data cannot be undefined"
useQuery({
  queryKey: ['userMeta', userId],
  queryFn: () => {
    if (userId) {
      return getUserMetaData(userId);
    }
    // userId 없으면 암묵적 undefined 반환 → 에러!
  }
})

// ✅ enabled로 처리
useQuery({
  queryKey: ['userMeta', userId],
  queryFn: () => getUserMetaData(userId),
  enabled: !!userId,
})
```

**검출 방법**: 에러 메시지 `Query data cannot be undefined. Affected query key: [...]`가 콘솔에 출력됨.

**스캔 패턴**: `queryFn` 내부에 `if (userId)`, `if (id)` 등 조건부 return이 있고 `enabled`가 없는 경우.

---

## 14. useQueries 결과에서 isLoading → isPending

`useQueries`가 반환하는 개별 쿼리 결과도 `isLoading` 시맨틱이 변경됩니다.
데이터 준비 완료 여부를 체크할 때는 `isPending`을 사용해야 합니다.

```diff
const results = useQueries({ queries: [...] })

- if (results.some((r) => r.isLoading)) return  // v5: isPending && isFetching → 조기 통과 가능
+ if (results.some((r) => r.isPending)) return  // v5: 데이터 없음 상태 정확히 체크
```

**왜 중요한가**: 캐시에 이전 데이터가 있는 경우 `isPending=false, isFetching=true` 상태가 발생할 수 있습니다.
이때 `isLoading=false`가 되어 가드를 통과하고 불완전한 데이터로 로직이 실행될 수 있습니다.

---

## 12. refetchPage → maxPages (기존)

```diff
  useInfiniteQuery({
    queryKey: ['items'],
    queryFn: fetchItems,
    initialPageParam: 0,
    getNextPageParam: (lastPage) => lastPage.next,
-   refetchPage: (page, idx) => idx === 0,
+   maxPages: 3,
  })
```

> `maxPages`는 **bi-directional infinite query**가 전제 — `getPreviousPageParam`도 정의되어야 동작.

---

## 15. useErrorBoundary → throwOnError (v4 → v5)

이름 변경. 동작은 동일 (에러 시 ErrorBoundary로 throw).

```diff
  useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
-   useErrorBoundary: true,
+   throwOnError: true,
  })

  useMutation({
    mutationFn: addTodo,
-   useErrorBoundary: (error) => error.status >= 500,
+   throwOnError: (error) => error.status >= 500,
  })

  // QueryClient defaults
  new QueryClient({
    defaultOptions: {
      queries: {
-       useErrorBoundary: true,
+       throwOnError: true,
      },
      mutations: {
-       useErrorBoundary: true,
+       throwOnError: true,
      },
    },
  })
```

---

## 16. hashQueryKey → hashKey

```diff
- import { hashQueryKey } from '@tanstack/react-query'
+ import { hashKey } from '@tanstack/react-query'

- const hash = hashQueryKey(['todos', { status: 'active' }])
+ const hash = hashKey(['todos', { status: 'active' }])
```

> `hashKey`는 **mutation key** 도 hashing함. `useIsMutating`/`useMutationState` predicate에서도 동일 함수 사용.

---

## 17. refetchInterval 콜백 시그니처 변경

v5에서는 callback이 query 객체만 받음. data는 `query.state.data`로 접근.

```diff
  useQuery({
    queryKey: ['live'],
    queryFn: fetchLive,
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

> `select`로 변환된 데이터가 필요하면 `query.state.data`(원본)에 동일한 변환을 다시 적용.

---

## 18. isDataEqual → structuralSharing 함수

```diff
+ import { replaceEqualDeep } from '@tanstack/react-query'

  useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
-   isDataEqual: (oldData, newData) => oldData?.id === newData.id,
+   structuralSharing: (oldData, newData) =>
+     oldData?.id === newData.id ? oldData : replaceEqualDeep(oldData, newData),
  })
```

> `structuralSharing: false`로 구조적 공유 자체를 끌 수도 있음.

---

## 19. Hydrate → HydrationBoundary (+ 동작 변경)

```diff
- import { Hydrate } from '@tanstack/react-query'
+ import { HydrationBoundary } from '@tanstack/react-query'

- <Hydrate state={dehydratedState}>
+ <HydrationBoundary state={dehydratedState}>
    <App />
- </Hydrate>
+ </HydrationBoundary>
```

**v5 동작 변경**:

1. `<HydrationBoundary>`는 **queries만 hydrate** — mutations 복원이 필요하면 `hydrate(queryClient, dehydratedState)` 직접 호출 또는 `persistQueryClient` 플러그인 사용.
2. 기존 캐시에 있는 쿼리는 **render → effect**에서 hydrate되도록 변경됨 — Server Component 전환 도중 클라이언트 캐시가 즉시 변하지 않음 (의도된 변경).

### dehydrate 옵션 함수화

```diff
  dehydrate(queryClient, {
-   dehydrateMutations: false,
-   dehydrateQueries: true,
+   shouldDehydrateQuery: (query) => query.state.status === 'success',
+   shouldDehydrateMutation: () => false,
  })
```

> 모든 mutation을 제외하려면 `shouldDehydrateMutation: () => false`.

---

## 20. 커스텀 context → queryClient 직접 전달

v5는 React 외 프레임워크 호환을 위해 React context 기반 옵션을 제거.

```diff
- // 1. 별도 context 생성 + 모든 곳에서 prop drilling
- const customContext = React.createContext<QueryClient | undefined>(undefined)
- <QueryClientProvider client={qc1} context={customContext}>
- useQuery({ queryKey, queryFn, context: customContext })

+ // v5: queryClient 인스턴스를 훅의 두 번째 인자로 직접 전달
+ const { data } = useQuery({ queryKey, queryFn }, customQueryClient)
+ queryClient.invalidateQueries({ queryKey: ['todos'] }) // (이미 인스턴스 메서드)
```

> `<QueryClientProvider contextSharing>` prop도 제거됨 — microfrontend에서 같은 캐시 공유는 같은 `queryClient` 인스턴스를 직접 import.

---

## 21. QueryClient 메서드 단일 객체 인자화 (전체)

`invalidateQueries` 외에도 모든 `queryClient` 메서드가 단일 객체 인자화 됨.

```diff
- queryClient.fetchQuery(['todos'], fetchTodos, { staleTime: 0 })
+ queryClient.fetchQuery({ queryKey: ['todos'], queryFn: fetchTodos, staleTime: 0 })

- queryClient.prefetchQuery(['todos'], fetchTodos)
+ queryClient.prefetchQuery({ queryKey: ['todos'], queryFn: fetchTodos })

- queryClient.fetchInfiniteQuery(['projects'], fetchProjects, { ... })
+ queryClient.fetchInfiniteQuery({
+   queryKey: ['projects'],
+   queryFn: fetchProjects,
+   initialPageParam: 0,
+   getNextPageParam: (last) => last.next ?? null,
+ })

- queryClient.prefetchInfiniteQuery(['projects'], fetchProjects)
+ queryClient.prefetchInfiniteQuery({ queryKey, queryFn, initialPageParam: 0, getNextPageParam })

- queryClient.setQueriesData(['todos'], updater, { active: true })
+ queryClient.setQueriesData({ queryKey: ['todos'], type: 'active' }, updater)

- queryClient.getQueriesData(['todos'])
+ queryClient.getQueriesData({ queryKey: ['todos'] })

- queryClient.isFetching(['todos'])
+ queryClient.isFetching({ queryKey: ['todos'] })

- queryCache.find(['todos'])
+ queryCache.find({ queryKey: ['todos'] })

- queryCache.findAll(['todos'])
+ queryCache.findAll({ queryKey: ['todos'] })
```

`getQueryData` / `getQueryState`는 **filters 인자가 제거**되어 queryKey만 받음:

```diff
- queryClient.getQueryData(['todos'], { exact: true })
+ queryClient.getQueryData(['todos'])

- queryClient.getQueryState(['todos'], { active: true })
+ queryClient.getQueryState(['todos'])
```

---

## 22. setQueryDefaults — 등록 순서 변경

v5는 매칭되는 모든 default를 merge하므로 **일반 → 구체** 순서로 등록해야 의도대로 override됨.

```diff
- // v4: 첫 매치만 사용 → 순서 무관
- queryClient.setQueryDefaults(['todo', 'detail'], { retry: true, staleTime: 10_000 })
- queryClient.setQueryDefaults(['todo'], { retry: false, staleTime: 60_000 })

+ // v5: 모두 merge — 일반부터 구체 순서로
+ queryClient.setQueryDefaults(['todo'], { retry: false, staleTime: 60_000 })
+ queryClient.setQueryDefaults(['todo', 'detail'], { retry: true, staleTime: 10_000 })
+ // 결과: ['todo', 'detail'] 쿼리는 { retry: true, staleTime: 10_000 } 적용 (구체 우선)
```

---

## 23. 서버사이드 retry 기본값 변경

v5에서 서버 환경의 기본 `retry: 3` → `0` 으로 변경. SSR/RSC 환경에서 retry가 필요하면 명시:

```diff
+ // 서버에서도 retry가 필요하면 명시
+ const queryClient = new QueryClient({
+   defaultOptions: { queries: { retry: typeof window === 'undefined' ? 2 : 3 } },
+ })
```

---

## 24. queryFn cancellation — promise.cancel → AbortSignal

v3 패턴은 v4부터 동작하지 않음.

```diff
- function fetchTodos() {
-   const controller = new AbortController()
-   const promise = fetch('/todos', { signal: controller.signal }).then(r => r.json())
-   promise.cancel = () => controller.abort()  // v3 패턴
-   return promise
- }

+ // v4+: queryFn이 받는 signal 사용
+ useQuery({
+   queryKey: ['todos'],
+   queryFn: ({ signal }) => fetch('/todos', { signal }).then(r => r.json()),
+ })
```

---

## 25. v3 → v4 추가 변경 (codemod 미처리)

### 25-1. `idle` status 제거 / fetchStatus 도입

```diff
- if (status === 'idle') return <Disabled />
+ if (fetchStatus === 'idle' && !data) return <Disabled />
+ // 또는 enabled 사용으로 분기 단순화
```

### 25-2. 필터 API 통합

```diff
- queryClient.invalidateQueries(['todos'], { active: true, refetchActive: true })
+ queryClient.invalidateQueries({ queryKey: ['todos'], type: 'active', refetchType: 'active' })

- queryClient.refetchQueries({ inactive: true })
+ queryClient.refetchQueries({ type: 'inactive' })
```

### 25-3. cancelRefetch 기본값 변경

```diff
  // v4부터 imperative refetch는 기본적으로 진행중 요청을 취소함
  // v3 동작이 필요하면 false 명시
- queryClient.refetchQueries(['todos'])
+ queryClient.refetchQueries({ queryKey: ['todos'] }, { cancelRefetch: false })
```

### 25-4. notifyOnChangeProps "tracked" 제거

```diff
  useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
-   notifyOnChangeProps: 'tracked',  // v4: 기본 동작 → 옵션 자체 제거
+   // (옵션 자체 제거 — 기본이 tracked)
  })

  // 모든 변경에 대해 re-render가 필요하면 'all'
  useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
+   notifyOnChangeProps: 'all',
  })
```

### 25-5. cache 이벤트 이름 단축

```diff
  queryCache.subscribe((event) => {
-   if (event.type === 'queryAdded') { ... }
-   if (event.type === 'queryUpdated') { ... }
-   if (event.type === 'queryRemoved') { ... }
+   if (event.type === 'added') { ... }
+   if (event.type === 'updated') { ... }
+   if (event.type === 'removed') { ... }
  })
```

---

## 26. 신규 hook 도입 (선택)

### 26-1. useSuspenseQuery / useSuspenseInfiniteQuery / useSuspenseQueries

`suspense: true` 플래그 대체. data가 항상 정의됨.

```diff
- // v4: 플래그 방식
- const { data } = useQuery({
-   queryKey: ['todo', id],
-   queryFn: () => fetchTodo(id),
-   suspense: true,
- })
- // data: Todo | undefined  (TS 타입은 그대로 undefined 가능성 남음)

+ // v5: 전용 hook
+ const { data } = useSuspenseQuery({
+   queryKey: ['todo', id],
+   queryFn: () => fetchTodo(id),
+ })
+ // data: Todo  (undefined 불가)
```

> `useSuspenseQuery`는 `enabled` / `placeholderData` / `throwOnError` 옵션 사용 불가.

### 26-2. useMutationState — 전역 mutation 상태

```tsx
import { useMutationState } from '@tanstack/react-query'

// 진행 중인 'addTodo' mutation들의 variables 모으기 (Optimistic UI)
const pendingNewTodos = useMutationState({
  filters: { mutationKey: ['addTodo'], status: 'pending' },
  select: (mutation) => mutation.state.variables as { text: string },
})
```

### 26-3. useQueries combine

```diff
  const results = useQueries({
    queries: ids.map(id => ({ queryKey: ['item', id], queryFn: () => fetchItem(id) })),
+   combine: (results) => ({
+     data: results.map(r => r.data).filter(Boolean),
+     isPending: results.some(r => r.isPending),
+     isError: results.some(r => r.isError),
+   }),
  })
- const data = results.map(r => r.data).filter(Boolean)  // 직접 합성하던 로직 제거
```

### 26-4. Infinite query 다중 페이지 prefetch

```tsx
// 라우트 진입 시 첫 3페이지를 미리 적재
queryClient.prefetchInfiniteQuery({
  queryKey: ['feed'],
  queryFn: ({ pageParam }) => fetchFeed(pageParam),
  initialPageParam: 0,
  getNextPageParam: (last) => last.next ?? null,
  pages: 3,
})
```

---

## 27. Codemod 실행 (요약)

### v4 codemod (v3 → v4)

```bash
# import 경로
npx jscodeshift@latest ./src --extensions=ts,tsx --parser=tsx \
  --transform=./node_modules/@tanstack/react-query/build/codemods/src/v4/replace-import-specifier.cjs

# 문자열 queryKey → 배열
npx jscodeshift@latest ./src --extensions=ts,tsx --parser=tsx \
  --transform=./node_modules/@tanstack/react-query/build/codemods/src/v4/key-transformation.cjs
```

### v5 codemod (v4 → v5)

```bash
# 위치 인자 → 단일 객체 (가장 큰 변환)
npx jscodeshift@latest ./src --extensions=ts,tsx --parser=tsx \
  --transform=./node_modules/@tanstack/react-query/build/codemods/src/v5/remove-overloads/remove-overloads.cjs
```

### codemod 한계 (공식 문서)

- "best efforts" — 변환 결과는 **사람이 검토 필수**
- 첫 인자가 이미 객체이고 `queryKey`/`mutationKey`가 있으면 건드리지 않음
- 첫 인자가 array/identifier가 아닌 동적 패턴은 콘솔에 미처리 메시지 출력 → 수동 변환 필요
- 변환 후 prettier/eslint 실행 필수
- TypeScript 파일에 `--parser=tsx` 누락하면 변환이 적용되지 않음

---

## 28. Error 타입 기본값 변경 (unknown → Error)

```diff
- // v4: error 타입은 unknown — instanceof 검사 필요
- const { data, error } = useQuery({ queryKey, queryFn })
- if (error && error instanceof Error) console.log(error.message)

+ // v5: 기본 Error
+ const { data, error } = useQuery({ queryKey, queryFn })
+ if (error) console.log(error.message)  // ✅ 타입 OK

+ // 비-Error를 던지는 경우 generic으로 명시
+ useQuery<Todo[], string>({ queryKey, queryFn: async () => { throw 'boom' } })

+ // 또는 모듈 augmentation으로 전역 에러 타입 고정
+ declare module '@tanstack/react-query' {
+   interface Register { defaultError: AxiosError }
+ }
```