# Phase 2: Codemod 실행

> `@tanstack/react-query-codemods`는 npm에 없습니다. 설치된 패키지 내부 codemod를 직접 실행합니다.
> 출처: [공식 v5 codemod 섹션](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5#codemod)

## codemod 동작/한계 (공식 문서 기준)

- 변환은 **best-effort**입니다. 결과는 반드시 사람이 검토합니다.
- 첫 인자가 이미 객체이고 `queryKey`/`mutationKey` 프로퍼티가 있으면 건드리지 않습니다 (이미 변환된 코드).
- 첫 인자가 array 또는 array를 가리키는 identifier일 때 객체로 감쌉니다. 동적 패턴(spread/conditional 등)은 처리 불가 → **콘솔에 파일명·라인번호로 미처리 메시지를 남깁니다**. 해당 위치는 수동 변환 필요.
- 변환 결과는 포맷이 깨질 수 있으므로 **prettier/eslint 후처리 필수**.
- TypeScript 파일에 `--parser=tsx` 누락 시 변환이 적용되지 않습니다 (반드시 명시).

## Step 0. Codemod 경로 검증 (필수)

패키지 빌드 구조가 버전/번들러에 따라 다르다. 경로를 먼저 검증한다:

```bash
CODEMOD_DIR=./node_modules/@tanstack/react-query/build/codemods/src

# 1순위: 설치된 패키지 내부
if [ ! -d "$CODEMOD_DIR" ]; then
  # 2순위: pnpm hoist 경로
  CODEMOD_DIR=./node_modules/.pnpm/@tanstack+react-query@*/node_modules/@tanstack/react-query/build/codemods/src
  CODEMOD_DIR=$(ls -d $CODEMOD_DIR 2>/dev/null | head -1)
fi

# 존재 확인
if [ -z "$CODEMOD_DIR" ] || [ ! -d "$CODEMOD_DIR" ]; then
  echo "⚠️ codemods 경로를 찾지 못함. fallback 으로 진행:"
  echo "  1) 임시 디렉터리에 tanstack/query 저장소 clone"
  echo "     git clone --depth 1 https://github.com/TanStack/query /tmp/tanstack-query"
  echo "     CODEMOD_DIR=/tmp/tanstack-query/packages/react-query/build/codemods/src"
  echo "  2) 그래도 없으면 Phase 3 수동 변환만 수행 (codemod 스킵)"
  exit 1
fi

# 실제 존재하는 transform 파일 목록 확인 (다음 스텝의 각 transform 존재 여부 교차검증)
ls "$CODEMOD_DIR"/v4/*.cjs "$CODEMOD_DIR"/v5/**/*.cjs 2>/dev/null
```

각 transform 실행 시 `[ -f <path> ] && npx jscodeshift ... --transform <path>` 로 감싸서 누락된 transform은 스킵하고 리포트한다.

## Step 0-2. Transform 별 커버리지

각 transform 이 정확히 무엇을 처리/미처리 하는지 미리 파악하면 Phase 3 수동 변환 범위가 명확해진다. **codemod 가 처리하는 것**과 **수동으로 남는 것**을 구분해서 본다.

| Transform | 단계 | 처리하는 것 | 처리하지 않는 것 (Phase 3 수동) |
|-----------|------|-------------|--------------------------------|
| `v4/replace-import-specifier.cjs` | v3→v4 | `react-query` → `@tanstack/react-query`, devtools 경로 | hydration / persist 패키지 분리·이름 변경, 인터페이스 `Persistor`→`Persister` |
| `v4/key-transformation.cjs` | v3→v4 | 문자열 queryKey → 배열 (`'todos'` → `['todos']`) | predicate 함수 안의 동적 key, 변수 참조 key |
| `v5/remove-overloads/remove-overloads.cjs` | v4→v5 | hook + queryClient + queryCache 의 위치 인자 → 단일 객체 | 첫 인자가 이미 객체이고 `queryKey`/`mutationKey` 가 있으면 건드리지 않음. 동적 패턴/spread/조건부 호출은 콘솔에 미처리 메시지 출력 |
| `v5/rename-properties/rename-properties.cjs` | v4→v5 | `cacheTime` → `gcTime`, `useErrorBoundary` → `throwOnError`(버전에 따라 미커버 가능), `isInitialLoading` → `isLoading` | `useErrorBoundary` 가 미커버라면 수동. `hashQueryKey` → `hashKey` 는 미커버 |
| `v5/keep-previous-data/keep-previous-data.cjs` | v4→v5 | `keepPreviousData: true` → `placeholderData: keepPreviousData` (+ import 추가) | 동작 차이(status 항상 success / dataUpdatedAt=0)로 인한 소비 컴포넌트 영향은 수동 검증 |
| `v5/is-loading/is-loading.cjs` | v4→v5 | **useQuery 의** `isLoading` → `isPending` (구조분해/식별자) | **useMutation 의 `isLoading`은 미커버** — `usemutation-worker` 가 처리. `status === 'loading'` 문자열 비교도 미커버 |

추가로 codemod 가 전혀 다루지 않는 변경 (Phase 3 워커 / Phase 5 정리 대상):

- `Hydrate` → `HydrationBoundary`, `dehydrate` 옵션 함수화
- `query.remove()` → `queryClient.removeQueries`
- `isDataEqual` → `structuralSharing`
- `refetchInterval(data, query)` → `(query)` 시그니처
- `refetchPage` → `maxPages` (+ `getPreviousPageParam` 보강)
- `initialPageParam` 추가 / `getNextPageParam` 필수화 + null 반환 / `fetchNextPage(pageParam)` manual 인자 제거
- 커스텀 `context` / `contextSharing` 제거 → `queryClient` 직접 전달
- `setQueryDefaults` 등록 순서 (일반→구체)
- `setLogger` / `logger` 옵션 제거
- 서버 `retry` 기본값 변경 영향
- Error 타입 `unknown` → `Error` 영향 (instanceof, generic, Register augmentation)

> ⚠️ `rename-properties.cjs` 가 `useErrorBoundary` 를 처리하는지는 설치된 버전에 따라 다르다. 변환 후 `grep -rn "useErrorBoundary" src/` 로 잔존 0 을 확인하지 못하면 cross-cutting 패턴(p3-parallel) 으로 워커가 함께 처리한다.

## Step 1. 변환 실행

`SRC_DIR`을 프로젝트에 맞게 조정 후 순서대로 실행. 각 단계 후 `git diff`로 확인:

```bash
SRC_DIR=./src

# 1) import 경로: react-query → @tanstack/react-query
npx jscodeshift@latest $SRC_DIR --extensions=ts,tsx --parser=tsx \
  --transform=$CODEMOD_DIR/v4/replace-import-specifier.cjs

# 2) 문자열 queryKey → 배열
npx jscodeshift@latest $SRC_DIR --extensions=ts,tsx --parser=tsx \
  --transform=$CODEMOD_DIR/v4/key-transformation.cjs

# 3) 위치 인자 → 단일 객체
npx jscodeshift@latest $SRC_DIR --extensions=ts,tsx --parser=tsx \
  --transform=$CODEMOD_DIR/v5/remove-overloads/remove-overloads.cjs

# 4) 프로퍼티 이름 변경 (cacheTime→gcTime 등)
npx jscodeshift@latest $SRC_DIR --extensions=ts,tsx --parser=tsx \
  --transform=$CODEMOD_DIR/v5/rename-properties/rename-properties.cjs

# 5) keepPreviousData → placeholderData
npx jscodeshift@latest $SRC_DIR --extensions=ts,tsx --parser=tsx \
  --transform=$CODEMOD_DIR/v5/keep-previous-data/keep-previous-data.cjs

# 6) isLoading → isPending
npx jscodeshift@latest $SRC_DIR --extensions=ts,tsx --parser=tsx \
  --transform=$CODEMOD_DIR/v5/is-loading/is-loading.cjs
```

## Step 2. 후처리 (필수)

```bash
# 포맷 정리
npx prettier --write "$SRC_DIR/**/*.{ts,tsx}"

# eslint 자동 수정 (가능한 경우)
npx eslint "$SRC_DIR/**/*.{ts,tsx}" --fix

# 미처리 메시지 점검 — codemod 실행 시 콘솔에 출력된 'Could not transform' 라인을
# 별도 로그로 잡아둔 뒤 수동 변환 대상으로 Phase 3에 인계
```

## Step 3. 미처리 항목 인계

codemod가 처리하지 못하는 대표 케이스 (Phase 3 워커 작업 대상):

| 미처리 카테고리 | 대상 |
|----------------|------|
| `useErrorBoundary` → `throwOnError` | 모든 useQuery/useMutation/QueryClient defaults |
| `hashQueryKey` → `hashKey` | predicate 사용처 |
| `Hydrate` → `HydrationBoundary` | SSR/RSC 진입점 |
| `useMutation`의 `isLoading` 분해 | v5에서 프로퍼티 자체 제거 |
| `getNextPageParam` 의 `undefined` → `null` | infinite query |
| `initialPageParam` 누락 | infinite query |
| `refetchInterval(data, query) => …` 시그니처 | live polling 코드 |
| `dehydrateMutations`/`dehydrateQueries` boolean | SSR 진입점 |
| `setQueryDefaults` 등록 순서 (일반→구체) | 런타임 동작 변경, 수동 정렬 필요 |
| `query.remove()` 사용처 | `queryClient.removeQueries` |
| `isDataEqual` 옵션 | `structuralSharing` 함수 |
| 커스텀 `context` / `contextSharing` | `queryClient` 직접 전달 |

---

완료 → Phase 3: `~/.claude/skills/tanstack-migration-to-v5/phases/p3-parallel.md`
