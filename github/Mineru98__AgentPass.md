---
Language: JavaScript
tags:
 - ChromeExtension
 - 홈택스
 - 전자세금계산서
 - 자동화
 - 간편인증
aliases:
 - AgentPass
 - 홈택스 자동화 확장
 - 세금계산서 발행 도우미
url: https://github.com/Mineru98/AgentPass
---
AgentPass는 홈택스에서 전자세금계산서 발행 과정의 반복 작업(간편인증, 사업자 전환, 발급 메뉴 이동, 인증서 암호 입력)을 버튼 3개로 자동화하는 Chrome 확장 프로그램입니다. Manifest V3 기반으로 빌드와 외부 라이브러리 없이 동작하며, 본인정보와 인증서 암호를 AES-GCM 256비트로 암호화 저장하고 최종 발급 등 중요한 결정은 사용자가 직접 수행하도록 설계되었습니다. AI 기능은 내장하지 않으며, 외부 AI 에이전트 Aside와 연동해 자료 분석 및 입력 보조를 지원할 수 있습니다.