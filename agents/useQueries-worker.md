# useQueries 워커

Phase 3 수동 변환 에이전트입니다. 할당된 파일에서 useQueries 관련 패턴을 처리합니다.

---

## 처리 패턴

### 0. 입력 시그니처 — 배열 → `{ queries: [...] }` 객체

v4(또는 v3)에서는 `useQueries`가 배열을 그대로 받았지만 v5는 `queries` 키를 가진 객체를 요구한다. codemod가 놓쳤다면 수동 변환한다.

```diff
- useQueries([
-   { queryKey: k1, queryFn: f1 },
-   { queryKey: k2, queryFn: f2 },
- ])
+ useQueries({
+   queries: [
+     { queryKey: k1, queryFn: f1 },
+     { queryKey: k2, queryFn: f2 },
+   ],
+ })
```

### 1. 결과의 isLoading → isPending

useQueries가 반환하는 개별 쿼리 결과에서 `isLoading` 시맨틱이 변경됩니다.
데이터 준비 완료 여부 체크에는 `isPending`을 사용합니다.

```diff
const results = useQueries({ queries: [...] })
- if (results.some((r) => r.isLoading)) return
+ if (results.some((r) => r.isPending)) return

- const isAnyLoading = results.every((r) => r.isLoading)
+ const isAnyLoading = results.every((r) => r.isPending)
```

### 2. 개별 콜백 무시 패턴 리포트 (코드 수정 안 함)

v5에서 `useQueries` 개별 쿼리 옵션의 `onSuccess`/`onError`는 TypeScript 에러 없이
런타임에서 무시됩니다. 발견 시 수정하지 않고 리포트에 기록합니다.

```tsx
// 이 패턴 발견 시 → 리포트에 기록
useQueries({
  queries: items.map(item => ({
    onError: (e) => console.error(e),  // v5: 런타임 무시!
  }))
})
```

### 3. queryOptions 헬퍼 도입 검토 (선택)

`queryOptions()` 를 사용하면 `useQueries` 가 잘못된 옵션(예: 제거된 `onSuccess`)을 **TS 단계에서 잡아줍니다**. 이미 콜백 무시 패턴(D)이 있다면 같은 PR에서 권장.

```diff
+ import { queryOptions } from '@tanstack/react-query'
+
+ const itemQuery = (id: string) => queryOptions({
+   queryKey: ['item', id],
+   queryFn: () => fetchItem(id),
+   // onSuccess: …  ← 이 시점에 TS 에러
+ })

  useQueries({
-   queries: items.map(item => ({
-     queryKey: ['item', item.id],
-     queryFn: () => fetchItem(item.id),
-     onError: (e) => console.error(e), // 런타임 무시
-   })),
+   queries: items.map(item => itemQuery(item.id)),
  })
```

> 워커가 직접 `queryOptions` 로 옮기지는 않습니다 (도메인 영향 큼). 후보로 리포트합니다.

### 4. combine 옵션 도입 검토 (선택)

`useQueries` 결과를 호출처에서 반복 합성하던 패턴이 보이면 `combine` 옵션 도입을 후보로 기록합니다. 같은 모양의 selector 가 여러 컴포넌트에 흩어져 있을 때 효과적입니다.

```diff
- const results = useQueries({ queries: [...] })
- const data = results.map(r => r.data).filter(Boolean)
- const isPending = results.some(r => r.isPending)

+ const { data, isPending } = useQueries({
+   queries: [...],
+   combine: (results) => ({
+     data: results.map(r => r.data).filter(Boolean),
+     isPending: results.some(r => r.isPending),
+   }),
+ })
```

### 5. placeholderData previousData 인자 미지원

`useQueries` 의 개별 쿼리에서 `placeholderData: (prev) => prev` 패턴을 사용하면, 동적 쿼리 특성상 **`previousData` 인자가 전달되지 않습니다**. 의존하던 코드는 별도 캐시 lookup 으로 변경 또는 도입 보류.

```bash
# 후보 스캔
grep -rl "useQueries" src/ --include="*.ts" --include="*.tsx" | \
  xargs grep -n "placeholderData"
```

---

## 완료 리포트 형식

```
### useQueries 에이전트 완료

변경된 파일 (N개):
- src/queries/productDetails.ts — 시그니처 객체화, results.some isLoading → isPending

콜백 무시 패턴 발견 (Phase 4 감사 대상):
- src/queries/eventItems.ts:34 — useQueries 개별 onError 콜백 (Category D)

후보 (선택 도입):
- src/queries/eventItems.ts — queryOptions() 헬퍼 도입 권장 (TS 가 잘못된 옵션 탐지)
- src/components/Dashboard.tsx — useQueries combine 도입 후보
```
