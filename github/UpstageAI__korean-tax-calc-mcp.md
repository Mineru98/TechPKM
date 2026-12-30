---
Language: Python
tags:
 - MCP
 - 한국세금
 - 법인세
 - AI에이전트
 - 세무조정
aliases:
 - korean-tax-calc-mcp
 - 한국 세금 계산 MCP
 - Korea Tax Calculator MCP
url: https://github.com/UpstageAI/korean-tax-calc-mcp
---
korean-tax-calc-mcp는 AI 에이전트가 한국 세금(법인세·소득세·부가가치세·원천세·국제조세·상속증여세 등)을 추정이 아닌 코드로 정확히 계산하도록 돕는 MCP 서버입니다. 2016–2026년 세율·한도 연도표를 기반으로 계산하며, 모든 결과에 근거 조문을 붙이고 법정서식 검토용 엑셀로 내보낼 수 있습니다. `find_tool`을 통해 한국어·영어로 도구를 찾을 수 있으며, 조문·해석 조회를 담당하는 짝 서버 korean-tax-mcp와 함께 사용하면 근거 찾기부터 계산, 서식 작성까지 하나의 대화에서 이어집니다.