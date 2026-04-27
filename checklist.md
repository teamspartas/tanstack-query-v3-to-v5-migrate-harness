# TanStack Query v3 → v5 마이그레이션 체크리스트

> 프로젝트 루트에 `TANSTACK_V5_MIGRATION.md`로 복사하고 진행하며 체크합니다.
> 출처: [v4 가이드](https://tanstack.com/query/v4/docs/framework/react/guides/migrating-to-react-query-4) · [v5 가이드](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5)

## 0. 환경 전제 (먼저 확인)

- [ ] **React 18.0+** (v5 필수, `useSyncExternalStore` 사용 — shim 없음)
- [ ] **TypeScript 4.7+** (v5 필수 — 4.1은 v4 기준)
- [ ] 모던 브라우저 타겟 (browserslist 갱신 — IE/구형 Safari 등 미지원)
- [ ] 모노레포라면 영향 패키지 전수 조사 (`pnpm-workspace.yaml`/`turbo.json`)
- [ ] 공유 라이브러리 패키지면 `react-query`를 `peerDependencies`로 이동
- [ ] 빌드/테스트/CI 환경에서 ESM `exports` 필드 호환 확인 (내부 경로 import 차단)

## A. 패키지 & Import (v3 → v4)

- [ ] `react-query` → `@tanstack/react-query` 교체 (codemod: `replace-import-specifier.cjs`)
- [ ] `react-query/devtools` → `@tanstack/react-query-devtools`
- [ ] `react-query/hydration` → `@tanstack/react-query` (hydration export 통합)
- [ ] persist 패키지 분리 + 이름 변경
  - [ ] `react-query/persistQueryClient-experimental` → `@tanstack/react-query-persist-client`
  - [ ] `createWebStoragePersistor` → `createSyncStoragePersister` (`@tanstack/query-sync-storage-persister`)
  - [ ] `createAsyncStoragePersistor` → `createAsyncStoragePersister` (`@tanstack/query-async-storage-persister`)
  - [ ] 인터페이스 `Persistor` → `Persister`
- [ ] 모든 import 경로 변경 완료 (테스트 파일·MSW 핸들러·스토리북 포함)
- [ ] 문자열 query key → 배열로 변환 (`'todos'` → `['todos']`) (codemod: `key-transformation.cjs`)
- [ ] `setLogger()` → `new QueryClient({ logger })` 변경 (v4) → v5에서 logger 옵션 제거 시 함께 정리

### A-1. v3 → v4 추가 변경 (codemod 미커버 / 사용처 점검)

- [ ] `status: 'idle'` 제거 → 비활성 쿼리는 `status: 'loading'` + `fetchStatus: 'idle'`로 분리
- [ ] `notifyOnChangeProps: 'tracked'` 제거 — 기본 동작으로 통합. opt-out 시 `'all'`
- [ ] `notifyOnChangePropsExclusion` 제거 (사용처 전부 제거)
- [ ] 필터 API 정리: `active/inactive` boolean → `type: 'active' | 'inactive' | 'all'`
- [ ] `invalidateQueries` 의 `refetchActive`/`refetchInactive` → `refetchType: 'active' | 'inactive' | 'all' | 'none'`
- [ ] `cancelRefetch` 기본값이 `true`로 변경 — 기존 동작 유지 필요 시 `cancelRefetch: false` 명시
- [ ] Promise `.cancel` 패턴 제거 → `queryFn`의 `signal` (AbortSignal) 사용
- [ ] `executeMutation`, `cancelMutations`, `query.setDefaultOptions`, `mutation.cancel` 제거 사용처 정리
- [ ] queryFn이 **`undefined` 반환**하면 실패로 처리됨 (v4부터). 조건부 return 패턴 제거 또는 `enabled`로 분기
- [ ] `onSuccess` 가 `setQueryData` 시 발화 안 함 (v4부터). `useEffect(() => fx(data), [data])`로 대체
- [ ] cache 이벤트 이름 단축 (`queryAdded` → `added` 등) — `queryCache.subscribe`/`mutationCache.subscribe` 사용처 점검
- [ ] 서버사이드 기본 `cacheTime: Infinity` 적용 — 직접 관리하던 코드는 영향 없음
- [ ] production console error 비활성화 — devtools나 로깅 의존 코드 점검

## B. API 시그니처 (v4 → v5 핵심 — codemod 처리)

- [ ] useQuery: `(key, fn, opts)` → `({ queryKey, queryFn, ...opts })`
- [ ] useMutation: `(fn, opts)` → `({ mutationFn, ...opts })`
- [ ] useInfiniteQuery: 동일 패턴 + `initialPageParam` 추가 (필수)
- [ ] useQueries: `[]` → `{ queries: [] }` (v4 변경)
- [ ] queryFn의 `pageParam` 기본값 제거 (`= 0` 삭제)
- [ ] useIsFetching: `(key, filters)` → `({ queryKey, ...filters })`
- [ ] useIsMutating: `(key, filters)` → `({ mutationKey, ...filters })`
- [ ] queryClient.fetchQuery/prefetchQuery/fetchInfiniteQuery/prefetchInfiniteQuery: 단일 객체 인자
- [ ] queryClient.setQueriesData/getQueriesData: `(filters, updater, options)` 객체 인자
- [ ] queryCache.find/findAll: `({ queryKey, ...filters })` 객체 인자
- [ ] **공식 codemod 실행 완료** (jscodeshift `remove-overloads.cjs`)

> ⚠️ codemod 한계: 첫 인자가 이미 객체이고 queryKey/mutationKey 있으면 변환 안 함. 동적 패턴은 콘솔에 미처리 메시지를 남김. 실행 후 prettier/eslint 후처리 필수.

## C. 이름 변경 (v4 → v5)

- [ ] `cacheTime` → `gcTime` (codemod 처리)
- [ ] `useErrorBoundary` → `throwOnError` (codemod 미처리, 수동 — useQuery/useInfiniteQuery/useMutation/QueryClient defaults 모두)
- [ ] `hashQueryKey` → `hashKey` (mutation key도 hashing함, predicate 사용처 영향)
- [ ] `Hydrate` → `HydrationBoundary` (사용처 + import 모두 변경)
- [ ] `status === 'loading'` → `status === 'pending'`
- [ ] `isLoading` → `isPending` (codemod 처리, useQuery)
- [ ] **useMutation `isLoading` → `isPending`** (codemod 미처리, 수동 필수 — v5에서 프로퍼티 완전 제거됨)
- [ ] **useQuery + `enabled` 조건부 쿼리의 소비자에서 `isLoading` → `isPending`** (아래 C-2 참조)
- [ ] 커스텀 훅이 `isPending`을 반환하도록 변경한 경우, 소비 컴포넌트도 `isPending`으로 업데이트
- [ ] `isInitialLoading` → `isLoading` (의미 동일, 이름만 변경)
- [ ] `isPreviousData` → `isPlaceholderData`
- [ ] `keepPreviousData: true` → `placeholderData: keepPreviousData`

### C-1. `...fn` 스프레드 함정 (⚠️ 무한 로딩 원인)

v3의 `useQuery(key, fn)` 또는 `useQuery(key, fn, opts)` 변환 시, `queryFn: fn`이 아닌 `...fn`으로 잘못 작성하면 queryFn이 누락됨.
async 함수를 스프레드하면 아무 프로퍼티도 추가되지 않으므로 쿼리가 실행되지 않음.
codemod와 수동 변환 모두에서 발생 가능.

```diff
- useQuery({ queryKey: ['todos'], ...fetchTodos })   // ❌ queryFn 누락
+ useQuery({ queryKey: ['todos'], queryFn: fetchTodos })  // ✅
```

스캔 방법:

```bash
# 2단계 스캔: useQuery 파일 필터링 후 함수 스프레드 검색
grep -rl "useQuery\|useInfiniteQuery" src/ --include="*.ts" --include="*.tsx" | \
  xargs grep -n "\.\.\.[a-zA-Z]" | \
  grep -v "axios\|instance\|response\|pageParam\|options\|config\|params\|dto\|Dto\|rest\|props"
# 에이전트가 결과를 읽고 useQuery 객체 내부의 스프레드만 선별
```

- [ ] 위 스캔 결과에서 useQuery 내부의 함수 스프레드 전체 확인 및 `queryFn:` 변환 완료

### C-2. `isLoading` + `enabled` 함정 (⚠️ 가장 흔한 런타임 버그)

v5에서 `isLoading` = `isPending && isFetching`으로 변경됨.
`enabled: false` 또는 `enabled: !!someVar`인 쿼리에서:

- v3: `isLoading = true` (데이터 없으므로)
- v5: `isLoading = false` (fetch 안 하므로 isFetching=false)

**결과**: 로딩 스피너가 안 뜨고 빈 화면/undefined 데이터가 렌더링됨.

스캔 방법:

```bash
grep -rl "enabled:" src/ --include="*.ts" --include="*.tsx" | \
  xargs grep -n "isLoading" | \
  grep -v "isPending\|useState\|useMutation"
# 에이전트가 각 파일을 열어서 isLoading이 enabled 조건부 useQuery에서 오는 것인지 확인 필수
```

- [ ] 위 스캔 결과 전체 확인 및 `isLoading` → `isPending` 변환 완료

### C-3. `isPending`을 커스텀 훅 내부 `useEffect` guard로 사용 시 무한 로딩

`isLoading → isPending` 교체 후, 커스텀 훅 내 `useEffect`에서 `if (isPending) return` 가드를 사용하고 있으면 무한 로딩 발생 가능.

**원인**: `enabled: false`이면 v5에서 `isPending = true` 고정 → useEffect 내부 로직 영원히 실행 안 됨.

**fix**:

1. `"new"`/기본값 초기화 케이스 → `useEffect` 밖 `useState` 초기값으로 이동
2. 소비 컴포넌트의 로딩 표시에는 `isLoading` 사용 (`= isPending && isFetching` → `enabled:false`이면 `false`)

스캔 방법:

```bash
# useEffect 내부에서 isPending을 guard로 사용하는 커스텀 훅 탐색
grep -rn "if (isPending) return" src/ --include="*.ts" --include="*.tsx"
```

- [ ] 위 스캔 결과에서 `enabled` 조건부 쿼리와 연결된 경우 초기화 로직 `useState`로 이동 확인

### C-4. `placeholderData: keepPreviousData` 동작 차이

- [ ] `keepPreviousData: true` 였을 때 보존되던 직전 쿼리의 **error 상태**가 v5에서는 항상 `success`로 표시됨 — error UI 분기 점검
- [ ] `dataUpdatedAt`이 placeholderData 표시 중에는 `0`으로 초기화됨 — 갱신 시각 추적 코드는 `useEffect`로 직접 관리

## D. 콜백 제거 (v4 → v5)

- [ ] useQuery `onSuccess`/`onError`/`onSettled` 제거 (Phase 3.5 콜백 감사 워커로 분류)
- [ ] useInfiniteQuery `onSuccess`/`onError`/`onSettled` 제거
- [ ] useMutation 콜백은 유지 확인 (v5에서도 유효)
- [ ] 데이터 변환용 onSuccess → `select` 옵션 대체 검토
- [ ] 토스트/사이드이펙트용 onSuccess → 컴포넌트 `useEffect` 또는 `QueryCache({ onError, onSuccess })` 전역 핸들러로 이동
- [ ] **useQueries 개별 옵션의 onSuccess/onError** — TS가 허용하지만 v5 런타임에서 무시됨. `queryOptions()` 사용으로 TS 탐지 가능하게 전환

## E. 시그니처/옵션 변경

- [ ] `logger` 옵션 제거 (v5)
- [ ] `refetchPage` → `maxPages`
- [ ] custom `context` prop → custom `queryClient` 직접 전달
- [ ] `contextSharing` prop 제거 → 별도 `queryClient` 인스턴스
- [ ] `queryClient.invalidateQueries(key)` → `({ queryKey: key })`
- [ ] `queryClient.getQueryState(key, filters)` → `(key)` 필터 제거
- [ ] `queryClient.getQueryData(key, filters)` → `(key)` 필터 제거
- [ ] **`queryResult.remove()` 제거** → `queryClient.removeQueries({ queryKey })` 사용
- [ ] **`isDataEqual` 옵션 제거** → `structuralSharing` 함수로 대체 (`replaceEqualDeep` 활용)
- [ ] **`refetchInterval` 콜백 시그니처** — `(data, query) => …` → `(query) => …` (data는 `query.state.data`로 접근)
- [ ] Error 타입 기본값 변경 (`unknown` → `Error`) — `instanceof Error` 검사 추가/제거 결정. 비-Error 던지면 generic 명시 또는 `Register` 모듈 augmentation
- [ ] **`useIsFetching`/`useIsMutating` 필터 인자 변경** — 객체 형식으로 전환
- [ ] `unstable_batchedUpdates` 자동 설정 제거 — React 18에서는 영향 없음. solid 등 다른 환경은 `notifyManager.setBatchNotifyFunction` 직접 등록
- [ ] `navigator.onLine` 의존 제거 — 오프라인 SW 앱에서 false-positive 가능성 검토
- [ ] Window focus 이벤트 처리 — `focus` 리스너 의존 제거 (`visibilitychange`만 사용)
- [ ] 서버사이드 `retry` 기본값이 **3 → 0** 으로 변경 — 의도적으로 retry 필요한 경우 명시

### E-1. useInfiniteQuery 추가 변경사항

- [ ] **`initialPageParam` 필수**: 누락 시 TS 에러
- [ ] **`getNextPageParam` 필수** (v5 — v4에서는 옵션이었음)
- [ ] **`getNextPageParam` 반환값**: `undefined` 반환은 더 이상 "다음 페이지 없음"이 아님. `null` 반환 필수. `undefined` 반환 시 무한 fetch 발생 가능 (사일런트 버그)
- [ ] **`fetchNextPage(pageParam)` manual 인자 제거** — `getNextPageParam` 결과만 사용
- [ ] **`data` 구조 확인**: v5에서 `data`는 항상 `{ pages, pageParams }` 구조. v4에서 `data` 직접 접근하던 코드 확인

스캔 방법:

```bash
# getNextPageParam에서 undefined를 반환하는 곳 (null이 아닌)
grep -rl "getNextPageParam" src/ --include="*.ts" --include="*.tsx" | \
  xargs grep -n "return undefined\|return$" | grep -v "return null"

# useInfiniteQuery data 직접 접근 (pages 없이)
grep -rl "useInfiniteQuery" src/ --include="*.ts" --include="*.tsx" | \
  xargs grep -n "\.data\b" | grep -v "\.data\.pages\|\.data?"

# fetchNextPage에 인자를 넘기는 패턴
grep -rn "fetchNextPage(" src/ --include="*.ts" --include="*.tsx" | grep -v "fetchNextPage()"
```

### E-2. SSR / Hydration 변경사항

- [ ] `Hydrate` → `HydrationBoundary` (이름 변경)
- [ ] `<HydrationBoundary>`는 **queries만 hydrate** (mutations 제외) — mutation 복원이 필요하면 저수준 `hydrate()` 또는 `persistQueryClient` 사용
- [ ] hydrate 타이밍이 **render → effect**로 이동 — Server Component 전환 시점에서 캐시가 즉시 반영되지 않음 점검
- [ ] **`dehydrate` 옵션의 boolean 제거** — `dehydrateMutations`/`dehydrateQueries` 삭제, `shouldDehydrateMutation`/`shouldDehydrateQuery` 함수만
- [ ] SSR 에러 쿼리를 클라이언트로 전달하지 않으려면 `shouldDehydrateQuery: (q) => q.state.status === 'success'` 명시

### E-3. `status === 'loading'` 문자열 비교 (사일런트 버그)

codemod가 `isLoading` 플래그는 변환하지만, 문자열 직접 비교는 놓칠 수 있음.

```bash
grep -rn "status.*===.*['\"]loading['\"]" src/ --include="*.ts" --include="*.tsx"
# 결과가 있으면 'loading' → 'pending' 으로 변경
```

- [ ] 위 스캔 결과 0건 확인

### E-4. `setQueryDefaults` merge 동작 변경

- [ ] v5에서 `setQueryDefaults` 호출 결과는 **모든 매칭 등록을 merge** (v4: 첫 매치만 사용)
- [ ] **일반 → 구체** 순으로 등록 순서 정리 (예: `['todo']` 먼저, `['todo', 'detail']` 나중)
- [ ] 같은 prefix에 여러 default를 등록한 코드가 있으면 의도치 않은 merge 발생 여부 검토

### E-5. queryFn이 undefined를 반환하면 안 됨 (⚠️ 런타임 에러)

v3은 허용했고 v4부터 실패로 처리되며, v5에서는 즉시 에러 발생. 조건부 return 패턴 점검:

```bash
# queryFn 내 조건부 return + enabled 미설정
grep -rn "queryFn" src/ --include="*.ts" --include="*.tsx" -A 8 | \
  grep -E "if \(.*\) return$|if \(.*\) \{\s*$"
```

- [ ] 위 스캔 결과 검토 → `enabled` 사용 또는 빈 배열/`null` 반환으로 정리

## F. 신기능 도입 (선택)

- [ ] `queryOptions()` 헬퍼 도입 검토 (`useQueries` 콜백 잘못 사용 TS 탐지 + 타입 추론 일관)
- [ ] `infiniteQueryOptions()` 헬퍼 도입 검토
- [ ] `useSuspenseQuery` / `useSuspenseInfiniteQuery` / `useSuspenseQueries` 검토 (Suspense + 정의된 data 타입)
- [ ] `maxPages`로 infinite query 메모리 최적화
- [ ] Multi-page prefetch (`prefetchInfiniteQuery({ ..., pages })`) 적용 검토
- [ ] optimistic update 신규 패턴 (`isPending` + `variables` 직접 사용) 검토
- [ ] `useQueries({ combine })` 결과 합성 검토 (반복 selector 제거)
- [ ] `useMutationState` 도입 검토 (전역 mutation 상태 / variables 노출)
- [ ] `useQueryErrorResetBoundary` + `react-error-boundary` 조합 검토
- [ ] `experimental_createPersister`로 쿼리별 fine-grained 캐시 영속화 검토
- [ ] `meta` 옵션으로 쿼리/뮤테이션 메타데이터 표준화 (전역 onError에서 라우팅 등)

## G. 검증

- [ ] `npx tsc --noEmit` 에러 0개
- [ ] `@tanstack/eslint-plugin-query` 경고 0개 (`prefer-query-object-syntax` 규칙은 v5에서 제거되어 룰 셋에 없는 게 정상)
- [ ] codemod 실행 후 prettier/eslint 후처리 통과
- [ ] 콘솔에 codemod 미처리 메시지 0건 (있다면 수동 변환 후 재실행)
- [ ] 런타임: 주요 페이지 로딩 확인
- [ ] 런타임: mutation 동작 확인 (성공/에러 토스트, optimistic update)
- [ ] 런타임: infinite scroll 확인 (마지막 페이지에서 `hasNextPage: false`, 무한 fetch 없음)
- [ ] 런타임: SSR/hydration 시 mutation 캐시 의존 코드 영향 확인
- [ ] 런타임: 윈도우 focus/blur 시 refetch 동작 (visibilitychange만 트리거)
- [ ] 런타임: 오프라인/온라인 전환 시 mutations resume 동작 확인
- [ ] 콘솔에 `Query data cannot be undefined` 메시지 0건
- [ ] 전체 체크리스트 완료
