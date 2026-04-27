# Phase 4: 콜백 감사 리포트

이 단계는 코드를 수정하지 않습니다. 제거된 콜백을 분류하고 리포트만 생성합니다.

## 감사 워커 실행

```
~/.claude/skills/tanstack-migration-to-v5/agents/callback-audit-worker.md 파일을 읽고
지침에 따라 콜백 감사를 수행하세요.

프로젝트 루트: <절대 경로>

완료 후 CALLBACK_AUDIT_REPORT.md를 프로젝트 루트에 생성하세요.
```

## 개발자 대기 (필수)

리포트 생성 후 아래 내용을 개발자에게 전달하고 응답을 기다립니다:

> **`CALLBACK_AUDIT_REPORT.md`가 생성되었습니다.**
>
> | 카테고리 | 설명 | 조치 |
> |----------|------|------|
> | A (상태 조작) | setState/setAtom — 화면에 데이터 안 보임 | **PR 머지 전 필수** |
> | B (사용자 피드백) | toast/message — 에러 피드백 없음 | **PR 머지 전 필수** |
> | C (로깅) | console.error 등 | 삭제해도 무방 |
> | D (useQueries 무시) | 런타임 무시 콜백 | queryOptions() 사용 권장 |
>
> 리포트를 확인하고 처리가 완료되면 알려주세요.

**Category A, B 미처리 항목이 있으면 Phase 5로 넘어가지 않습니다.**

---

완료 → Phase 5: `~/.claude/skills/tanstack-migration-to-v5/phases/p5-finalize.md`
