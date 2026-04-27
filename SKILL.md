---
name: tanstack-migration-to-v5
description: react-query (v3/v4) → TanStack Query v5 마이그레이션 전용 스킬. "tanstack v5 올려줘", "react-query 업그레이드", "@tanstack/react-query 최신화", "v5 마이그레이션", "cacheTime/onSuccess/onError 제거", "isLoading → isPending", "keepPreviousData → placeholderData", "queryFn undefined 에러", "initialPageParam 누락" 같은 요청이 나오면 반드시 이 스킬을 사용. codemod 자동 변환 + 4개 워커 병렬 수동 변환 + 콜백 감사 리포트를 Phase 1→5로 처리한다. package.json에 react-query 또는 @tanstack/react-query v4가 발견되고 업그레이드 의도가 보이면 선제적으로 사용. 사용법: /tanstack-migration-to-v5 <diagnose|migrate|help>
user-invocable: true
argument-hint: <diagnose|migrate|help>
---

# tanstack-migration-to-v5

## 인자 라우팅

`$ARGUMENTS`의 첫 번째 단어를 기준으로 분기한다.

| 인자 | 동작 |
|------|------|
| `diagnose` | 현재 코드베이스 현황 분석 (코드 수정 없음) |
| `migrate` | v5 마이그레이션 실행 (Phase 1→5 순차) |
| `help` 또는 인자 없음 | 사용법 출력 |

---

## help / 인자 없음

아래 내용을 그대로 출력한다:

```
tanstack-migration-to-v5 사용법
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

/tanstack-migration-to-v5 diagnose
  react-query 사용 현황을 분석하여 리포트를 출력한다.
  영향 파일 수, 패턴별 변경 항목, 복잡도를 진단한다.
  코드를 수정하지 않는다.

/tanstack-migration-to-v5 migrate
  v5 마이그레이션을 Phase 1→5 순서로 실행한다.
  Phase 1: 브랜치·패키지 설정
  Phase 2: Codemod 실행
  Phase 3: 수동 변환 (병렬)
  Phase 4: 콜백 감사 리포트
  Phase 5: QueryClient·검증·커밋

/tanstack-migration-to-v5 help
  이 도움말을 출력한다.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## diagnose

코드를 수정하지 않고 현황만 리포트한다. 아래 절차를 순서대로 실행한다.

### 1. 전제 체크 (먼저)

- `package.json` → `react` 버전 확인. v5는 **React 18+** 요구. 미만이면 마이그레이션 중단하고 사용자에게 알림.
- `package.json` / `pnpm-workspace.yaml` / `turbo.json` → **monorepo workspace** 여부 감지. workspace면 어느 패키지에서 react-query를 쓰는지 전부 열거.
- 공유 라이브러리 패키지(`name`이 다른 앱에서 import 되는 경우)면 `peerDependencies` 이동이 필요함을 리포트에 명시.

### 2. 버전·패턴 집계

1. `package.json`에서 `react-query` / `@tanstack/react-query` 버전 확인.
2. **탐지 소스는 grep + tsc 조합** (단순 grep 오탐 방지):
   - 먼저 `from ['"]react-query['"]` 또는 `from ['"]@tanstack/react-query['"]` 이 있는 파일만 후보로 추린다.
   - 후보 파일 대상으로 아래 패턴 집계:
     - **레거시 import / 패키지 분리**
       - `from 'react-query'` (메인)
       - `react-query/hydration` (v4부터 메인 패키지로 이동)
       - `react-query/persistQueryClient-experimental`, `createWebStoragePersistor`, `createAsyncStoragePersistor` (persist 패키지 분리·이름 변경)
       - `Persistor` (인터페이스 → `Persister`)
     - **위치 인자 시그니처** (codemod 대상)
       - `useQuery(`, `useMutation(`, `useInfiniteQuery(`, `useQueries(`, `useIsFetching(`, `useIsMutating(` (단 각각 `({` 제외)
       - `queryClient.invalidateQueries(`, `queryClient.removeQueries(`, `queryClient.fetchQuery(`, `queryClient.prefetchQuery(` 등 위치 인자
       - `queryCache.find(`, `queryCache.findAll(` 위치 인자
     - **이름 변경 (v4→v5, codemod 미커버 다수)**
       - `cacheTime`, `useErrorBoundary`, `isDataEqual`, `hashQueryKey`, `keepPreviousData`, `isPreviousData`, `isInitialLoading`
       - `\bHydrate\b` (HydrationBoundary 변환 후보)
       - `dehydrateMutations`, `dehydrateQueries` (boolean 옵션)
       - `refetchPage` (→ maxPages)
     - **상태 플래그 / 콜백**
       - `isLoading`, `onSuccess:`, `onError:`, `onSettled:`
       - `status.*===.*['"]loading['"]` (문자열 비교)
       - `\.remove\(\)` (useQuery 결과 — `query.remove()` 후보)
     - **시그니처 변경**
       - `refetchInterval:.*\(data` (옛 `(data, query)` 시그니처)
       - `setLogger\|logger:.*` (QueryClient 로거 — v5 완전 제거)
       - `context:.*Context|contextSharing` (커스텀 context — v5 제거)
       - `setQueryDefaults` (merge 순서 영향)
     - **infinite query**
       - `pageParam\s*=` (queryFn 기본값)
       - `getNextPageParam` (필수화 + null 반환 점검)
       - `fetchNextPage\(\{|fetchPreviousPage\(\{` (manual pageParam 인자 — v5 제거)
   - 이미 `@tanstack/react-query` v5 후보가 일부 설치된 혼합 상태라면 **`npx tsc --noEmit` 의 실제 타입 에러**를 사실 기반 수치로 삼아 사용한다 (`isLoading.*UseMutationResult`, `initialPageParam`, `useErrorBoundary`, `cacheTime` 등).
3. 테스트/모킹 범위도 별도 집계: `__tests__/`, `*.test.ts(x)`, `msw/handlers/` 내 useQuery 패턴 수.
4. SSR/RSC 진입점 별도 집계: `Hydrate` 사용처, `dehydrate` 호출 옵션 형태.

### 3. 출력 형식

```
## TanStack Query 마이그레이션 진단 결과

📦 현재 버전: react-query vX / @tanstack/react-query vX
⚛️ React: vX  (18 미만이면 🚨 마이그레이션 불가)
🟦 TypeScript: vX (4.7 미만이면 🚨 v5 진행 전 업그레이드 필요)
📁 영향 파일: N개 (테스트 M개, SSR 진입점 K개 별도)
🧩 Monorepo workspace: [yes/no] — 영향 패키지: [...]
🔗 공유 라이브러리: [yes/no] — peerDependencies 이동 필요
🛰️ persist/hydration 사용: [yes/no] — 패키지 분리 필요 여부

### 변경 필요 항목
| 항목 | 수량 | 방법 |
|------|------|------|
| import 경로 변경 (`react-query`→`@tanstack/react-query`) | N | 자동(codemod) |
| persist/hydration 패키지 분리·이름 변경 | N | 수동(낮음) |
| 문자열 queryKey → 배열 | N | 자동(codemod) |
| 위치 인자 시그니처 (모든 hook + queryClient/queryCache 메서드) | N | 자동(codemod) |
| `cacheTime`→`gcTime` | N | 자동(codemod rename-properties) |
| `keepPreviousData`→`placeholderData` | N | 자동(codemod) + 수동 검증(status/dataUpdatedAt 동작 차이) |
| `isLoading`→`isPending` (useQuery) | N | 자동(codemod) |
| `isLoading`→`isPending` (useMutation) | N | 수동(낮음, 단 codemod 미커버) |
| `useErrorBoundary`→`throwOnError` | N | 수동(낮음) |
| `hashQueryKey`→`hashKey` | N | 수동(낮음) |
| `isDataEqual`→`structuralSharing` | N | 수동(중간) |
| `query.remove()`→`queryClient.removeQueries` | N | 수동(낮음) |
| `refetchPage`→`maxPages` (+ `getPreviousPageParam` 보강) | N | 수동(중간) |
| `refetchInterval` 콜백 시그니처 `(data, query)`→`(query)` | N | 수동(낮음) |
| useQuery `onSuccess`/`onError`/`onSettled` 제거 + 분류 감사 | N | 수동(높음) |
| useInfiniteQuery `initialPageParam` 추가 / `getNextPageParam` 필수·null | N | 수동(중간) |
| useInfiniteQuery `fetchNextPage(pageParam)` manual 인자 제거 | N | 수동(낮음) |
| `Hydrate`→`HydrationBoundary` + `dehydrate` 옵션 함수화 | N | 수동(중간) |
| `context`/`contextSharing` 제거 → `queryClient` 직접 전달 | N | 수동(중간) |
| `setQueryDefaults` 등록 순서(일반→구체) | N | 수동(낮음) |
| `setLogger`/`logger` 옵션 제거 | N | 수동(낮음) |
| `status === 'loading'`→`'pending'` 문자열 비교 | N | 수동(낮음) |
| 서버 `retry` 기본값 변경 명시(SSR 영향 시) | N | 수동(낮음) |
| Error 타입 `unknown`→`Error` 영향 (instanceof, generic) | N | 수동(낮음) |

⚡ 복잡도: [낮음/보통/높음]   (예: 콜백 N≥30 이거나 SSR 진입점 다수면 '높음')
```

---

## migrate

Phase를 순서대로 읽고 실행한다. 한 번에 하나의 Phase만 처리하고, 완료 확인 후 다음으로 넘어간다.

| Phase | 파일 |
|-------|------|
| 1 | `$HOME/.claude/skills/tanstack-migration-to-v5/phases/p1-setup.md` |
| 2 | `$HOME/.claude/skills/tanstack-migration-to-v5/phases/p2-codemod.md` |
| 3 | `$HOME/.claude/skills/tanstack-migration-to-v5/phases/p3-parallel.md` |
| 4 | `$HOME/.claude/skills/tanstack-migration-to-v5/phases/p4-audit.md` |
| 5 | `$HOME/.claude/skills/tanstack-migration-to-v5/phases/p5-finalize.md` |

각 파일을 Read로 읽고 지시에 따라 실행한다.
