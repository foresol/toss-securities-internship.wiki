> 환경세팅 및 개발 워크 플로우 익히기

# 0. 프로젝트 세팅

## 0-1. GitHub 레포 생성

- [ ] `toss-securities-clone` 레포 생성 (public)
- [ ] 기본 브랜치 전략 설정
  - `main` 보호
  - PR로만 머지
- [ ] [프로젝트 초기화 issue 생성](https://github.com/foresol/toss-securities-internship/issues/1)
  - 이슈는 생성해두었습니다. 내용은 민서님이 채워주세요!
- [ ] Project 보드에 이슈 `In Progress` 로 옮기기

---

## 0-2. 프로젝트 초기화

### 개발 환경 세팅

- [ ] VSCode 설치
- [ ] 확장 프로그램 설치
  - Claude Code
  - GitLens
  - Gitmoji

### Git 초기화

- [ ] `git config` 설정
- [ ] `git init`
- [ ] `git remote add origin` 저장소 연결
- [ ] `main` 브랜치 push

### 브랜치 작업

- [ ] `issues/1` 브랜치로 체크아웃

### Claude Code 초기화 프롬프트 실행

아래 프롬프트를 Claude Code에 붙여넣기:

```
아래 스펙으로 프로젝트를 초기화해줘.
기술 스택: Vite + React + TypeScript, TanStack Query, Zustand, React Router v6
디렉토리 구조:

/
├── .claude/
│   └── claude.md
├── docs/
│   ├── planning/
│   │   └── 00-template.md
│   ├── spec/
│   │   └── 00-template.md
│   └── adr/
│       └── 00-template.md
└── src/

claude.md 규칙:
- 민서 = 기획자 + 스펙 작성자 + 리뷰어 (코드 직접 작성 금지)
- Claude Code = 구현자
- FE 스펙 승인 전 코드 한 줄도 짜지 않는다
- 스펙에 없는 내용은 구현하지 않고 반드시 질문한다
- 구현 완료 후 항상 구현 보고서 출력
  (구현한 것 / 임의 판단한 것 / 못한 것)
- 문제 발생 시 수정 전에 원인 진단 먼저
  (기획서 문제 / 스펙 문제 / claude.md 문제 / 구현 실수)
- 문서 동기화: Confluence 기획서 내용을 docs/planning/ 에 파일로 저장
- 파일명은 피처 순서 기준 (01-home.md, 02-search.md ...)
- 금지: 스펙 없이 구현 시작, 민서 승인 없이 라이브러리 추가, 여러 피처 동시 구현
- 커밋 메세지는 gitmoji를 사용하고 한글로 작성한다

커밋 훅 세팅:
- `commit-msg` 훅을 생성해서 브랜치명이 `issues/숫자` 형태일 때 커밋 메세지 앞에 `[ISSUE-숫자]` prefix를 자동으로 주입한다
  - 예) `issues/3` 브랜치에서 `✨ 검색 기능 구현` 커밋 시 → `[ISSUE-3] ✨ 검색 기능 구현`
- husky가 있으면 husky로, 없으면 `.git/hooks/commit-msg`에 직접 설치한다

각 템플릿 파일을 실제로 사용 가능한 형태로 채워줘.
완료 후 트리 구조 출력하고 각 파일 역할 한 줄로 설명해줘.
```

### 개발 서버 실행

- [ ] Claude Code와 대화하며 개발 환경 구성
  - Node 설치
  - pnpm 설치
- [ ] `pnpm dev`로 개발 서버 실행

### Git 작업

- [ ] 첫 커밋 생성
  - 메시지: 프로젝트 초기화
  - [ ] `[ISSUE-1]` prefix 정상 적용 확인
- [ ] push
- [ ] PR 생성
- [ ] @foresol 리뷰어 지정
- [ ] Project 보드에 이슈 `Review` 로 옮기기

---

## 0-3. Confluence 세팅

### 기본 설정

- [ ] Confluence 가입
- [ ] `토스증권 클론` 스페이스 생성

### 페이지 구조

- [ ] 📦 공통 페이지 생성 (최상위)
- [ ] 🧩 헤더 페이지 생성 (공통 페이지 내부)
  - [ ] [https://toss-securities-clone.atlassian.net/wiki/external/NjlmYWE0MWNjODZiNDYzOWExNjZmNWNlYWFiYWJkNGY](https://toss-securities-clone.atlassian.net/wiki/external/NjlmYWE0MWNjODZiNDYzOWExNjZmNWNlYWFiYWJkNGY)
