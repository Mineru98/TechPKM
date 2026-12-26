---
Language: Assembly
tags:
 - x86-64
 - bare-metal
 - GPU-inference
 - LLM
 - SASS
aliases:
 - llm.asm
 - Ring-0 AI OS
 - Bare-Metal LLM Engine
url: https://github.com/alesha-pro/llm.asm
---
`llm.asm`는 Linux, CUDA, NVIDIA 드라이버, libc 없이 순수 x86-64 NASM과 손으로 작성한 NVIDIA Ampere SASS만으로 구현된 Ring-0 셀프 이볼빙 AI 운영체제이자 GPU 추론 엔진입니다. UEFI에서 RTX 3090으로 직접 부팅하여 Qwen4-35B-A3B 같은 35B급 MoE 모델을 64K 컨텍스트로 로컬 실행하며, 내장 Tiny C 컴파일러와 RAM-FS를 통해 모델이 실행 중에 Ring-0 C 앱을 작성·컴파일·핫리로드할 수 있는 분할 화면 UI를 제공합니다. 또한 순수 어셈블리 TCP/IP 스택으로 OpenAI 호환 HTTP/SSE API를 제공하고, CPU 전용 추론, 베어메탈 OS, Mini-GPT 트레이너, Ring -1 하이퍼바이저, eBPF 커널 ML 등 여러 저수준 AI 실험 모듈을 함께 포함하고 있습니다.