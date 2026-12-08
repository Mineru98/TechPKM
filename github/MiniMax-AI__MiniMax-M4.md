---
Language: Python
tags:
 - LLM
 - MoE
 - 멀티모달
 - 오픈웨이트
 - 강화학습
aliases:
 - MiniMax M4
 - MiniMax-M4
 - 미니맥스 M4
url: https://github.com/MiniMax-AI/MiniMax-M4
---
MiniMax-M4는 2.74T 전체 파라미터와 토큰당 66B 활성 파라미터, 1M 토큰 컨텍스트 윈도우를 갖춘 오픈웨이트 네이티브 멀티모달 Mixture-of-Experts(MoE) 모델이다. 모델-시스템 공동 설계를 통해 컴퓨트 효율을 극대화하고, MiniMax Sparse Attention 2(MSA2)와 MFlashKV를 도입해 KV 캐시를 SSD로 오프로드하여 HBM 용량 제약을 완화한다. 멀티 클러스터 확장과 다중 교사 온폴리시 증류(MOPD)를 통해 강화학습 컴퓨트를 확장하였으며, 장기 코딩 및 에이전틱 작업에서 오픈웨이트 모델의 최신 성능을 보여주고 높은 추론 효율성을 제공한다.