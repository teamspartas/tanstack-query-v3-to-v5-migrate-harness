# tanstack-migration-to-v5

react-query (v3/v4) → `@tanstack/react-query` v5 마이그레이션 스킬.

## 파일 구성

| 파일 | 설명 |
|------|------|
| `SKILL.md` | 진입점 — `diagnose` / `migrate` / `help` 라우팅 |
| `tanstack-v5-api-reference.md` | v5 핵심 API 시그니처와 옵션 레퍼런스 |
| `migration-guide.md` | v3/v4 → v5 패턴별 before/after 변환 규칙 |
| `checklist.md` | 프로젝트 루트에 `TANSTACK_V5_MIGRATION.md`로 복사해 사용하는 진행 체크리스트 |

### `phases/` — 5단계 파이프라인

| 파일 | 단계 |
|------|------|
| `phases/p1-setup.md` | 환경 전제(React 18+, TS 4.7+, ESM exports) · 브랜치 · 패키지 설치 |
| `phases/p2-codemod.md` | jscodeshift 6개 transform 순차 실행 + transform별 커버리지 + 후처리 |
| `phases/p3-parallel.md` | 함수 타입별 워커 4개 병렬 실행 + cross-cutting 패턴 처리 규칙 |
| `phases/p4-audit.md` | 제거된 useQuery 콜백 분류·리포트 (코드 수정 없음) |
| `phases/p5-finalize.md` | QueryClient · SSR/Hydration · Error 타입 정리 · 사일런트 버그 스캔 · 검증 · 커밋 |

### `agents/` — Phase 3 병렬 워커

| 파일 | 담당 |
|------|------|
| `agents/usequery-worker.md` | useQuery 콜백 제거, `isLoading`→`isPending` (enabled 함정), `useErrorBoundary`→`throwOnError`, `isDataEqual`→`structuralSharing`, `query.remove()` 정리, `refetchInterval` 시그니처, `hashQueryKey`→`hashKey`, v3 잔재 정리 |
| `agents/usemutation-worker.md` | useMutation `isLoading`→`isPending`, `useErrorBoundary`→`throwOnError`, `status==='loading'`→`'pending'` |
| `agents/useinfinitequery-worker.md` | `initialPageParam` 추가, `getNextPageParam` 필수·null 반환, `fetchNextPage(pageParam)` 인자 제거, `refetchPage`→`maxPages` |
| `agents/useQueries-worker.md` | 시그니처 객체화, 결과 `isLoading`→`isPending`, 무시 콜백 리포트, `queryOptions`/`combine` 후보 |
| `agents/callback-audit-worker.md` | 제거된 useQuery/useInfiniteQuery/useQueries 콜백을 4개 카테고리(상태조작·피드백·로깅·useQueries 무시)로 분류 |

## 사용 방법

| 명령 | 설명 |
|------|------|
| `/tanstack-migration-to-v5 diagnose` | 현황 분석 + 작업량 리포트 (코드 수정 없음) |
| `/tanstack-migration-to-v5 migrate` | Phase 1 → 5 순차 실행 |
| `/tanstack-migration-to-v5 help` | 사용법 출력 |

권장 흐름: `diagnose` → 결과 확인 → `migrate`.

## 진행 흐름

```
Phase 1 (setup)
  └─ React/TS/ESM 전제 확인 → 브랜치 → 패키지 교체

Phase 2 (codemod)
  └─ v4 transform 2개 + v5 transform 4개 → prettier/eslint 후처리

Phase 3 (parallel workers)
  └─ 우선순위로 파일 배정 → 4개 워커 병렬 → 변경/검토 리포트

Phase 4 (callback audit)
  └─ git diff 기반 콜백 분류 → CALLBACK_AUDIT_REPORT.md
  └─ Category A·B 미처리 0건 확인 후 진행

Phase 5 (finalize)
  └─ QueryClient/SSR/Error 정리 → tsc + 사일런트 버그 스캔 → 런타임 확인 → 커밋
```

## 출처

- [공식 v4 마이그레이션 가이드](https://tanstack.com/query/v4/docs/framework/react/guides/migrating-to-react-query-4)
- [공식 v5 마이그레이션 가이드](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5)
- [v5 Codemod](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5#codemod)
