---
Language: C++
tags:
 - GPU
 - NVMe
 - KVStore
 - CUDA
 - Ascend
aliases:
 - MFlashKV
 - MiniMax Flash KV
url: https://github.com/MiniMax-AI/MFlashKV/blob/main/README.md
---
MFlashKV는 가속기(GPU/NPU) 커널이 파일시스템을 우회하여 NVMe SSD의 4 KiB 블록을 직접 읽고 쓸 수 있게 하는 저수준 I/O 라이브러리입니다. NVIDIA CUDA(DOCA GPUNetIO 기반 RoCEv2)와 Ascend 950 AIV(UDMA/URMA) 두 가지 이니시에이터 백엔드를 동일한 디스크립터 인터페이스로 지원하며, SSD 호스트에서는 커널 모듈이 NVMe 컨트롤러를 독점 제어하여 큐와 데이터 슬롯을 노출합니다. 대용량 KV 캐시 저장 등 가속기와 스토리지 간 고성능 직접 데이터 경로가 필요한 환경에서 활용됩니다.