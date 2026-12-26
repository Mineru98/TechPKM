---
Language: Rust
tags:
 - PBR-textures
 - procedural-generation
 - rust
 - game-engine
 - simulation
aliases:
 - Matsynth
 - foreplay-matsynth
url: https://github.com/xirtus/Matsynth/blob/main/README.md
---
Matsynth는 사진 스캔 대신 수학적 시뮬레이션으로 포토페일리스틱 PBR 텍스처를 생성하는 Rust 프로젝트이다. 나무껍질의 균열, 바위의 풍화, 낙엽의 부패 등 표면이 형성된 과정을 물리적으로 모사하여 albedo, normal, roughness, height 맵으로 베이크하며, 스캔 대비 극도로 작은 용량(수백 KB)으로 어떤 해상도든 시드 기반의 타일링 가능한 결과를 만든다. 폴리헤이븐 스캔과의 A/B 비교 검증, 자동 프리셋 피팅, 지형·눈·카펫·스테인드글라스·이집트 부조 등 다양한 소재 엔진과 게임 이벤트에 반응해 일부만 재생성하는 동적 표면 기능도 제공한다.