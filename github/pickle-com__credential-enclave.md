---
Language: Rust
tags:
 - aws-nitro-enclave
 - credential-management
 - security
 - attestation
 - egress-policy
aliases:
 - credential-enclave
 - Pickle Credential Enclave
 - Nitro Enclave Credential Node
url: https://github.com/pickle-com/credential-enclave
---
credential-enclave는 Pickle 계정의 자격 증명을 AWS Nitro Enclave 내부에서 보관하고 사용하는 노드 프로그램과, Pickle 앱이 기기 측에서 실행하는 동일 프로토콜의 보안 프로그램을 담은 저장소입니다. 노드는 사용자 키를 최대 30일 동안만 메모리에 보관하며 자격 증명의 발급·사용·해제마다 S3 Object Lock 기반 로그 항목을 먼저 기록하고, Nitro 어테스테이션과 재현 가능한 빌드 측정값, Sigstore 투명성 로그 기반 공개 빌드 증명을 통해 누구나 실행 코드의 정체성을 검증할 수 있습니다. 또한 타입 시스템과 폐쇄형 시크릿 접근 목록 등 출구(egress) 정책으로 비밀값이 노드 밖으로 새어 나가지 않음을 소스 수준에서 보장합니다.