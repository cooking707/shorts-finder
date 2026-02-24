# CLAUDE.md

Claude Code (claude.ai/code)가 이 저장소의 코드를 다룰 때 참고하는 가이드 문서입니다.

## 언어 규칙

- **모든 결과값과 설명은 반드시 한글로 작성한다.**

## 프로젝트: ecc-universal (Everything Claude Code)

### 개요

Claude Code IDE를 위한 완벽한 개발 환경 설정 모음입니다. 에이전트, 스킬, 훅, 명령, 규칙 등 10개월 이상의 집약적 일일 사용 경험에서 진화한 검증된 설정을 제공합니다.

### 기술 스택

- **언어:** JavaScript (Node.js, CommonJS)
- **Node.js:** 18 이상 필수
- **패키지 매니저:** npm (`.claude/package-manager.json`에서 설정 가능)
- **린터:** ESLint 9 + markdownlint-cli
- **버전:** 1.4.1
- **라이선스:** MIT

### 의존성 (devDependencies)

- `@eslint/js` (^9.39.2) - ESLint 핵심 설정
- `eslint` (^9.39.2) - JavaScript 린터
- `globals` (^17.1.0) - 전역 변수 정의
- `markdownlint-cli` (^0.47.0) - 마크다운 린터

### 프로젝트 구조

```
/
├── .claude/                    # Claude 설정 (settings.json, hooks/, package-manager.json)
├── .claude-plugin/             # 플러그인 배포 설정 (plugin.json, marketplace.json)
├── agents/                     # 13개 전문 에이전트 (마크다운 + YAML 프론트매터)
├── commands/                   # 31개 슬래시 명령 워크플로우
├── contexts/                   # 3개 컨텍스트 프로필 (dev, research, review)
├── hooks/                      # hooks.json - 이벤트 기반 자동화 정의
├── mcp-configs/                # MCP 서버 설정 (GitHub, Supabase, Vercel 등)
├── plugins/                    # 플러그인 구성
├── rules/                      # 코딩 규칙 (common/, typescript/, python/, golang/)
├── schemas/                    # JSON 스키마 (hooks, plugins, package-manager)
├── scripts/
│   ├── ci/                     # CI 검증 스크립트 (agents, commands, rules, skills, hooks)
│   ├── hooks/                  # 훅 구현 스크립트 (session-start, post-edit-format 등)
│   └── lib/                    # 공유 라이브러리 (utils, session-manager, package-manager)
├── skills/                     # 53개 전문 기술/패턴 문서
├── CLAUDE.md                   # 이 문서
├── commitlint.config.js        # 커밋 메시지 린터 설정
├── eslint.config.js            # ESLint 설정
├── install.sh                  # 규칙/설정 설치 스크립트
└── package.json                # npm 패키지 설정
```

### 주요 명령

```bash
npm run lint                    # ESLint + markdownlint 전체 실행
npm run test                    # CI 검증 스크립트 + 테스트 실행
```

### 설치 스크립트

```bash
./install.sh typescript         # TypeScript 규칙 설치
./install.sh typescript python golang  # 복수 언어 규칙 설치
./install.sh --target cursor typescript  # Cursor IDE 대상 설치
```

## 코드 스타일 규칙

- 커밋 메시지는 한글로 작성
- 모든 함수에 JSDoc 주석 추가
- console.log 대신 logger 사용
- 테스트 코드 필수 작성
- ESLint: `no-unused-vars` (언더스코어 접두사 제외), `no-undef`, `eqeqeq`
- 커밋 타입: feat, fix, docs, style, refactor, perf, test, chore, ci, build, revert
- 커밋 헤더 최대 100자, subject는 소문자만 허용

## 툴킷 구조

### agents/ (13개 전문 에이전트)

마크다운 파일 + YAML 프론트매터 (name, description, tools, model) 형식입니다.

- `architect.md` - 아키텍처 설계
- `build-error-resolver.md` - 빌드 에러 해결
- `code-reviewer.md` - 코드 리뷰
- `database-reviewer.md` - DB 스키마/쿼리 검토
- `doc-updater.md` - 문서 유지보수
- `e2e-runner.md` - E2E 테스트 실행
- `go-build-resolver.md` / `go-reviewer.md` - Go 전용
- `planner.md` - 기능 구현 계획
- `python-reviewer.md` - Python 코드 검토
- `refactor-cleaner.md` - 리팩토링
- `security-reviewer.md` - 보안 검토
- `tdd-guide.md` - TDD 워크플로우

### commands/ (31개 슬래시 명령)

주요 워크플로우 명령:

| 명령 | 설명 |
|------|------|
| `/tdd` | 테스트 주도 개발 |
| `/plan` | 기능 구현 계획 |
| `/e2e` | E2E 테스트 생성/실행 |
| `/code-review` | 코드 품질 검토 |
| `/build-fix` | 빌드 에러 수정 |
| `/learn` | 세션에서 패턴 추출 |
| `/verify` | 검증 체크 실행 |
| `/go-test`, `/go-build`, `/go-review` | Go 언어 전용 |
| `/python-review` | Python 코드 검토 |
| `/multi-plan`, `/multi-execute` | 다중 프로젝트 |
| `/orchestrate` | 워크플로우 조율 |
| `/test-coverage` | 테스트 커버리지 |

### skills/ (53개 전문 기술)

마크다운 형식, 섹션 구조: When to Use, How It Works, Examples

**프레임워크별:** Spring Boot, Django, Golang, Python, C++, Swift, Java
**패턴:** backend-patterns, frontend-patterns, api-design, database-migrations, docker-patterns, deployment-patterns
**전문:** security-review, tdd-workflow, verification-loop, continuous-learning-v2, eval-harness

### hooks/ (이벤트 기반 자동화)

JSON 형식, matcher 조건과 command/notification 훅으로 구성됩니다.

**주요 훅 이벤트:**
- **PreToolUse** - dev 서버 블로커, tmux 리마인더, git push 검토, 문서 파일 생성 차단
- **PostToolUse** - PR 로깅, 빌드 분석, Prettier 포맷, TypeScript 검사, console.log 경고
- **SessionStart** - 컨텍스트 로드, 패키지 매니저 감지
- **SessionEnd** - 세션 상태 저장, 패턴 추출

### rules/ (코딩 규칙)

```
rules/
├── common/       # 8개 언어 무관 규칙 (필수)
├── typescript/   # 5개 TypeScript/JavaScript 규칙
├── python/       # 5개 Python 규칙
└── golang/       # 5개 Go 규칙
```

Common 규칙은 필수 설치이며, 언어별 규칙은 프로젝트에 맞게 선택합니다.

### contexts/ (컨텍스트 프로필)

- `dev.md` - 개발 모드 (편집, 테스트, 빌드)
- `research.md` - 연구 모드 (코드 분석, 패턴 추출)
- `review.md` - 검토 모드 (코드 리뷰, 보안 감시)

### mcp-configs/ (MCP 서버 설정)

GitHub, Firecrawl, Supabase, Memory, Sequential Thinking, Vercel, Railway, Cloudflare, ClickHouse, Context7, Magic UI, Filesystem 등의 외부 통합을 지원합니다. 최대 10개 MCP만 동시 활성화를 권장합니다.

## 개발 참고사항

- 패키지 매니저 감지: npm, pnpm, yarn, bun (`CLAUDE_PACKAGE_MANAGER` 환경변수 또는 `.claude/package-manager.json`으로 설정)
- 에이전트 형식: 마크다운 + YAML 프론트매터 (name, description, tools, model)
- 스킬 형식: 마크다운, 섹션 구조 (When to Use, How It Works, Examples)
- 훅 형식: JSON, matcher 조건 + command/notification 훅
- CI 검증: `scripts/ci/` 디렉토리의 validate-*.js 스크립트로 agents, commands, rules, skills, hooks 검증
- 규칙 설치 시 common/ 디렉토리의 상대 경로 참조를 유지해야 합니다

## 주의사항

- API 키나 자격증명은 절대 커밋하지 않습니다 (`.env`, `*.key`, `*.pem`, `secrets.json`은 `.gitignore`에 포함)
- 새로운 에이전트/스킬/명령 추가 시 기존 형식을 반드시 따릅니다
- `npm run test`로 모든 검증을 통과해야 합니다
- markdownlint 설정에서 MD013(라인 길이), MD033(HTML), MD041(파일 시작) 등은 비활성화되어 있습니다
