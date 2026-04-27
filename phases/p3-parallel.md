# Phase 3: 수동 변환 (함수 타입별 병렬)

codemod가 처리하지 못한 변경을 함수 타입별 에이전트가 병렬로 처리합니다.

## Step 1. 전체 스캔

탐지 소스는 **(a) @tanstack/react-query 를 import 한 파일** 로 먼저 좁히고, **(b) tsc 타입 에러** 를 사실 기반 수치로 쓴다. 단순 `grep "useQuery"` 는 주석/문자열/동명이인 훅 오탐이 잦다.

```bash
# 0) react-query import 가 있는 파일 화이트리스트 (모든 이후 탐지의 소스)
QUERY_FILES=$(grep -rl "from ['\"]@tanstack/react-query['\"]\|from ['\"]react-query['\"]" \
  src/ --include="*.ts" --include="*.tsx")

# 1) 각 훅이 실제로 호출된 파일만 추출 (import된 파일 내에서만 grep)
echo "$QUERY_FILES" | xargs grep -l "\buseQuery(" 2>/dev/null
echo "$QUERY_FILES" | xargs grep -l "\buseMutation(" 2>/dev/null
echo "$QUERY_FILES" | xargs grep -l "\buseInfiniteQuery(" 2>/dev/null
echo "$QUERY_FILES" | xargs grep -l "\buseQueries(" 2>/dev/null

# 2) useMutation의 isLoading 잔존 (tsc 기반 — 가장 정확)
npx tsc --noEmit 2>&1 | grep "isLoading.*UseMutationResult"

# 3) queryFn undefined 반환 케이스 (ts-lsp 또는 runtime으로 확정)
#    후보 줄만 뽑고, 결정은 워커가 파일 맥락 보고 판단
echo "$QUERY_FILES" | xargs grep -n "queryFn:" 2>/dev/null | head -200

# 4) v5 이름 변경 — codemod 미커버
echo "$QUERY_FILES" | xargs grep -n "useErrorBoundary"
echo "$QUERY_FILES" | xargs grep -n "isDataEqual"
echo "$QUERY_FILES" | xargs grep -n "hashQueryKey"
echo "$QUERY_FILES" | xargs grep -n "\.remove()" | grep -i "query"
echo "$QUERY_FILES" | xargs grep -n "refetchPage"

# 5) refetchInterval 옛 시그니처 (data, query) 사용
echo "$QUERY_FILES" | xargs grep -nE "refetchInterval:.*\(data" 2>/dev/null

# 6) useInfiniteQuery — fetchNextPage manual 인자
echo "$QUERY_FILES" | xargs grep -nE "fetchNextPage\(\{|fetchPreviousPage\(\{" 2>/dev/null
```

> **ts-lsp 사용 권장**: 사용자 환경에 TypeScript LSP 가 구성돼 있다면 `npx tsc --noEmit` 대신 LSP의 `textDocument/references` / `workspace/symbol` 을 써서 `useQuery`, `UseMutationResult.isLoading` 의 실제 참조만 추리는 쪽이 더 정확하고 빠르다. 단순 읽기이므로 사용자 동의를 다시 받지 않는다.

## Step 2. 파일 배정 규칙

한 파일이 여러 함수 타입을 포함하면 아래 우선순위로 한 에이전트에만 배정합니다:

```
useInfiniteQuery > useQuery > useQueries > useMutation
```

이유: 복잡한 패턴을 담당하는 에이전트가 파일 전체를 처리해야 충돌이 없습니다.

### Cross-cutting 패턴 (배정된 워커가 함께 처리)

한 파일에 여러 함수 타입이 섞여 있을 때, 우선순위로 배정된 워커는 **자기 함수 외에도 같은 파일의 v5 공통 변경**을 함께 처리합니다. 그렇지 않으면 useMutation 의 `useErrorBoundary→throwOnError` 같은 작은 변경이 누락됩니다.

cross-cutting 으로 함께 처리해야 하는 패턴:

| 패턴 | 적용 함수 | 이유 |
|------|-----------|------|
| `useErrorBoundary` → `throwOnError` | useQuery, useInfiniteQuery, useMutation, QueryClient defaults | 옵션 이름 1:1 변경, 함수 종류 무관 |
| `isLoading` → `isPending` (구조분해/멤버 접근) | useMutation, useQueries 결과 | useQuery 는 codemod 가 처리하지만 다른 hook 결과는 미커버 |
| `status === 'loading'` → `'pending'` | useQuery, useMutation 모두 | 문자열 비교, 함수 종류 무관 |
| `hashQueryKey` → `hashKey` | import + 호출 전부 | 사용처 적지만 1:1 rename |
| `cacheTime` → `gcTime` 잔존 | 모든 hook + queryClient.setQueryDefaults | codemod 가 대부분 처리하지만 잔존 시 |
| `query.remove()` → `queryClient.removeQueries` | useQuery / useInfiniteQuery 결과 | 함수 종류 무관 |
| `refetchInterval(data, query)` → `(query)` | useQuery, useInfiniteQuery | 시그니처 1:1 변경 |

워커 본문(예: `agents/usequery-worker.md`) 의 각 패턴 섹션은 자기 함수 기준으로 작성됐지만, **다른 함수에서도 동일하게 적용**되는 cross-cutting 변경이라면 같은 파일에서 함께 처리합니다 — 별도 PR 로 미루지 않습니다.

> 판단 기준: "옵션 이름 변경" / "결과 객체 프로퍼티 이름 변경" / "import 이름 변경" 처럼 **함수 종류와 무관한 1:1 rename** 은 모두 cross-cutting. 반대로 `initialPageParam` 같은 함수 고유 변경은 우선순위 워커만 담당.

## Step 3. 4개 에이전트 동시 실행

**같은 메시지에서 모든 에이전트를 한 번에 호출합니다.** 순차 실행 금지.

각 에이전트에게 전달할 프롬프트:

```
~/.claude/skills/tanstack-migration-to-v5/agents/<worker-file> 를 읽고
지침에 따라 아래 파일들을 처리하세요.

프로젝트 루트: <절대 경로>
처리할 파일 목록:
- <파일1>
- <파일2>
...

완료 후 변경한 파일과 적용한 패턴을 요약해서 알려주세요.
```

| 에이전트 | Worker 파일 | 담당 패턴 |
|---------|------------|---------|
| useQuery 에이전트 | `agents/usequery-worker.md` | queryFn undefined, onSuccess/onError 제거, isLoading→isPending, **useErrorBoundary→throwOnError**, **refetchInterval(query) 시그니처**, **isDataEqual→structuralSharing**, **query.remove()→queryClient.removeQueries**, placeholderData caveats, signal 도입 |
| useMutation 에이전트 | `agents/usemutation-worker.md` | isLoading→isPending, **useErrorBoundary→throwOnError**, status==='loading'→'pending' |
| useInfiniteQuery 에이전트 | `agents/useinfinitequery-worker.md` | initialPageParam, getNextPageParam **필수**+null, **fetchNextPage manual 인자 제거**, **refetchPage→maxPages**, data 구조 점검 |
| useQueries 에이전트 | `agents/useQueries-worker.md` | 시그니처 객체화, isLoading→isPending, 콜백 무시 리포트, queryOptions/combine 후보 |

> 배정된 파일이 없는 에이전트는 실행하지 않아도 됩니다.

## Step 4. 결과 수합

모든 에이전트 완료 후:
- 각 에이전트의 변경 요약 확인
- 처리 못한 파일(에러/스킵)이 있으면 직접 처리

---

완료 → Phase 4: `~/.claude/skills/tanstack-migration-to-v5/phases/p4-audit.md`
