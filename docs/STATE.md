# STATE.md — 지금 상태 (시작할 때 읽는 유일한 문서, 3KB 이하)

> 일이 끝나면 이 파일을 고친다. 경과는 적지 않는다 — 경과는 `git log`.

## 현재 릴리스 (2026-11-10 기준)
- `rapa.world` 정적 랜딩 운영 중. 카드 순서: 아이키·코코세이버·아이타임·구구단·토닥·옜다·카드세이버(사용자 결정). 옜다는 `dev` 표시 유지.

## 진행 중
<!-- auto:pr -->
- 없음. 열린 PR 0건.
<!-- /auto:pr -->

## 승인 대기
- 없음.

## 다음 할 일 (원장은 GitHub Issues — `gh api "repos/fready-hub/fready-hub.github.io/issues?state=open"`)
- #23 자동 진행 접수 실패(종료코드 1, 2026-12-03) — 사람이 로그로 원인 확인(자동 수정 안 함)
- #25 `.claude/harness.json` 에 `"gate_merge": false` 명시
- #29 `actions-watch.yml` 병합 뒤 `gh workflow run actions-watch.yml` 도착 확인. 실제 실패 연쇄 발화는 미시험(`docs/OPS.md`)
