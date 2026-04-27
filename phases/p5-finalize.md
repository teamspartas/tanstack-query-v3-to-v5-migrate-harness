# Phase 5: QueryClient·SSR·검증·커밋

이 페이즈의 범위:

1. **QueryClient 설정** — 전역 에러 핸들러, 로거 제거, defaults 정리, `setQueryDefaults` 순서
2. **SSR/Hydration 변환** — `Hydrate` → `HydrationBoundary`, `dehydrate` 함수 옵션
3. **컨텍스트/배칭** — `context`/`contextSharing` 제거, `notifyManager` 등록(필요 시)
4. **Error 타입 정리** — `unknown` → `Error` 변경에 따른 가드/제네릭 영향
5. **선택 도입 후보 리포트** — `OPTIONAL_ADOPTIONS.md` 작성 (놓치지 않도록)
6. **사일런트 버그 스캔 + 정적 검증 + 런타임 확인**
7. **커밋 분리**

> SSR 진입점이 많은 프로젝트(Next.js app router/RSC)는 §3 의 변경량이 크다. 별도 PR 로 빼는 것도 합리적이지만 같은 마이그레이션 안에서 처리할 때는 이 페이즈 안에서 끝낸다.

## QueryClient 설정 업데이트

`QueryClient`를 생성하는 파일을 찾아 아래를 반영한다.

### 1. 전역 에러 핸들링 — `QueryCache` / `MutationCache`

useQuery 의 `onError`, useMutation 의 `onError` 중 **공용 처리(토스트, Sentry, 로그인 만료 감지)** 는 각 cache 의 전역 콜백으로 이동한다. `defaultOptions` 와 달리 개별 훅이 덮어쓸 수 없어 항상 실행됨.

```tsx
import { QueryClient, QueryCache, MutationCache } from '@tanstack/react-query'

const queryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error, query) => {
      // 제거된 useQuery onError 중 공용 로직
    },
  }),
  mutationCache: new MutationCache({
    onError: (error, _variables, _context, mutation) => {
      // 제거된 useMutation onError 중 공용 로직
    },
  }),
  defaultOptions: {
    queries: { gcTime: 5 * 60 * 1000 },
  },
})
```

### 2. `setLogger` / `logger` 옵션 완전 제거 (v5)

v5 는 `setLogger` 와 `QueryClient` 의 `logger` 옵션을 **모두 제거**한다 (v4 까지는 옵션 형태로 유지). 잔존 코드는 삭제하거나 `QueryCache({ onError })` 같은 전역 핸들러로 옮긴다.

```bash
grep -rn "setLogger\|logger:" src/ --include="*.ts" --include="*.tsx" | \
  grep -i "queryclient\|logger" | grep -v node_modules
```

### 3. `Hydrate` → `HydrationBoundary` + dehydrate 함수화

SSR/RSC 진입점이 있다면 다음을 일괄 변경한다.

```diff
- import { Hydrate, dehydrate } from '@tanstack/react-query'
+ import { HydrationBoundary, dehydrate } from '@tanstack/react-query'

- <Hydrate state={dehydratedState}>
+ <HydrationBoundary state={dehydratedState}>
    <App />
- </Hydrate>
+ </HydrationBoundary>

  dehydrate(queryClient, {
-   dehydrateMutations: false,
-   dehydrateQueries: true,
+   shouldDehydrateQuery: (q) => q.state.status === 'success',
+   shouldDehydrateMutation: () => false,
  })
```

> ⚠️ `HydrationBoundary` 는 **queries 만 hydrate** 한다 (mutations 제외). mutations 도 복원해야 하면 저수준 `hydrate(queryClient, dehydratedState)` 또는 `persistQueryClient` 를 사용. 하이드레이트 타이밍이 render → effect 로 이동했으므로 SSR 직후 캐시에 즉시 의존하던 코드는 점검 필요.

스캔:

```bash
grep -rn "from ['\"]@tanstack/react-query['\"]" src/ --include="*.ts" --include="*.tsx" | grep "Hydrate"
grep -rn "dehydrateMutations\|dehydrateQueries" src/ --include="*.ts" --include="*.tsx"
```

### 4. 커스텀 `context` / `contextSharing` 제거

v5 에서 `<QueryClientProvider context={…}>` / `<QueryClientProvider contextSharing>` 가 제거됐다. 별도 캐시가 필요한 곳에서는 `queryClient` 인스턴스를 훅 두 번째 인자로 직접 전달한다.

```diff
- useQuery({ queryKey, queryFn, context: customContext })
+ useQuery({ queryKey, queryFn }, customQueryClient)

- <QueryClientProvider client={qc} context={customContext}>
+ <QueryClientProvider client={qc}>
```

스캔:

```bash
grep -rn "context:.*Context\|contextSharing" src/ --include="*.ts" --include="*.tsx"
```

### 5. `setQueryDefaults` 등록 순서 정리

v5 는 매칭되는 모든 default 를 **merge** 하므로 등록 순서가 결과를 바꾼다 (v4 는 첫 매치만 사용). **일반 → 구체** 순으로 정렬한다.

```diff
- queryClient.setQueryDefaults(['todo', 'detail'], { retry: true,  staleTime: 10_000 })
- queryClient.setQueryDefaults(['todo'],          { retry: false, staleTime: 60_000 })
+ queryClient.setQueryDefaults(['todo'],          { retry: false, staleTime: 60_000 })
+ queryClient.setQueryDefaults(['todo', 'detail'], { retry: true,  staleTime: 10_000 })
```

스캔:

```bash
grep -rn "setQueryDefaults\|setMutationDefaults" src/ --include="*.ts" --include="*.tsx"
```

### 6. 서버사이드 `retry` 기본값 변경

v5 에서 서버 환경 `retry` 기본값이 **3 → 0**. SSR/RSC 환경에서 retry 가 의도라면 명시한다.

```tsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: { retry: typeof window === 'undefined' ? 2 : 3 },
  },
})
```

### 7. `notifyManager` 배치 함수 등록 (React 외 환경)

v5 에서 `unstable_batchedUpdates` 자동 설정이 제거됐다 (React 18 에서는 noop). React 환경이면 추가 작업 없음. solid-js / preact 등 다른 환경이면 직접 등록.

```ts
import { notifyManager } from '@tanstack/react-query'
import { batch } from 'solid-js'
notifyManager.setBatchNotifyFunction(batch)
```

### 8. Error 타입 정리 (`unknown` → `Error`)

v5 에서 query/mutation 의 기본 error 타입이 `unknown` → `Error` 로 바뀐다. 이 변경 때문에 깨지는 케이스가 두 가지 있다.

**케이스 1 — 기존에 `instanceof Error` / `typeof error === 'string'` 같은 가드가 있던 코드**:

```diff
  const { error } = useQuery({ queryKey, queryFn })
- if (error && error instanceof Error) toast(error.message)
+ if (error) toast(error.message)   // 타입이 Error 라 직접 접근 OK
```

**케이스 2 — 비-Error 를 throw 하는 queryFn (string, custom 객체)**:

```diff
- // v5 기본 Error 타입과 충돌
+ // generic 으로 명시
+ useQuery<Todo[], string>({ queryKey, queryFn: async () => { throw 'boom' } })
```

또는 전역 에러 타입을 고정해야 할 때 (e.g., axios 사용처):

```ts
// types/react-query.d.ts
import '@tanstack/react-query'
declare module '@tanstack/react-query' {
  interface Register {
    defaultError: AxiosError
  }
}
```

스캔:

```bash
# error 변수에 대한 instanceof Error / typeof === 'string' 가드
grep -rnE "instanceof Error|typeof[[:space:]].*===[[:space:]]['\"]string['\"]" src/ \
  --include="*.ts" --include="*.tsx" | grep -i "error\|err"

# queryFn 에서 Error 가 아닌 값을 throw 하는 패턴
grep -rnE "throw [^new ]" src/ --include="*.ts" --include="*.tsx" | grep -v "node_modules"
```

> 실무적으로 대부분은 `tsc --noEmit` 단계에서 잡힌다. 다만 generic 명시 누락은 런타임 의도와 다른 결과로 이어질 수 있어 명시적으로 한 번 훑는다.

### 9. 선택 도입 후보 리포트 (`OPTIONAL_ADOPTIONS.md`)

각 워커가 변환은 안 하고 후보로만 리포트한 항목들(예: `queryOptions` 헬퍼 도입, `useQueries({ combine })`, `useMutationState`, multi-page prefetch, optimistic UI variables 패턴)은 PR 머지 후 잊히기 쉽다. **프로젝트 루트의 `OPTIONAL_ADOPTIONS.md`** 로 모아 별도 작업으로 추적한다.

```markdown
# v5 마이그레이션 — 선택 도입 후보

> 본 PR 은 동작 호환성만 보장. 아래 항목은 후속 PR 에서 도메인 영향을 보며 결정.

## queryOptions 헬퍼 도입
- src/queries/eventItems.ts — useQueries 콜백 무시 패턴 검출, queryOptions() 로 TS 가 잡아주도록 전환 권장
- src/queries/feedQuery.ts — 다른 곳에서 같은 queryKey 재사용 — 헬퍼화 시 가독성 ↑

## useQueries combine
- src/components/Dashboard.tsx — results.map(...) + some(isPending) 합성을 combine 으로 묶기

## useMutationState (전역 mutation 상태)
- src/components/GlobalSpinner.tsx — pending mutation count UI — useMutationState 로 단순화

## multi-page prefetch (`pages: N`)
- src/pages/Feed.tsx:24 — 진입 시 3페이지 prefetch 도입 검토

## Optimistic UI (variables)
- src/components/TodoForm.tsx — invalidate 만 쓰는 단순 케이스 — 캐시 직접 조작 없이 variables 패턴
```

각 워커의 완료 리포트에서 "후보 (선택 도입)" 섹션을 모아 만든다. 비어 있으면 파일 자체를 만들지 않는다.

### 10. (선택) Suspense 채택 시 `throwOnError`

기존 ErrorBoundary 가 없어서 쿼리 에러가 컴포넌트 내부 `isError` 분기로만 처리되고 있었다면, v5 로 올리는 김에 `throwOnError: true` + `ErrorBoundary` + `Suspense` 로 전환을 검토한다. `useSuspenseQuery` / `useSuspenseInfiniteQuery` / `useSuspenseQueries` 선택도 동일 축. (도입하면 §9 의 `OPTIONAL_ADOPTIONS.md` 에 기록)

## 정적 검증

```bash
npx tsc --noEmit
```

에러가 있으면 하나씩 수정합니다. 주요 원인: `initialPageParam` 누락, useMutation `isPending` 미변환.

## 사일런트 버그 스캔 (잔존 0건 확인)

1건이라도 발견되면 Phase 3으로 돌아가 처리합니다.

```bash
# queryFn 함수 스프레드 잔존
grep -rl "useQuery\|useInfiniteQuery" src/ --include="*.ts" --include="*.tsx" | \
  xargs grep -n "\.\.\.[a-zA-Z]" | \
  grep -v "axios\|instance\|response\|pageParam\|options\|config\|params\|dto\|Dto\|rest\|props"

# enabled + isLoading 잔존
grep -rl "enabled:" src/ --include="*.ts" --include="*.tsx" | \
  xargs grep -n "isLoading" | \
  grep -v "isPending\|useState\|useMutation"

# queryFn undefined 반환 잔존
grep -rl "useQuery\|useQueries" src/ --include="*.ts" --include="*.tsx" | \
  xargs grep -l "queryFn" | \
  xargs grep -n "if (" | grep -v "enabled"

# v5 이름 변경 잔존 (codemod 미커버)
grep -rn "useErrorBoundary\|isDataEqual\|hashQueryKey\|cacheTime:\|isPreviousData\|isInitialLoading\|keepPreviousData:" \
  src/ --include="*.ts" --include="*.tsx" | grep -v node_modules

# Hydrate / dehydrate boolean 옵션 잔존
grep -rn "from ['\"]@tanstack/react-query['\"]" src/ --include="*.ts" --include="*.tsx" | grep "\bHydrate\b"
grep -rn "dehydrateMutations\|dehydrateQueries" src/ --include="*.ts" --include="*.tsx"

# refetchInterval 옛 시그니처
grep -rnE "refetchInterval:.*\(data" src/ --include="*.ts" --include="*.tsx"

# query.remove() / refetchPage 잔존
grep -rn "\.remove()" src/ --include="*.ts" --include="*.tsx" | grep -i "query"
grep -rn "refetchPage" src/ --include="*.ts" --include="*.tsx"

# fetchNextPage manual 인자
grep -rnE "fetchNextPage\(\{|fetchPreviousPage\(\{" src/ --include="*.ts" --include="*.tsx"

# getNextPageParam 누락 / undefined 반환
grep -rl "useInfiniteQuery" src/ --include="*.ts" --include="*.tsx" | while read f; do
  grep -L "getNextPageParam" "$f"  # 누락 파일
done
grep -rl "getNextPageParam" src/ --include="*.ts" --include="*.tsx" | \
  xargs grep -nE "return undefined|: undefined" | grep -v "return null"

# status === 'loading' 문자열 비교
grep -rnE "status[[:space:]]*===[[:space:]]*['\"]loading['\"]" src/ --include="*.ts" --include="*.tsx"

# custom context / contextSharing 잔존
grep -rn "context:.*Context\|contextSharing" src/ --include="*.ts" --include="*.tsx"

# 레거시 import 경로 잔존
grep -rn "from ['\"]react-query" src/ --include="*.ts" --include="*.tsx"
grep -rn "react-query/hydration\|persistQueryClient-experimental\|createWebStoragePersistor\|createAsyncStoragePersistor" \
  src/ --include="*.ts" --include="*.tsx"
```

## 런타임 콘솔 확인 (선택)

`pnpm dev` 후 주요 페이지 접속, 콘솔 확인:

| 에러 메시지 | 원인 |
|-------------|------|
| `No queryFn` | queryFn 누락 (`...fn` 스프레드 함정) |
| `Query data cannot be undefined` | queryFn undefined 반환 |
| `Missing data` (infinite query 페이지 끝없이 호출) | `getNextPageParam` 이 `undefined` 반환 — `null` 로 |
| `initialPageParam` TS 에러 | useInfiniteQuery 누락 |
| 빈 화면 (스피너 안 뜸) | enabled 조건부 + isLoading 사용 — `isPending` 으로 |
| placeholder 중 갱신 시각이 1970-01-01 | `dataUpdatedAt: 0` — useEffect 로 별도 추적 |
| SSR 직후 캐시 비어있음 | HydrationBoundary 의 effect 타이밍 변경 — render 에서 캐시 즉시 사용 금지 |

추가 동작 확인:

- 윈도우 focus/blur 전환 시 refetch 트리거 (이제 `visibilitychange` 만 사용)
- 오프라인 → 온라인 전환 시 `resumePausedMutations` 동작
- ErrorBoundary 가 `throwOnError: true` 로 설정된 경우 정상 캐치 여부

## 커밋 분리

```bash
git diff HEAD --name-only
```

| 묶음 기준 | 커밋 메시지 예시 |
|-----------|----------------|
| 패키지 버전 | `chore: upgrade @tanstack/react-query to v5` |
| codemod 자동 변환 | `refactor: apply tanstack-query v5 codemod` |
| 콜백 제거 | `refactor: remove deprecated useQuery callbacks` |
| 타입·API 변경 | `refactor: fix tanstack-query v5 type breaking changes` |
| QueryClient 설정 | `feat: migrate QueryClient config to v5` |

커밋 후 `~/.claude/skills/tanstack-migration-to-v5/checklist.md` 기준으로
프로젝트 루트의 `TANSTACK_V5_MIGRATION.md`를 업데이트합니다.
