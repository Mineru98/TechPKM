---
Language: Rust
tags:
 - PBR-materials
 - procedural-textures
 - procedural-generation
 - game-engine
 - graphics
aliases:
 - MapSynth
 - Matsynth
 - mapsynth
url: https://github.com/xirtus/Mapsynth
---
MapSynth는 사진 스캔 대신 수학적 시뮬레이션으로 표면이 형성되는 과정(나무 껍질 균열, 암석 풍화 등)을 재현하여 albedo, 노멀, 러프니스, 하이트 맵을 생성하는 Rust 기반 PBR 머티리얼 합성 프로젝트입니다. 포토 스캔 대비 극도로 작은 용량(수백 KB), 타일링 가능한 무한 해상도, 시드 기반 변형이 가능하며, Poly Haven 스캔과의 A/B 비교를 통한 자동 피팅 프리셋 라이브러리, 3D 솔리드 머티리얼, 이벤트 기반 지형 상태 변화 등 게임 엔진(Foreplay)과 함께 사용할 수 있는 다양한 기능을 제공합니다.