# TanStack Query v5 API 레퍼런스

> 변환 후 코드가 올바른지 확인할 때 사용합니다.
> 출처: [v4 마이그레이션 가이드](https://tanstack.com/query/v4/docs/framework/react/guides/migrating-to-react-query-4) · [v5 마이그레이션 가이드](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5)

## 환경 요구사항 (v5)

| 항목 | 최소 버전 |
|------|----------|
| React | **18.0+** (`useSyncExternalStore` 사용, shim 없음) |
| TypeScript | **4.7+** (타입 추론 개선 의존) |
| Node | 모던 브라우저용 browserslist (구형 브라우저 미지원) |

> Private class fields가 진짜 ECMAScript private로 변경됨 — 런타임에서 내부 필드 접근 불가.

---

## useQuery

```tsx
const {
  data,          // TData | undefined
  error,         // Error | null (v5: 기본 Error, 구 unknown)
  isPending,     // boolean — 데이터 없음 & 쿼리 활성
  isLoading,     // boolean — isPending && isFetching (구 isInitialLoading)
  isFetching,    // boolean — 백그라운드 포함 fetch 중
  isError,
  isSuccess,
  isPaused,      // boolean — networkMode로 인해 pause 상태인지
  isStale,
  isFetched,
  isFetchedAfterMount,
  status,        // 'pending' | 'error' | 'success'  (구 'loading' → 'pending')
  fetchStatus,   // 'fetching' | 'paused' | 'idle'  (v3 status: 'idle' 자리)
  isPlaceholderData, // boolean (구 isPreviousData)
  refetch,
  dataUpdatedAt,
  errorUpdatedAt,
  failureCount,
  failureReason,
  errorUpdateCount,
} = useQuery({
  queryKey: ['todos', { status: 'active' }],   // readonly unknown[] (문자열 단독 불가)
  queryFn: ({ queryKey, signal, meta, pageParam }) => fetchTodos(queryKey[1]),
  enabled: true,
  staleTime: 0,
  gcTime: 5 * 60 * 1000,         // 구 cacheTime
  refetchInterval: (query) => 5000, // ⚠️ v5: query만 받음 (v4: data, query)
  refetchIntervalInBackground: false,
  refetchOnWindowFocus: true,
  refetchOnMount: true,
  refetchOnReconnect: true,
  retry: 3,
  retryOnMount: true,
  retryDelay: (attempt, error) => Math.min(1000 * 2 ** attempt, 30000),
  select: (data) => data.filter(todo => todo.active),
  placeholderData: keepPreviousData, // 또는 (prevData, prevQuery) => prevData
  initialData: () => [],
  initialDataUpdatedAt: () => Date.now(),
  structuralSharing: true,        // 또는 (oldData, newData) => mergedData
  networkMode: 'online',          // 'online' | 'always' | 'offlineFirst'
  throwOnError: false,             // 구 useErrorBoundary (v5 이름 변경)
  meta: { source: 'list' },
  notifyOnChangeProps: undefined,  // ⚠️ "tracked" 제거됨 — 기본이 tracked, 'all'로 opt-out
  queryKeyHashFn: undefined,
}, queryClient?)                   // 선택: custom queryClient 인스턴스
```

### 상태 전이 규칙

| v4 | v5 | 의미 |
|----|----|------|
| `status: 'loading'` | `status: 'pending'` | 데이터 없음 |
| `isLoading` | `isPending` | 데이터 없음 & 쿼리 활성 |
| `isInitialLoading` | `isLoading` | `isPending && isFetching` |
| `isPreviousData` | `isPlaceholderData` | placeholder 데이터 표시 중 |

> ⚠️ `enabled: false` 인 쿼리에서 v3은 `isLoading: true`였지만 v5는 `isPending: true / isFetching: false / isLoading: false`. 로딩 UI 사용처는 `isPending` 사용 필수.

---

## useMutation

```tsx
const {
  mutate,        // (variables, { onSuccess?, onError?, onSettled? }) => void
  mutateAsync,   // (variables, opts?) => Promise<TData>
  data,
  error,
  isPending,     // ⚠️ 구 isLoading 완전 제거 (codemod 미처리)
  isError,
  isSuccess,
  isIdle,
  isPaused,
  status,        // 'idle' | 'pending' | 'error' | 'success'
  variables,     // 현재 mutation의 변수 (Optimistic UI에 직접 활용 가능)
  failureCount,
  failureReason,
  submittedAt,
  reset,
} = useMutation({
  mutationKey: ['addTodo'],        // 선택
  mutationFn: (newTodo) => axios.post('/todos', newTodo),
  onMutate: async (variables) => { /* optimistic update */ return ctx },
  onSuccess: (data, variables, context) => { /* 성공 (v5에서도 유지) */ },
  onError: (error, variables, context) => { /* 실패 (v5에서도 유지) */ },
  onSettled: (data, error, variables, context) => { /* 완료 (v5에서도 유지) */ },
  retry: 0,
  retryDelay: 1000,
  gcTime: 5 * 60 * 1000,
  networkMode: 'online',
  throwOnError: false,             // 구 useErrorBoundary
  meta: { invalidates: ['todos'] },
})
```

> useMutation의 `onSuccess/onError/onSettled`는 v5에서도 **유지**됩니다 (useQuery만 제거).

### v5 신규 Optimistic Update 패턴 (variables 활용)

```tsx
const addTodoMutation = useMutation({
  mutationFn: (newTodo: string) => axios.post('/api/todos', { text: newTodo }),
  onSettled: () => queryClient.invalidateQueries({ queryKey: ['todos'] }),
})

// 캐시 직접 조작 없이 isPending + variables 만으로 optimistic UI
return (
  <ul>
    {todos.map(t => <li key={t.id}>{t.text}</li>)}
    {addTodoMutation.isPending && (
      <li style={{ opacity: 0.5 }}>{addTodoMutation.variables}</li>
    )}
  </ul>
)
```

---

## useInfiniteQuery

```tsx
const {
  data,                  // { pages: TData[], pageParams: TPageParam[] }
  fetchNextPage,
  fetchPreviousPage,
  hasNextPage,
  hasPreviousPage,
  isFetchingNextPage,
  isFetchingPreviousPage,
  isPending,
  isLoading,
  ...
} = useInfiniteQuery({
  queryKey: ['projects'],
  queryFn: ({ pageParam, queryKey, signal, direction }) => fetchProjects(pageParam),
  initialPageParam: 0,                     // ⚠️ v5 필수 (기본값 제거됨)
  getNextPageParam: (lastPage, allPages, lastPageParam, allPageParams) =>
    lastPage.nextCursor ?? null,            // ⚠️ v5 필수 (옵션 아님)
  getPreviousPageParam: (firstPage, allPages, firstPageParam, allPageParams) =>
    firstPage.prevCursor ?? null,
  maxPages: 5,                              // v5 신규: 캐시 최대 페이지 수
})
```

> ⚠️ `fetchNextPage(pageParam)` 의 manual `pageParam` 인자 제거됨 — `getNextPageParam`이 항상 결정.
> ⚠️ `null` 반환만 "더 이상 없음"으로 인식. `undefined` 반환 시 "결정 안 됨"으로 해석되어 무한 fetch 가능.

### 다중 페이지 prefetch (v5 신규)

```tsx
queryClient.prefetchInfiniteQuery({
  queryKey: ['projects'],
  queryFn: fetchProjects,
  initialPageParam: 0,
  getNextPageParam: (last) => last.next,
  pages: 3,   // v5: 3페이지까지 미리 가져옴
})
```

---

## useSuspenseQuery (v5 신규)

```tsx
// React Suspense boundary 내에서 사용
// data가 항상 TData (undefined 불가)
// enabled / placeholderData / throwOnError 옵션 사용 불가

const { data } = useSuspenseQuery({
  queryKey: ['todo', todoId],
  queryFn: () => fetchTodo(todoId),
})
// data: TData (not TData | undefined)
```

## useSuspenseInfiniteQuery (v5 신규)

```tsx
const { data, fetchNextPage } = useSuspenseInfiniteQuery({
  queryKey: ['projects'],
  queryFn: ({ pageParam }) => fetchProjects(pageParam),
  initialPageParam: 0,
  getNextPageParam: (last) => last.next ?? null,
})
// data.pages 가 항상 정의됨
```

## useSuspenseQueries (v5 신규)

```tsx
const results = useSuspenseQueries({
  queries: ids.map(id => ({
    queryKey: ['item', id],
    queryFn: () => fetchItem(id),
  })),
})
// 각 result의 data 가 항상 정의됨
```

> Suspense 훅은 v4의 `suspense: true` 플래그를 대체. 플래그 방식은 v5에서 제거됨.

---

## useQueries

```tsx
const results = useQueries({
  queries: items.map(item => ({
    queryKey: ['item', item.id],
    queryFn: () => fetchItem(item.id),
    staleTime: 5 * 60 * 1000,
    // ⚠️ onSuccess/onError 두면 TS는 통과하지만 v5 런타임에서 무시됨
  })),
  combine: (results) => ({                  // v5 신규
    data: results.map(r => r.data),
    isPending: results.some(r => r.isPending),
    isSuccess: results.every(r => r.isSuccess),
  }),
})
```

> `placeholderData`에서 `previousData` 인자가 useQueries에는 전달되지 않음(동적 쿼리 특성).

---

## queryOptions (v5 신규 헬퍼)

```tsx
import { queryOptions } from '@tanstack/react-query'

// 쿼리 정의를 한 곳에서 관리 (타입 안전)
export const todosQueryOptions = queryOptions({
  queryKey: ['todos'] as const,
  queryFn: fetchTodos,
  staleTime: 5 * 60 * 1000,
})

useQuery(todosQueryOptions)
useSuspenseQuery(todosQueryOptions)
queryClient.prefetchQuery(todosQueryOptions)
queryClient.ensureQueryData(todosQueryOptions)

// getQueryData에서 타입 자동 추론
const data = queryClient.getQueryData(todosQueryOptions.queryKey)
//    ^? Todo[] | undefined
```

> `useQueries`에 `queryOptions()` 결과를 사용하면 잘못된 옵션(예: 제거된 `onSuccess`)을 TS가 잡아줌.

## infiniteQueryOptions (v5 신규)

```tsx
import { infiniteQueryOptions } from '@tanstack/react-query'

export const projectsInfiniteOptions = infiniteQueryOptions({
  queryKey: ['projects'] as const,
  queryFn: ({ pageParam }) => fetchProjects(pageParam),
  initialPageParam: 0,
  getNextPageParam: (last) => last.next ?? null,
})
```

---

## useMutationState (v5 신규)

전역 mutation 상태 추적 (예: 글로벌 로딩 인디케이터, optimistic UI 통합).

```tsx
import { useMutationState } from '@tanstack/react-query'

// 모든 pending mutation의 variables 수집
const variables = useMutationState({
  filters: { mutationKey: ['addTodo'], status: 'pending' },
  select: (mutation) => mutation.state.variables,
})
```

## useQueryErrorResetBoundary (기존 유지, v5 안정화)

```tsx
import { useQueryErrorResetBoundary } from '@tanstack/react-query'
import { ErrorBoundary } from 'react-error-boundary'

const { reset } = useQueryErrorResetBoundary()

<ErrorBoundary onReset={reset} fallbackRender={...}>
  <Component />
</ErrorBoundary>
```

---

## QueryClient

```tsx
import {
  QueryClient,
  QueryCache,
  MutationCache,
} from '@tanstack/react-query'

const queryClient = new QueryClient({
  // ⚠️ logger 옵션 v5에서 제거됨
  queryCache: new QueryCache({
    onError: (error, query) => {
      // 전역 에러 핸들링 (useQuery onError 대체)
      console.error('Query failed:', error)
    },
    onSuccess: (data, query) => {
      // 전역 성공 핸들링 (useQuery onSuccess 대체)
    },
    onSettled: (data, error, query) => {},
  }),
  mutationCache: new MutationCache({
    onError: (error, variables, context, mutation) => {},
    onSuccess: (data, variables, context, mutation) => {},
    onSettled: (data, error, variables, context, mutation) => {},
    onMutate: (variables, mutation) => {},
  }),
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,
      gcTime: 5 * 60 * 1000,        // 구 cacheTime
      retry: 1,                      // ⚠️ 서버사이드 기본값은 0 (v5)
      refetchOnWindowFocus: false,
      throwOnError: false,           // 구 useErrorBoundary
      networkMode: 'online',
    },
    mutations: {
      gcTime: 5 * 60 * 1000,
      networkMode: 'online',
      throwOnError: false,
    },
    dehydrate: {                     // QueryClient 레벨 dehydrate 옵션
      shouldDehydrateQuery: (query) => query.state.status === 'success',
    },
    hydrate: {},
  },
})
```

### 주요 메서드 (v5 — 모두 객체 인자 필수)

```tsx
// 필터/조작 — 모두 단일 객체 인자
queryClient.invalidateQueries({ queryKey: ['todos'] }, { throwOnError: false, cancelRefetch: true })
queryClient.removeQueries({ queryKey: ['todos'] })
queryClient.cancelQueries({ queryKey: ['todos'] })
queryClient.refetchQueries({ queryKey: ['todos'] }, { throwOnError, cancelRefetch })
queryClient.resetQueries({ queryKey: ['todos'] }, { throwOnError, cancelRefetch })
queryClient.isFetching({ queryKey: ['todos'] })
queryClient.isMutating({ mutationKey: ['addTodo'] })

// 캐시 단순 read — queryKey 단독 인자
queryClient.getQueryData(['todos'])         // (filters 인자 제거)
queryClient.getQueryState(['todos'])        // (filters 인자 제거)
queryClient.getQueriesData({ queryKey: ['todos'] })  // queries 다수
queryClient.setQueryData(['todos'], (old) => [...old, newTodo])
queryClient.setQueriesData({ queryKey: ['todos'] }, updater, options)

// 쿼리 fetch/prefetch
queryClient.fetchQuery({ queryKey, queryFn, ...options })
queryClient.prefetchQuery({ queryKey, queryFn, ...options })
queryClient.fetchInfiniteQuery({ queryKey, queryFn, initialPageParam, getNextPageParam, pages })
queryClient.prefetchInfiniteQuery({ queryKey, queryFn, initialPageParam, getNextPageParam, pages })
queryClient.ensureQueryData({ queryKey, queryFn })
queryClient.ensureInfiniteQueryData({ queryKey, queryFn, initialPageParam, getNextPageParam })

// 쿼리 defaults — 일반 → 구체 순으로 등록 (merge 동작)
queryClient.setQueryDefaults(['todo'], { retry: false, staleTime: 60_000 })
queryClient.setQueryDefaults(['todo', 'detail'], { retry: true, staleTime: 10_000 })
queryClient.getQueryDefaults(['todo', 'detail'])
//  ⚠️ v5: 매칭되는 모든 등록을 merge (v4: 첫 매치만 반환)

queryClient.setMutationDefaults(['addTodo'], { ...options })
queryClient.getMutationDefaults(['addTodo'])

// 필터 옵션
queryClient.invalidateQueries({
  queryKey: ['todos'],
  type: 'active',         // 'active' | 'inactive' | 'all'
  exact: false,
  predicate: (query) => true,
  refetchType: 'active',  // 'active' | 'inactive' | 'all' | 'none'
  fetchStatus: 'idle',
  stale: true,
})

queryClient.clear()       // 전체 캐시 비우기
queryClient.mount()
queryClient.unmount()
queryClient.resumePausedMutations()  // 오프라인 → 온라인 전환 시
```

### QueryCache / MutationCache 메서드

```tsx
const queryCache = queryClient.getQueryCache()
queryCache.find({ queryKey: ['todos'] })           // ⚠️ v5: 객체 인자
queryCache.findAll({ queryKey: ['todos'] })        // ⚠️ v5: 객체 인자
queryCache.subscribe(({ type, query, action }) => {
  // type: 'added' | 'removed' | 'updated' | 'observerAdded' | 'observerRemoved' | 'observerResultsUpdated'
  // ⚠️ v4부터 'queryAdded' → 'added' 등으로 단축됨
})
queryCache.notify(event)
queryCache.clear()
queryCache.getAll()

const mutationCache = queryClient.getMutationCache()
mutationCache.subscribe(({ type, mutation }) => {
  // type: 'added' | 'removed' | 'updated' (v4부터 통일)
})
```

---

## keepPreviousData (유틸리티 함수)

```tsx
import { keepPreviousData } from '@tanstack/react-query'

useQuery({
  queryKey: ['items', page],
  queryFn: () => fetchItems(page),
  placeholderData: keepPreviousData,  // 이전 queryKey 데이터 유지
})

// 또는 커스텀:
placeholderData: (previousData, previousQuery) => previousData
```

### `keepPreviousData` → `placeholderData` 동작 차이 (주의)

- v4 `keepPreviousData: true` → 직전 쿼리의 `error` 상태도 보존 (status 그대로)
- v5 `placeholderData: keepPreviousData` → 항상 `status: 'success'`로 표시
- v5에서는 `dataUpdatedAt`이 `0`으로 초기화됨 — 갱신 시각 추적 시 `useEffect`로 별도 관리 필요

---

## structuralSharing (isDataEqual 대체)

```tsx
import { replaceEqualDeep } from '@tanstack/react-query'

useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  // 구 isDataEqual 대체 패턴
  structuralSharing: (oldData, newData) =>
    customCheck(oldData, newData) ? oldData : replaceEqualDeep(oldData, newData),
})

// 또는 단순 boolean
structuralSharing: false  // 구조적 공유 비활성
```

---

## hashKey (구 hashQueryKey)

```tsx
import { hashKey } from '@tanstack/react-query'  // ⚠️ v5: hashQueryKey → hashKey

const hash = hashKey(['todos', { status: 'active' }])

// useIsMutating / useMutationState predicate에서 활용
useIsMutating({
  predicate: (mutation) => hashKey(mutation.options.mutationKey) === hash,
})
```

---

## SSR / Hydration

```tsx
import {
  HydrationBoundary,             // ⚠️ 구 Hydrate (v5 이름 변경)
  dehydrate,
  hydrate,
} from '@tanstack/react-query'   // ⚠️ v4부터 'react-query/hydration' → 메인 패키지로 이동

// Server
const dehydratedState = dehydrate(queryClient, {
  // v5: 함수형만 (boolean 옵션 제거됨)
  shouldDehydrateQuery: (query) => query.state.status === 'success',
  shouldDehydrateMutation: () => false,
})

// Client
<HydrationBoundary state={dehydratedState}>
  <App />
</HydrationBoundary>
```

> ⚠️ **v5 동작 변경**:
> 1. `HydrationBoundary`는 **queries만 hydrate** (mutations는 제외) — mutation hydrate가 필요하면 저수준 `hydrate()` 호출 또는 `persistQueryClient` 사용.
> 2. 기존 캐시에 있는 쿼리는 **render가 아닌 effect에서 hydrate** — Server Component 전환 중 조기 갱신 방지.
> 3. `dehydrate` 기본 동작이 v5에서 성공+실패 쿼리 모두 포함 (v4 기본은 성공만이었으나, 일부 환경에서 변경됨 — `shouldDehydrateQuery`로 명시 권장).

---

## Persistence (v4부터 패키지/이름 변경)

```tsx
// ⚠️ 패키지 분리 + 이름 변경 (v3 → v4)
import { persistQueryClient } from '@tanstack/react-query-persist-client'
import { createSyncStoragePersister } from '@tanstack/query-sync-storage-persister'
import { createAsyncStoragePersister } from '@tanstack/query-async-storage-persister'

const persister = createSyncStoragePersister({ storage: window.localStorage })

persistQueryClient({
  queryClient,
  persister,
  maxAge: 1000 * 60 * 60 * 24,
})
```

| v3 | v4+ |
|----|----|
| `react-query/persistQueryClient-experimental` | `@tanstack/react-query-persist-client` |
| `createWebStoragePersistor` | `createSyncStoragePersister` |
| `createAsyncStoragePersistor` | `createAsyncStoragePersister` |
| 인터페이스 `Persistor` | 인터페이스 `Persister` |

### experimental_createPersister (v5 신규)

쿼리별 fine-grained persistence:

```tsx
import { experimental_createPersister } from '@tanstack/react-query-persist-client'

const persister = experimental_createPersister({
  storage: window.localStorage,
  maxAge: 1000 * 60 * 60 * 12,
})

useQuery({
  queryKey: ['heavy-data'],
  queryFn: fetchHeavy,
  persister,         // 이 쿼리만 persist
})
```

---

## useIsFetching / useIsMutating

```tsx
// ⚠️ v5: 객체 인자 필수
const fetchingCount = useIsFetching({ queryKey: ['todos'], type: 'active' })
const mutatingCount = useIsMutating({ mutationKey: ['addTodo'] })
```

---

## QueryClientProvider

```tsx
<QueryClientProvider client={queryClient}>
  <App />
</QueryClientProvider>

// ⚠️ v5: contextSharing prop 제거됨 (microfrontend 시 queryClient 직접 전달)
// ⚠️ v5: 커스텀 context prop 제거 — 훅의 두 번째 인자로 queryClient 전달
```

```tsx
// v5: 마이크로프론트엔드 등에서 별도 QueryClient 사용 시
const { data } = useQuery({ queryKey, queryFn }, customQueryClient)
```

---

## Query 함수 시그니처 / Cancellation

```tsx
queryFn: async ({ queryKey, signal, meta, pageParam, direction }) => {
  // signal: AbortSignal — fetch / axios 등에 그대로 전달
  // ⚠️ v3의 promise.cancel 패턴은 제거됨 — AbortSignal 사용
  return fetch('/api/todos', { signal }).then(r => r.json())
}
```

---

## notifyManager (배칭 커스터마이즈)

```tsx
import { notifyManager } from '@tanstack/react-query'
// ⚠️ v5: react-dom unstable_batchedUpdates 자동 설정 제거 (React 18에서 noop)
// 다른 환경(예: solid-js)에서 배칭이 필요하면 직접 설정
notifyManager.setBatchNotifyFunction(batch)
```

---

## TypeScript 에러 타입 등록 (v5)

```ts
// 전역 에러 타입을 Error 외 타입으로 사용하려면 모듈 augmentation
declare module '@tanstack/react-query' {
  interface Register {
    defaultError: AxiosError
  }
}
// 또는 호출별 generic
useQuery<Todo[], MyError>({ queryKey, queryFn })
```

> v5 기본 error 타입: `unknown` → **`Error`** 로 변경됨.

---

## 빠른 변경 매핑 표 (v4 → v5)

| 영역 | v4 | v5 |
|------|----|----|
| 시그니처 | 위치 인자 다중 오버로드 | 단일 객체만 |
| `cacheTime` | ✓ | `gcTime` |
| `useErrorBoundary` | ✓ | `throwOnError` |
| `keepPreviousData: true` | ✓ | `placeholderData: keepPreviousData` |
| `isPreviousData` | ✓ | `isPlaceholderData` |
| `status: 'loading'` | ✓ | `status: 'pending'` |
| `isLoading` | 초기+백그라운드 | 초기만 (`isPending && isFetching`) |
| `isInitialLoading` | ✓ | 사용 안 함 (새 `isLoading`이 같은 의미) |
| `useQuery onSuccess/onError/onSettled` | ✓ | 제거 (mutation은 유지) |
| `<Hydrate>` | ✓ | `<HydrationBoundary>` |
| `Hydrate` mutations 포함 | ✓ | queries만 |
| `refetchInterval(data, query)` | ✓ | `(query)`만 |
| `useQuery().remove()` | ✓ | `queryClient.removeQueries` |
| `isDataEqual` | ✓ | `structuralSharing(oldData, newData)` |
| `hashQueryKey` | ✓ | `hashKey` |
| `refetchPage` | ✓ | `maxPages` |
| `getNextPageParam` 옵션 | 옵션 | **필수** |
| `initialPageParam` | 없음 | **필수** |
| `fetchNextPage(pageParam)` | ✓ | manual 인자 제거 |
| `getNextPageParam`이 `undefined` | "없음" | "결정 안 됨" — `null` 사용 |
| 서버사이드 retry 기본값 | 3 | **0** |
| `logger` 옵션 | ✓ | 제거 |
| 커스텀 `context` | ✓ | `queryClient` 직접 전달 |
| `contextSharing` | ✓ | 제거 |
| `unstable_batchedUpdates` 자동 | ✓ | 제거 (`notifyManager.setBatchNotifyFunction`) |
| `navigator.onLine` | ✓ | 제거 (online/offline 이벤트만) |
| Window focus refetch | `focus` + `visibilitychange` | `visibilitychange`만 |
| Error 기본 타입 | `unknown` | `Error` |
| TypeScript 최소 | 4.1 | **4.7** |
| React 최소 | 16.8 | **18.0** |
| `prefer-query-object-syntax` ESLint | ✓ | 제거 |
| `setQueryDefaults` 매칭 | 첫 매치 | **모두 merge** (일반 → 구체 순) |
