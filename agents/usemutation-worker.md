# useMutation 워커

Phase 3 수동 변환 에이전트입니다. 할당된 파일에서 useMutation의 `isLoading → isPending`만 처리합니다.

---

## 처리 패턴

### isLoading → isPending

codemod가 처리하지 못합니다. useMutation 반환값의 `isLoading`을 `isPending`으로 변환합니다.

```diff
- const { mutate, isLoading } = useMutation({ ... })
+ const { mutate, isPending } = useMutation({ ... })

- const { mutate, isLoading: isSaving } = useMutation({ ... })
+ const { mutate, isPending: isSaving } = useMutation({ ... })
```

소비하는 컴포넌트에서 구조분해 없이 `.isLoading`으로 접근하는 경우도 변환합니다:

```diff
- if (mutation.isLoading) return <Spinner />
+ if (mutation.isPending) return <Spinner />
```

**onSuccess/onError/onSettled는 건드리지 않습니다. v5에서도 유효합니다.**

### useErrorBoundary → throwOnError (mutation 도 동일)

v5 에서 옵션 이름이 변경됐습니다. mutation 의 `useErrorBoundary` 사용처도 변환합니다.

```diff
  useMutation({
    mutationFn,
-   useErrorBoundary: true,
+   throwOnError: true,
  })

  useMutation({
    mutationFn,
-   useErrorBoundary: (error) => error.status >= 500,
+   throwOnError: (error) => error.status >= 500,
  })
```

스캔:

```bash
grep -rn "useErrorBoundary" src/ --include="*.ts" --include="*.tsx" | grep -v node_modules
```

### status === 'loading' 문자열 비교

`isLoading` 플래그는 codemod 가 처리하지만 `status === 'loading'` 문자열 비교는 놓칠 수 있습니다. mutation 의 `status` 값도 `'loading'` → `'pending'` 으로 변경됐습니다.

```diff
- if (mutation.status === 'loading') return <Spinner />
+ if (mutation.status === 'pending') return <Spinner />
```

### (선택) Optimistic UI — `variables` 활용

v5 에서는 mutation 의 `variables` + `isPending` 만으로 직접 cache 조작 없이 optimistic UI 가 가능합니다. 컨텍스트가 단순할 때 도입을 검토합니다 (강제 변환은 아님 — 발견 시 리포트만).

```tsx
const addTodoMutation = useMutation({
  mutationFn: (newTodo) => axios.post('/todos', newTodo),
  onSettled: () => queryClient.invalidateQueries({ queryKey: ['todos'] }),
})

// 캐시 직접 조작 없이도 새 항목을 미리 보여줄 수 있음
{addTodoMutation.isPending && <li style={{ opacity: 0.5 }}>{addTodoMutation.variables.text}</li>}
```

---

## 완료 리포트 형식

```
### useMutation 에이전트 완료

변경된 파일 (N개):
- src/queries/postQuery.ts — isLoading → isPending, useErrorBoundary → throwOnError
- src/components/PostForm.tsx — mutation.isLoading → mutation.isPending

발견 (선택 도입 후보):
- src/queries/todoQuery.ts:88 — 단순 optimistic update — variables 패턴 도입 검토
```
