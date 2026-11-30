---
Language: Rust
tags:
 - WebAssembly
 - HWP
 - PDF변환
 - 브라우저
 - 문서변환
aliases:
 - rhwptopdf
 - HWP to PDF
 - 한글 PDF 변환기
url: https://github.com/sanguneo/rhwptopdf
---
rhwptopdf는 한컴 한글 문서(.hwp/.hwpx)를 브라우저 안에서 직접 PDF로 변환해 주는 Rust 기반 WebAssembly 라이브러리입니다. 설치나 서버 업로드 없이 오프라인에서 동작하며, 파일이 외부로 전송되지 않아 보안성이 높습니다. 글리프를 벡터 경로로 변환해 어떤 PDF 뷰어에서도 동일하게 보이는 multi-page PDF를 생성하며, 시스템 폰트를 우선 사용하고 미지원 시 번들 폰트로 폴백합니다.