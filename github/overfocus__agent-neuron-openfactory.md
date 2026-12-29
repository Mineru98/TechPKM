---
Language: JavaScript
tags:
 - 코드리뷰
 - AI에이전트
 - OpenFactory
 - multi-agent
 - test-validation
aliases:
 - agent-neuron-openfactory
 - review board
 - openfactory reviewer
url: https://github.com/overfocus/agent-neuron-openfactory
---
agent-neuron-openfactory는 OpenFactory용 리뷰 보드로, 하나의 리뷰어 워커 뒤에서 agent-neuron 에이전트 네트워크가 변경 사항을 검사하고, 테스트가 변경을 감지하는지 검증하며, 세 개의 독립 에이전트 리뷰어 중 2명이 찬성하면 통과를 판정합니다. 변경된 테스트를 식별하고, 리뷰어를 서로 분리된 복사본에서 작동시켜 검증 무결성을 지키는 등 기존 단일 리뷰보다 엄격한 코드 리뷰를 제공합니다.