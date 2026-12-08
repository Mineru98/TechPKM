---
Language: TypeScript
tags:
 - terminal
 - remote-access
 - e2e-encryption
 - mesh-network
 - pwa
aliases:
 - Doriterm
 - doriface-host
 - doriterm
url: https://github.com/sisyphuslabs/doriterm/blob/dev/README.md
---
Doriterm은 여러분이 소유한 모든 기기의 터미널과 코딩 에이전트를 브라우저 탭, 휴대폰, 데스크톱 앱에서 하나의 워크스페이스로 사용할 수 있게 해주는 프로젝트입니다. 호스트 머신들은 Noise 기반 종단 간 암호화 메시로 연결되며, 릴레이는 암호문만 전달하고 세션 키를 가질 수 없습니다. CPace로 보호되는 8자리 페어링 코드, Ed25519 서명 멤버십 레코드 기반의 머신 메시, Ghostty의 libghostty-vt를 WebAssembly로 컴파일한 실제 터미널 렌더링이 특징입니다.