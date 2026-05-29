## 작업 배경

PR이나 이슈에서 `@claude`를 멘션하면 AI가 자동으로 코드 리뷰, 구현, Q&A를 처리해주는 GitHub Action이 존재합니다.

이번 사이클에서는 [`anthropics/claude-code-action`]([https://github.com/anthropics/claude-code-action)을](https://github.com/anthropics/claude-code-action)%EC%9D%84) 실제 프로젝트 레포에 설치하고 동작까지 확인합니다.

---

## 미션

`claude-code-action`을 레포에 연동하고, 실제로 PR 또는 이슈에서 `@claude`를 호출해보세요.

---

## 동작 확인

PR 또는 이슈 코멘트에 `@claude 이 코드 리뷰해줘`를 남기고 응답을 확인합니다.

---

## 커스터마이징
`prompt` 또는 `claude_args`를 수정해 동작 방식을 바꿔보세요.

---

## 확인 포인트

| # | 항목 | 확인 방법 |
|---|------|-----------|
| 1 | GitHub App이 레포에 설치되어 있는가 | 레포 Settings → Integrations |
| 2 | `ANTHROPIC_API_KEY` Secret이 등록되어 있는가 | Settings → Secrets and variables → Actions |
| 3 | `.github/workflows/claude.yml`이 존재하는가 | 레포 파일 트리 직접 확인 |
| 4 | `@claude` 멘션 시 Actions 탭에서 워크플로우가 트리거되는가 | Actions 탭 → 최신 실행 로그 |
| 5 | Claude가 실제로 코멘트 응답을 남기는가 | PR 또는 이슈 코멘트 확인 |

---

## 참고

- 공식 레포: [https://github.com/anthropics/claude-code-action](https://github.com/anthropics/claude-code-action)

- 설정 가이드: `docs/setup.md`

- 예시 워크플로우: `examples/claude.yml`