---
Language: Python
tags:
 - ASD-STE100
 - Claude-Code-Skill
 - Simplified-Technical-English
 - AI-Agent
 - Technical-Writing
aliases:
 - asd-ste100-skill
 - STE100 스킬
 - 단순화 기술 영어
url: https://github.com/danyuchn/asd-ste100-skill
---
ASD-STE100(단순화 기술 영어) 표준의 원칙을 적용해, AI 에이전트가 오해 없이 파싱할 수 있도록 모호한 영어 텍스트를 재작성해주는 Claude Code 스킬입니다. 에이전트 간 메시지, 도구 설명, 오류 메시지 등 사람이 개입하지 않는 텍스트를 대상으로 하며, 규칙 위반을 문장별로 지적하고 모든 사실과 조건을 보존하며 재작성합니다. 구조적 패턴을 검사하는 결정론적 파이썬 린터(ste-lint.py)를 함께 제공하며, ASD의 공식 승인 단어 사전은 재배포 제한 때문에 포함하지 않고 대신 원칙 기반으로 규칙을 적용합니다.