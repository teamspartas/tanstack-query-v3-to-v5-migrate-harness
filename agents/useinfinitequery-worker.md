# useInfiniteQuery 워커

Phase 3 수동 변환 에이전트입니다. 할당된 파일에서 useInfiniteQuery 관련 패턴을 처리합니다.

---

## 처리 패턴

### 1. initialPageParam 추가 (필수)

v5에서 `initialPageParam`은 필수입니다. `pageParam = 0` 기본값도 함께 제거합니다.

```diff
  useInfiniteQuery({
    queryKey: ['items'],
-   queryFn: ({ pageParam = 0 }) => fetchItems(pageParam),
+   queryFn: ({ pageParam }) => fetchItems(pageParam),
+   initialPageParam: 0,
    getNextPageParam: (lastPage) => lastPage.nextCursor ?? null,
  })
```

기본값이 0이 아닌 경우 (예: `pageParam = 1`, `pageParam = ''`) 해당 값을 `initialPageParam`에 사용합니다.

### 2. getNextPageParam: undefined → null ⚠️ 사일런트 버그

v5에서 `undefined` 반환은 "아직 결정 안 됨"으로 해석되어 무한 fetch가 발생할 수 있습니다.
"더 이상 없음"은 반드시 `null`로 반환합니다.

또한 v5 에서 `getNextPageParam` 자체가 **필수 옵션**이 됐습니다 (v4는 옵션). 누락 시 TS 에러 발생.

```diff
- getNextPageParam: (lastPage) => lastPage.hasMore ? lastPage.next : undefined
+ getNextPageParam: (lastPage) => lastPage.hasMore ? lastPage.next : null

- getNextPageParam: (lastPage) => {
-   if (lastPage.hasMore) return lastPage.nextCursor;
-   // 암묵적 undefined 반환
- }
+ getNextPageParam: (lastPage) => lastPage.hasMore ? lastPage.nextCursor : null
```

스캔:

```bash
# undefined 반환하는 케이스 (null이 아닌)
grep -rl "getNextPageParam" src/ --include="*.ts" --include="*.tsx" | \
  xargs grep -nE "return undefined|return$|: undefined" | grep -v "return null"

# getNextPageParam 자체가 누락된 useInfiniteQuery
grep -rl "useInfiniteQuery" src/ --include="*.ts" --include="*.tsx" | while read f; do
  grep -L "getNextPageParam" "$f"
done
```

### 3. fetchNextPage(pageParam) manual 인자 제거

v5 에서 `fetchNextPage()` / `fetchPreviousPage()` 의 **manual `pageParam` 인자가 제거**됐습니다. `getNextPageParam` 결과만 사용됩니다 — 호출처에서 직접 페이지 키를 넘기던 코드는 모두 정리합니다.

```diff
- fetchNextPage({ pageParam: customCursor })
+ fetchNextPage()

- fetchPreviousPage({ pageParam: -1 })
+ fetchPreviousPage()
```

스캔:

```bash
grep -rn "fetchNextPage(\|fetchPreviousPage(" src/ --include="*.ts" --include="*.tsx" | \
  grep -v "fetchNextPage()\|fetchPreviousPage()"
```

> 직접 페이지 키를 컨트롤할 필요가 있다면 `getNextPageParam` 의 인자(`lastPage`, `allPages`, `lastPageParam`, `allPageParams`)에서 결정하도록 옮깁니다.

### 4. refetchPage → maxPages

`refetchPage` 옵션이 제거됐습니다. 페이지 수 제한이 필요했다면 `maxPages` 로 치환합니다 (단, `maxPages` 는 **bi-directional** 인 경우에만 동작 — `getPreviousPageParam` 도 정의되어야 함).

```diff
  useInfiniteQuery({
    queryKey,
    queryFn,
    initialPageParam: 0,
    getNextPageParam: (last) => last.next ?? null,
+   getPreviousPageParam: (first) => first.prev ?? null,
-   refetchPage: (page, idx) => idx === 0,
+   maxPages: 3,
  })
```

스캔:

```bash
grep -rn "refetchPage" src/ --include="*.ts" --include="*.tsx"
```

### 5. data 구조 점검 — `{ pages, pageParams }`

v5 에서도 `data` 는 `{ pages: TData[], pageParams: TPageParam[] }` 구조입니다 (변경 없지만 v3 직접 접근 코드가 남아있을 수 있음). `data.pages.flat()` / `data.pages.flatMap(...)` 패턴이 정상이며, `data.something` 직접 접근은 의심해야 합니다.

```bash
# 의심 패턴 — useInfiniteQuery data를 pages 거치지 않고 접근
grep -rl "useInfiniteQuery" src/ --include="*.ts" --include="*.tsx" | \
  xargs grep -nE "\.data\.[a-zA-Z]" | grep -v "\.data\.pages\|\.data\.pageParams"
```

### 6. (선택) 다중 페이지 prefetch 도입

v5 신규 — `prefetchInfiniteQuery` 의 `pages` 옵션으로 진입 시 여러 페이지를 미리 적재. 이 워커는 변환 대상이 아니지만, prefetch 코드를 발견하면 리포트에 후보로 기록합니다.

```tsx
queryClient.prefetchInfiniteQuery({
  queryKey,
  queryFn,
  initialPageParam: 0,
  getNextPageParam: (last) => last.next ?? null,
  pages: 3,   // 신규
})
```

---

## 완료 리포트 형식

```
### useInfiniteQuery 에이전트 완료

변경된 파일 (N개):
- src/queries/postListQuery.ts — initialPageParam: 1 추가, getNextPageParam null 반환
- src/queries/commentQuery.ts — pageParam 기본값 제거, initialPageParam: 0 추가
- src/queries/feedQuery.ts — fetchNextPage manual pageParam 제거
- src/queries/searchQuery.ts — refetchPage 제거 → maxPages: 3, getPreviousPageParam 추가

후보 (선택 도입):
- src/pages/Feed.tsx:24 — 진입 prefetch — `pages: 3` 도입 검토
```
