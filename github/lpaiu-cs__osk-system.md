---
Language: Python
tags:
 - MCP
 - LLM-메모리
 - Markdown
 - Obsidian
 - 지식관리
aliases:
 - osk-system
 - OSK
 - LLM 위키
 - 에이전트 세션 메모리
url: https://github.com/lpaiu-cs/osk-system
---

osk-system은 Claude Code, Codex, Kiro, Antigravity 같은 에이전트와의 대화 세션을 출처와 맥락이 명확한 연결형 지식으로 전환해, 다음 세션에서 다시 활용할 수 있게 하는 로컬 LLM 메모리 시스템입니다. Python 엔진이 13개의 MCP 도구를 stdio로 제공하며, 지식은 일반 Markdown 파일에 저장되고 BM25 및 선택적 로컬 하이브리드 의미 검색(bge-m3)으로 회수됩니다. 헌법·부칙·메커니즘 문서로 정의된 규칙(Constitution)에 따라 노드 생성, 병합, 분할이 이루어지며, Obsidian 그래프 탐색과 Git 동기화를 지원합니다.