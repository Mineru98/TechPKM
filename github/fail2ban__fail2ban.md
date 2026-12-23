---
Language: Python
tags:
 - 보안
 - 침입차단
 - 로그분석
 - 방화벽
 - fail2ban
aliases:
 - Fail2Ban
 - fail2ban-client
 - IP 밴 도구
url: https://github.com/fail2ban/fail2ban
---
Fail2Ban은 `/var/log/auth.log` 같은 로그 파일을 스캔하여 반복적인 인증 실패 시도를 일으키는 IP 주소를 자동으로 차단하는 보안 도구입니다. 시스템 방화벽 규칙을 갱신해 해당 IP의 신규 연결을 설정된 시간 동안 거부하며, sshd와 Apache 등 표준 로그를 기본 지원하고 사용자 정의 로그도 손쉽게 설정할 수 있습니다. Python 3.5 이상에서 동작하며 v0.10부터 IPv6 주소 매칭을 지원합니다.