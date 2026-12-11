---
Language: Rust
tags:
 - Rust
 - Spring
 - Spring-Boot
 - 네이티브-빌드
 - 마이크로서비스
aliases:
 - spring-ultrafast
 - ultrafast
 - Ultrafast Maven Plugin
 - Ultrafast Gradle Plugin
url: https://github.com/rlaope/spring-ultrafast/blob/main/README.md
---
spring-ultrafast는 변경 없는 Spring Boot 애플리케이션을 빌드 플러그인 한 줄 교체만으로 네이티브 Rust 실행 파일로 변환하는 것을 목표로 하는 pre-alpha 단계의 프로젝트입니다. Spring Framework 7을 Rust로 재구현하여 IoC 컨테이너, AOP, 선언적 트랜잭션, MVC, WebFlux, WebSocket/STOMP, JDBC/R2DBC 등 22개 모듈을 컴파일 타임 매크로 기반 런타임으로 제공하며, 리플렉션과 프록시 대신 컴파일 시점에 빈 그래프와 어드바이스를 생성합니다. 이를 통해 JVM 대비 압도적으로 빠른 기동 시간(31.81ms vs 3,358ms)과 낮은 메모리 사용량(12.4MB vs 509.1MB)을 달성하고, 누락된 빈이나 순환 의존성 같은 오류를 컴파일 타임에 조기 발견할 수 있습니다. Spring의 공식 JUnit 테스트를 Rust로 포팅한 호환성 원장(ledger)과 PetClinic 차등 테스트를 통해 정확성을 검증하고 있습니다.