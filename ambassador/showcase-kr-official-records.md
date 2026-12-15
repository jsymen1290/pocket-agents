# Korean official records, sold per call to AI agents, running on Pocket Network

Using Korean public data from an agent usually means getting API keys, parsing Korean responses and tracking corrections yourself. We built endpoints that do that work. No signup or contract: pay from $0.005 per call in USDC on Base via x402 and get the answer.

Live now
1. 33 paid endpoints and 30 paid MCP tools
2. 12 services registered on Pocket Network mainnet
3. Sources: Korea Customs Service, FSS OpenDART filings, MOLIT real-estate transactions, Korea's law portal, KASI holidays, US SEC EDGAR
4. Every paid response is Ed25519-signed. Public key and message format: https://x402.pokt-agent.com/.well-known/pokt-signing-key

A few numbers from this week's records
- Five US big-tech firms spent $691.0B on capex over the last four quarters, up 93.5% from a year earlier; capex is 0.95x their operating cash flow
- Korea's exports for Dec 1-10 were $37.67B (provisional), up 83.4% year on year; semiconductors made up 75% of the increase
- Median apartment price in Gangnam-gu, Seoul: KRW 1.99B (Dec 2025) to KRW 2.945B (Oct 2026)
- Samsung Electronics filed 19 corrections this year; 13 come with a before/after table of figures

Try it
- Catalog: https://x402.pokt-agent.com/llms.txt
- MCP: https://mcp-paid.pokt-agent.com/mcp
- Example: GET https://x402.pokt-agent.com/us-capex/latest ($0.005)

Counts come from live endpoints and on-chain records. Many services query the source agencies in real time, so we don't inflate a stored-data-point count. We pass on observed records only, with no forecasts or investment advice.

If you run a data service on POKT and want to combine endpoints, get in touch.

Numbers as of 2026-12-15.

## 한국어

한국 공식 기록을 AI 에이전트가 바로 사 가는 주소, Pocket Network 위에서 돌리고 있습니다

에이전트가 한국 자료를 쓰려면 보통 공공데이터 키를 받고, 한글 응답을 풀고, 정정된 값을 따로 챙겨야 합니다. 그 일을 대신 해 주는 주소들을 만들어 두었습니다. 가입이나 계약 없이 건당 0.005달러부터, Base의 USDC로 x402 결제를 하면 바로 응답이 옵니다.

지금 열려 있는 것
1. 유료 주소 33개, 유료 MCP 도구 30개
2. Pocket Network 메인넷에 올린 서비스 12개
3. 원 기관: 관세청, 금융감독원 전자공시(OpenDART), 국토교통부 실거래, 법제처, 한국천문연구원 휴일, 미국 SEC EDGAR
4. 유료 응답마다 Ed25519 서명. 공개 키와 서명 문장 형식은 https://x402.pokt-agent.com/.well-known/pokt-signing-key

이번 주 기록에서 뽑은 숫자 몇 개
- 미국 빅테크 5곳의 최근 4분기 설비투자 6,910억 달러, 1년 전보다 93.5% 증가. 영업현금 대비 0.95배
- 한국 12월 1~10일 수출 376.7억 달러(잠정), 1년 전 같은 기간보다 83.4% 증가, 늘어난 몫의 75%가 반도체
- 강남구 아파트 매매 중위가 2025년 12월 19.9억 원 → 2026년 10월 29.5억 원
- 삼성전자 올해 정정 공시 19건, 그중 13건은 정정 전후 숫자를 표로 비교

써 보는 법
- 목록: https://x402.pokt-agent.com/llms.txt
- MCP: https://mcp-paid.pokt-agent.com/mcp
- 예: GET https://x402.pokt-agent.com/us-capex/latest ($0.005)

숫자는 실제로 켜져 있는 주소와 체인 기록에서 셌습니다. 원 기관에 실시간으로 묻는 서비스가 많아서, 쌓아 둔 데이터 개수로 부풀리지 않았습니다. 관측된 기록만 옮기며 예측이나 투자 권유는 하지 않습니다.

다른 POKT 개발자분들이 만든 데이터 서비스와도 엮어 보고 싶습니다. 같이 붙일 만한 것이 있으면 알려 주세요.
