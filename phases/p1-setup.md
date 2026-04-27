# Phase 1: 브랜치·패키지 설정

## 사전 전제 체크 (필수)

아래 조건을 모두 확인하기 전에는 Phase 2로 넘어가지 않는다.

### 1. React 버전

v5는 **React 18+** 요구 (`useSyncExternalStore` 사용, shim 없음). 미만이면 중단하고 사용자에게 먼저 React 업그레이드를 안내한다.

```bash
node -p "require('./package.json').dependencies.react || require('./package.json').devDependencies.react"
```

### 1-2. TypeScript 버전

v5는 **TypeScript 4.7+** 요구 (타입 추론 개선 의존). 4.6 이하면 중단하고 TS 업그레이드를 먼저 안내한다.

```bash
node -p "require('./package.json').devDependencies.typescript || require('./package.json').dependencies.typescript"
```

### 1-3. ESM `exports` 호환성

v4 부터 `@tanstack/react-query` 가 package.json `exports` 필드를 사용한다. 내부 경로 (`react-query/react`, `@tanstack/react-query/build/...` 등)에 직접 import 하던 레거시 코드가 있으면 빌드가 깨진다. 사전에 점검:

```bash
grep -rn "from ['\"]react-query/[a-z]" src/ --include="*.ts" --include="*.tsx"
grep -rn "@tanstack/react-query/build\|@tanstack/react-query/lib" src/ --include="*.ts" --include="*.tsx"
```

발견되면 공식 entry (`@tanstack/react-query`, `@tanstack/react-query-devtools`)로만 import 하도록 정리한다. Jest/Vitest moduleNameMapper, webpack alias 도 함께 점검한다.

### 2. Monorepo / Workspace 감지

`pnpm-workspace.yaml` / `turbo.json` / `package.json`의 `workspaces` 필드가 있으면 monorepo다.
react-query 를 사용하는 패키지를 먼저 전부 열거해야 한다:

```bash
grep -rl '"react-query"\|"@tanstack/react-query"' --include=package.json .
```

각 패키지마다 Phase 1~5를 **순회 반복**하되, 공유 라이브러리 패키지의 경우 `dependencies` → `peerDependencies` 로 이동시키고 진행한다.

### 3. 테스트 / 모킹 범위 고지

`__tests__/`, `*.test.ts(x)`, `msw/handlers/`, `setupTests.ts` 등에 `QueryClient` 또는 `useQuery`가 쓰이고 있으면 별도 파일 목록으로 분리해 둔다 (Phase 3 워커 실행 시 테스트 파일 배정 여부를 개발자와 확인하기 위함).

## 브랜치 준비

```bash
git branch --show-current
git checkout -b feat/tanstack-query-v5-migration
# 작업 중인 변경사항이 있다면:
# git stash && git checkout -b feat/tanstack-query-v5-migration && git stash pop
```

공유 패키지 여부 확인: `package.json`의 `name`이 다른 앱에서 import하는 패키지라면
react-query를 `peerDependencies`로 이동 후 진행.

## 패키지 업데이트

패키지 매니저 확인 (`pnpm-lock.yaml` / `yarn.lock` / `package-lock.json`):

```bash
# pnpm
pnpm remove react-query && pnpm add @tanstack/react-query@latest @tanstack/react-query-devtools@latest

# npm
npm remove react-query && npm install @tanstack/react-query@latest @tanstack/react-query-devtools@latest

# yarn
yarn remove react-query && yarn add @tanstack/react-query@latest @tanstack/react-query-devtools@latest
```

### Persistence / SSR 패키지 (사용 시)

`react-query/persistQueryClient-experimental` 또는 `react-query/hydration` 을 import 하던 코드가 있으면 패키지 분리 + 이름 변경이 필요하다 (v4 부터):

```bash
# 사용처 감지
grep -rn "persistQueryClient-experimental\|createWebStoragePersistor\|createAsyncStoragePersistor\|react-query/hydration" \
  src/ --include="*.ts" --include="*.tsx"
```

| 사용 중인 import | 새 패키지/이름 |
|------------------|---------------|
| `react-query/persistQueryClient-experimental` | `@tanstack/react-query-persist-client` |
| `createWebStoragePersistor` | `createSyncStoragePersister` (`@tanstack/query-sync-storage-persister`) |
| `createAsyncStoragePersistor` | `createAsyncStoragePersister` (`@tanstack/query-async-storage-persister`) |
| `Persistor` 인터페이스 | `Persister` |
| `react-query/hydration` | `@tanstack/react-query` (메인 패키지로 통합) |

해당하는 신규 패키지를 함께 설치한 뒤 Phase 5 의 hydration 정리에서 import/이름을 일괄 변경한다.

---

완료 → Phase 2: `~/.claude/skills/tanstack-migration-to-v5/phases/p2-codemod.md`
