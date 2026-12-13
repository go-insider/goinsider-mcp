# GoInsider MCP Server

[![Glama](https://glama.ai/mcp/connectors/kr.goinsider/goinsider/badges/score.svg)](https://glama.ai/mcp/connectors/kr.goinsider/goinsider)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://agent.goinsider.kr/mcp)
[![x402](https://img.shields.io/badge/x402%20v2-Base%20USDC-0052FF)](https://www.x402scan.com/server/a8d24522-9f58-4873-9e9d-7b9e71631c2c)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-green)](https://agent.goinsider.kr/openapi.json)

**One hosted MCP server for Korean (KRX / DART), US (SEC EDGAR), and Japanese (TSE / EDINET) equity filings, insider trades, ETF flows, Taiwan/Asia supply chain, and G7 macro intelligence.**

- **Remote MCP Endpoint (Free Trial / API Key / x402):** `https://agent.goinsider.kr/mcp`
- **Remote MCP Endpoint (OAuth 2.1 for Claude & ChatGPT):** `https://agent.goinsider.kr/mcp/oauth`
- **Glama Registry (Grade A):** https://glama.ai/mcp/connectors/kr.goinsider/goinsider
- **x402scan Explorer (12 Paid Endpoints):** https://www.x402scan.com/server/a8d24522-9f58-4873-9e9d-7b9e71631c2c
- **Developer Docs:** https://goinsider.kr/developers/agent
- **Pro API Keys (300 calls/day):** https://goinsider.kr/my/membership

> **Try immediately with zero signup, zero install, and zero wallet:** connect `https://agent.goinsider.kr/mcp` to get **3 free daily trial calls across all 11 paid research tools** (resets midnight KST), plus unlimited free `company.lookup` and `bonds.yield`.

---

## 5 Copy-Paste Prompts to Try Right Now

Paste any of these straight into Claude, ChatGPT, or Cursor after connecting `https://agent.goinsider.kr/mcp`:

1. **Cross-Border AI / Semiconductor Supply Chain + Insider Check**
   > *"Pull a full briefing on Samsung Electronics (`005930`, KR) and NVIDIA (`NVDA`, US), plus the latest Taiwan TWSE monthly revenue trend for TSMC (`2330`). Highlight any recent executive insider buying or selling."*
2. **Portfolio Disclosure Catch-Up Across 3 Markets (1 Call)**
   > *"Summarize the last 30 days of DART, SEC, and EDINET filings for my portfolio: `005930` (KRX), `NVDA` (US), and `7203` (JP)."*
3. **Multi-Signal Stock Discovery**
   > *"Screen KR, US, and JP equities where 2+ verifiable filing signals overlapped in the last 14 days using `signals.confluence`, and give me a `company.briefing` on the top bullish match."*
4. **Reverse ETF Exposure & Institutional Flows**
   > *"Which KR, US, and JP ETFs hold SK Hynix (`000660`, KR) or NVIDIA (`NVDA`, US), and which US ETFs saw the largest 3-month net inflows in SEC Form N-PORT?"*
5. **Supply-Chain Counterparty Graph**
   > *"Map the filing-backed upstream suppliers and downstream customers of Apple (`AAPL`, US) or Sony (`6758`, JP) over the past 3 years using `trade.graph`."*

### 한국어 바로 복붙 질문 예시
- *"삼성전자(`005930`) 최근 공시·내부자 거래·ETF 비중·공급망을 `company.briefing`으로 한 번에 브리핑해줘."*
- *"최근 14일간 한국·미국·일본에서 2개 이상 공시 시그널이 겹친 종목을 `signals.confluence`로 찾아줘."*
- *"대만 TSMC(`2330`) 포함 AI 반도체 월별 매출 추이와 한국 관세청 10대 테마 수출 데이터를 `supplychain.taiwan_revenue`로 정리해줘."*
- *"내 보유 종목 삼성전자(`005930`, KRX), 엔비디아(`NVDA`, US), 도요타(`7203`, JP) 최근 30일 공시를 `disclosures.summarize`로 요약해줘."*

---

## 30-Second Quick Start

### 1. Claude.ai Web / Mobile & ChatGPT Connectors

- **Option A — OAuth 2.1 (Recommended for Claude & ChatGPT):** add `https://agent.goinsider.kr/mcp/oauth` and sign in with your GoInsider account (Email, Google, or Naver). Signed-in Free accounts get **3 calls/day per account**; **Pro accounts** automatically unlock **300 calls/day** with zero API key setup.
- **Option B — Custom Connector (No Login / API Key URL):** set **Authentication: None** and paste:

```text
# Free trial (3 calls/day per IP across all paid data tools + unlimited free tools)
https://agent.goinsider.kr/mcp

# GoInsider Pro subscriber (300 calls/day — keep URL private)
https://agent.goinsider.kr/mcp?api_key=gi_live_YOUR_API_KEY
```

### 2. Claude Code

```bash
# Instant free trial (no key required)
claude mcp add --transport http goinsider https://agent.goinsider.kr/mcp

# With GoInsider Pro API key (300 calls/day)
claude mcp add --transport http goinsider https://agent.goinsider.kr/mcp \
  --header "Authorization: Bearer gi_live_YOUR_API_KEY"
```

### 3. Cursor / Claude Desktop (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "goinsider": {
      "url": "https://agent.goinsider.kr/mcp",
      "headers": {
        "X-API-Key": "gi_live_YOUR_API_KEY"
      }
    }
  }
}
```
*(Omit `"headers"` to use the 3/day free trial and unlimited free tools immediately.)*

### 4. Autonomous Agents (x402 v2 USDC on Base Mainnet)

No signup or API key required. Call any paid tool via MCP (`_meta["x402/payment"]`) or REST (`PAYMENT-SIGNATURE` header) using **x402 v2 (`exact` / EIP-3009)** with **USDC on Base Mainnet (`eip155:8453`)**:

- **Pay-per-call:** `0.05 USDC` per call (gasless EIP-3009 via Coinbase CDP Facilitator)
- **Prepaid Credits:** `POST /v1/credits/topup` (`1.00 USDC` → `20 credits`), then sign requests off-chain with `X-CREDIT-AUTH` (instant, zero on-chain latency, automatic refund on upstream errors)
- **Skip trial for direct x402 testing:** send header `X-Payment-Mode: x402` on `/mcp`

---

## Available Tools (15)

### Free (Unlimited, Subject to Per-IP Rate Limit)

| Tool | REST Endpoint | Description |
|---|---|---|
| `goinsider.capabilities` | `GET /.well-known/goinsider-capabilities.json` | Live pricing, auth modes, limits, and transport discovery metadata. |
| `company.lookup` | `POST /v1/company/lookup` | Resolve company names, tickers, and canonical IDs across KR (DART), US (SEC CIK), and JP (EDINET). |
| `bonds.yield` | `POST /v1/bonds/yield` | Compute YTM, duration, convexity, accrued interest, and dirty price from bond terms. |

### Paid Data Tools (3 Free MCP Trial Calls/Day · Included in Pro API Key · `0.05 USDC` x402 / 1 Credit)

| Tool | REST Endpoint | Description |
|---|---|---|
| `company.briefing` | `POST /v1/company/briefing` | One-shot 3-market company dossier: disclosures, insider/5% activity, catalysts, ETF holders, and supply chain. |
| `disclosures.summarize` | `POST /v1/disclosures/summarize` | Pre-generated KR (DART), US (SEC EDGAR), and JP (EDINET) disclosure summaries for up to 50 holdings. |
| `insider.activity` | `POST /v1/insider/activity` | Executive insider trades & >=5% ownership filings (SEC Form 4/13D/13G, DART, EDINET). |
| `signals.confluence` | `POST /v1/signals/confluence` | Rule-based 3-market screener finding companies where 2+ verifiable filing signals overlap (7/14/30d). |
| `company.catalysts` | `POST /v1/company/catalysts` | Deep regulatory dossier: 8-K events, gov contracts, bio/FDA trials, patents, lobbying, offerings, and subsidiaries. |
| `events.search` | `POST /v1/events/search` | Search unified KR/US/JP catalyst streams (8-K, bio/FDA, recalls, gov contracts, offerings). |
| `etf.exposure` | `POST /v1/etf/exposure` | Reverse ETF holdings for any KR/US/JP stock + top US ETF 3M SEC Form N-PORT inflows/outflows. |
| `trade.graph` | `POST /v1/trade/graph` | Filing-backed cross-border supplier-customer relationship graph with optional GLEIF parent rollups. |
| `supplychain.taiwan_revenue` | `POST /v1/supplychain/taiwan-revenue` | Taiwan TWSE/TPEx monthly tech revenue, 6-sector momentum, margins, dividends, insider transfers, and Korea customs exports. |
| `governance.profile` | `POST /v1/governance/profile` | Executive pay (DEF 14A / DART), AGM proxy votes (EDINET / N-PX), board/auditor fees, and subsidiaries. |
| `macro.snapshot` | `POST /v1/macro/snapshot` | G7 + Korea central bank rates, sovereign yields, CPI, GDP, EIA energy, OECD CLI, Korea customs, and UK FCA shorts. |

### Wallet Billing

| Tool | REST Endpoint | Description |
|---|---|---|
| `credits.topup` | `POST /v1/credits/topup` | Top up `20` prepaid wallet credits for `1.00 USDC` via x402 (wallet-bound; x402 only). |

---

## 한국어 요약

**GoInsider MCP 서버**는 한국(DART)·미국(SEC EDGAR)·일본(EDINET) 3개 시장의 공시, 내부자 거래, ETF 수급, 공급망, 대만 월별 매출, 거시경제 데이터를 제공하는 **원격 Streamable HTTP MCP / REST / A2A 게이트웨이**입니다.

- **무료 체험**: 별도 가입·결제 없이 `https://agent.goinsider.kr/mcp`만 연결하면 **유료 데이터 도구 11종 전체를 하루 3회 무료 체험**(매일 자정 KST 초기화)할 수 있고, `company.lookup`과 `bonds.yield`는 계속 무료입니다.
- **GoInsider Pro 회원**: [마이페이지](https://goinsider.kr/my/membership)에서 `gi_live_...` 키를 발급받으면 Claude.ai·ChatGPT 웹(`https://agent.goinsider.kr/mcp?api_key=...`), Claude Code, Cursor, REST에서 **일 300회** 추가 결제 없이 이용할 수 있습니다.
- **자율 AI 에이전트**: Base Mainnet **x402 v2 USDC** 건당 `0.05 USDC` 또는 `/v1/credits/topup`(`1.00 USDC` = 20크레딧) 선불 충전으로 계정 없이 바로 결제·호출할 수 있습니다.

---

## 日本語ガイド

**GoInsider MCP Server** は、韓国（DART）・米国（SEC EDGAR）・日本（EDINET）の3市場における適時開示、インサイダー取引、ETF保有比率、サプライチェーン、台湾月次売上、マクロ経済データを提供する **リモート Streamable HTTP MCP / REST / A2A ゲートウェイ** です。

- **無料トライアル**: `https://agent.goinsider.kr/mcp` を接続するだけで、有料データツール11種を**1日3回まで無料でお試し**いただけます（`company.lookup` と `bonds.yield` は常時無料）。
- **GoInsider Pro**: [メンバーシップページ](https://goinsider.kr/my/membership) で取得した `gi_live_...` キーを `X-API-Key` ヘッダーまたは `https://agent.goinsider.kr/mcp?api_key=...` に設定すると1日300回まで利用可能です。
- **自律型AIエージェント**: Base Mainnet の **x402 v2 USDC**（1回 `0.05 USDC` またはプリペイドクレジット）でアカウント不要のまま即時決済できます。

---

## Machine-Readable Discovery Endpoints

- MCP Streamable HTTP: `https://agent.goinsider.kr/mcp`
- MCP Server Card: `https://agent.goinsider.kr/.well-known/mcp/server-card.json`
- Capabilities JSON: `https://agent.goinsider.kr/.well-known/goinsider-capabilities.json`
- OpenAPI 3.1 (with `x-payment-info`): `https://agent.goinsider.kr/openapi.json`
- x402 Discovery Manifest: `https://agent.goinsider.kr/.well-known/x402`
- A2A Agent Card: `https://agent.goinsider.kr/.well-known/agent-card.json`
- Terms of Service: `https://agent.goinsider.kr/.well-known/tos`

## License

Documentation and registry metadata in this repository are licensed under MIT. Live API usage is subject to the [GoInsider Terms of Service](https://agent.goinsider.kr/.well-known/tos).
