# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Language Rule

- **모든 결과값과 설명은 반드시 한글로 작성한다.**

## Project: shorts-finder

### Overview
숏츠(Shorts) 콘텐츠를 검색하고 찾아주는 프로젝트

### Tech Stack
- Language: [언어]
- Framework: [프레임워크]
- Database: [DB]

### Project Structure
```
src/
├── components/    # UI 컴포넌트
├── pages/         # 페이지
├── utils/         # 유틸리티 함수
└── styles/        # 스타일
```

### Code Style Rules
- [ ] 커밋 메시지는 한글로 작성
- [ ] 모든 함수에 JSDoc 주석 추가
- [ ] console.log 대신 logger 사용
- [ ] 테스트 코드 필수 작성

### Commands
- `npm run dev` - 개발 서버 실행
- `npm run build` - 빌드
- `npm run test` - 테스트 실행

### Important Notes
- [주의사항 1]
- [주의사항 2]

## Toolkit Structure

- **agents/** - Specialized subagents (planner, code-reviewer, tdd-guide, security-reviewer, etc.)
- **skills/** - Workflow definitions and domain knowledge (coding standards, patterns, testing, deployment)
- **commands/** - Slash commands (`/tdd`, `/plan`, `/e2e`, `/code-review`, `/build-fix`, `/learn`, etc.)
- **hooks/** - Trigger-based automations (session persistence, pre/post-tool hooks, format-on-edit)
- **rules/** - Always-follow guidelines organized by language (common, typescript, python, golang)
- **mcp-configs/** - MCP server configurations for external integrations
- **scripts/** - Cross-platform Node.js utilities for hooks, CI validation, and setup
- **schemas/** - JSON schemas for hooks, plugins, and package-manager config
- **contexts/** - Context profiles (dev, research, review)

## Key Commands

- `/tdd` - Test-driven development workflow
- `/plan` - Implementation planning
- `/e2e` - Generate and run E2E tests
- `/code-review` - Quality review
- `/build-fix` - Fix build errors
- `/learn` - Extract patterns from sessions
- `/verify` - Run verification checks

## Development Notes

- Package manager detection: npm, pnpm, yarn, bun (configurable via `CLAUDE_PACKAGE_MANAGER` env or `.claude/package-manager.json`)
- Agent format: Markdown with YAML frontmatter (name, description, tools, model)
- Skill format: Markdown with sections (When to Use, How It Works, Examples)
- Hook format: JSON with matcher conditions and command/notification hooks
