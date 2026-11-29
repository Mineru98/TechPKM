---
Language: Rust
tags:
 - git-worktree
 - CLI
 - ai-agents
 - 개발도구
 - 워크플로우자동화
aliases:
 - Worktrunk
 - wt
 - git worktree manager
url: https://github.com/max-sixty/worktrunk
---
Worktrunk은 git worktree 관리를 위한 CLI 도구로, 여러 AI 에이전트(Claude Code, Codex 등)를 병렬로 실행하는 워크플로우에 최적화되어 있습니다. 브랜치 이름만으로 worktree를 손쉽게 전환, 생성, 병합, 정리할 수 있는 핵심 명령어(`wt switch`, `wt list`, `wt merge`, `wt remove`)를 제공합니다. 훅을 통한 로컬 워크플로우 자동화, LLM 커밋 메시지 생성, copy-on-write 빌드 캐시 공유 등 다양한 생산성 기능을 갖추고 있습니다.