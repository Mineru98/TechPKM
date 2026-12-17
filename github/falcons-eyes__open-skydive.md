---
Language: Swift
tags:
 - computer-use
 - AI-agent
 - macOS
 - voice-control
 - LLM
aliases:
 - Open Skydive
 - open-skydive
 - 스카이다이브
url: https://github.com/falcons-eyes/open-skydive
---
Open Skydive는 말로 명령하면 Mac을 대신 조작하는 오픈소스 AI computer use 에이전트입니다. OpenAI 또는 Anthropic 호환 API를 제공하는 자체 LLM 서버(예: vLLM)에서 동작하며, 음성 인식은 기기 내에서 처리하고 에이전트는 전용 가상 커서로 앱을 조작해 사용자의 마우스를 방해하지 않습니다. 이어지는 단계를 0.1–0.3초 만에 시작하는 빠른 응답 속도와 위험한 동작에 대한 확인 게이트 등 안전장치가 특징이며, Swift(macOS 앱)와 Rust(에이전트 코어)로 구현되었습니다.