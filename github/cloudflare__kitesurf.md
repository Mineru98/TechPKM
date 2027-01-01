---
Language: Rust
tags:
 - browser-engine
 - cloudflare-workers
 - webassembly
 - cdp
 - puppeteer
aliases:
 - Kitesurf
 - 키트서프
 - Cloudflare 브라우저 엔진
url: https://github.com/cloudflare/kitesurf
---
Kitesurf는 Cloudflare Workers에서 실행되는 실험적 브라우저 엔진입니다. Chrome이나 브라우저 컨테이너 없이 HTML 파싱, CSS 적용, 페이지 JavaScript 실행, 스크린샷 렌더링을 수행하며, Chrome DevTools Protocol(CDP)을 지원하여 Puppeteer, Playwright 같은 CDP 클라이언트와 연동할 수 있습니다. Rust 기반 프로젝트(Blitz, Stylo, Boa 등)와 WebAssembly를 결합해 로컬 Docker 환경이나 Cloudflare 배포 환경에서 경량 브라우징 및 자동화 기능을 제공합니다.