# GoInsider MCP Server

[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://agent.goinsider.kr/mcp)
[![x402](https://img.shields.io/badge/x402%20v2-Base%20USDC-0052FF)](https://agent.goinsider.kr/.well-known/x402)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-green)](https://agent.goinsider.kr/openapi.json)

**Hosted remote MCP, REST, and A2A gateway for Korean (KRX / DART), US (SEC EDGAR), and Japanese (TSE / EDINET) equity intelligence.**

- **Remote MCP Endpoint (Streamable HTTP):** `https://agent.goinsider.kr/mcp`
- **REST OpenAPI 3.1:** `https://agent.goinsider.kr/openapi.json`
- **A2A Agent Card:** `https://agent.goinsider.kr/.well-known/agent-card.json`
- **x402 Discovery Manifest:** `https://agent.goinsider.kr/.well-known/x402`
- **Developer Docs:** https://goinsider.kr/developers/agent
- **Pro API Keys:** https://goinsider.kr/my/membership

> No local install required. Connect immediately and try **`company.lookup`** and **`bonds.yield`** for free — no API key and no crypto wallet needed.

---

## Quick Start

### 1. Claude Code

```bash
# Free tools (or x402 agents)
claude mcp add --transport http goinsider https://agent.goinsider.kr/mcp

# With GoInsider Pro API key (unlocks all 14 tools, up to 300 calls/day)
claude mcp add --transport http goinsider https://agent.goinsider.kr/mcp \
  --header "Authorization: Bearer gi_live_YOUR_API_KEY"
```

### 2. Cursor (`.cursor/mcp.json`)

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
*(Omit `"headers"` to use the free tools `company.lookup` and `bonds.yield` immediately.)*

### 3. Claude Desktop / Generic MCP Client

Add a remote Streamable HTTP connector pointing to `https://agent.goinsider.kr/mcp`, or pass `Authorization: Bearer gi_live_...` / `X-API-Key: gi_live_...` if you have a GoInsider Pro subscription.

### 4. Autonomous Agents (x402 v2 USDC on Base Mainnet)

No signup or API key required. Call any paid tool via MCP (`_meta["x402/payment"]`) or REST (`PAYMENT-SIGNATURE` header) using **x402 v2 (`exact` / EIP-3009)** with **USDC on Base Mainnet (`eip155:8453`)**:

- **Pay-per-call:** `0.05 USDC` per call (gasless EIP-3009 via Coinbase CDP Facilitator)
- **Prepaid Credits:** `POST /v1/credits/topup` (`1.00 USDC` → `20 credits`), then sign requests off-chain with `X-CREDIT-AUTH` (instant, zero on-chain latency, automatic refund on upstream errors)

---

## Available Tools (14)

### Free (No Auth Required)

| Tool | REST Endpoint | Description |
|---|---|---|
| `company.lookup` | `POST /v1/company/lookup` | Resolve company names, tickers, and regulatory IDs across KR (DART), US (SEC CIK), and JP (EDINET). |
| `bonds.yield` | `POST /v1/bonds/yield` | Compute YTM, duration, convexity, accrued interest, and dirty price from caller-supplied bond terms. |

### Paid (Included with GoInsider Pro API Key, or `0.05 USDC` via x402 / 1 Credit)

| Tool | REST Endpoint | Description |
|---|---|---|
| `company.briefing` | `POST /v1/company/briefing` | Full 3-market company dossier: profile, recent disclosures, insider activity, catalysts, and supply-chain links. |
| `disclosures.summarize` | `POST /v1/disclosures/summarize` | Pre-generated KR (DART), US (SEC EDGAR), and JP (EDINET) disclosure summaries for portfolio holdings. |
| `insider.activity` | `POST /v1/insider/activity` | Executive and major-shareholder insider buying/selling transactions (SEC Form 4, DART 5%/임원보고, EDINET 대량보유). |
| `signals.confluence` | `POST /v1/signals/confluence` | Multi-signal confluence screener combining insider buying, disclosure catalysts, and ETF/supply-chain overlap. |
| `company.catalysts` | `POST /v1/company/catalysts` | Upcoming and recent corporate catalysts (earnings, M&A, buybacks, governance events). |
| `events.search` | `POST /v1/events/search` | Search structured corporate events and filings across KR, US, and JP markets. |
| `etf.exposure` | `POST /v1/etf/exposure` | Look up which ETFs hold a stock (reverse ETF exposure) or inspect top ETF holdings. |
| `trade.graph` | `POST /v1/trade/graph` | Supply-chain customer/supplier relationship graph around a company or entity. |
| `supplychain.taiwan_revenue` | `POST /v1/supplychain/taiwan-revenue` | Taiwan monthly revenue tracker (TSMC, Foxconn, Quanta, etc.) for semiconductor/AI supply-chain read-throughs. |
| `governance.profile` | `POST /v1/governance/profile` | Ownership structure, major shareholders, and corporate governance profile. |
| `macro.snapshot` | `POST /v1/macro/snapshot` | Cross-market macro snapshot (rates, FX, indices, and yield curves across KR, US, JP, EU, UK, CA). |
| `credits.topup` | `POST /v1/credits/topup` | Top up `20` prepaid wallet credits for `1.00 USDC` via x402 (wallet-bound; x402 only). |

---

## Example Prompts

- *"Look up Samsung Electronics and NVIDIA identifiers using `company.lookup`."*
- *"Summarize the last 30 days of DART and SEC disclosures for `005930` (KRX) and `NVDA` (US)."*
- *"Show recent insider buying clusters in US and Korean equities with `signals.confluence`."*
- *"Pull Taiwan monthly semiconductor revenue trends for AI server suppliers using `supplychain.taiwan_revenue`."*

---

## 한국어 안내

**GoInsider MCP 서버**는 한국(DART)·미국(SEC EDGAR)·일본(EDINET) 3개 시장의 공시, 내부자 거래, 공급망, 대만 월별 매출, 거시경제 데이터를 제공하는 **원격 Streamable HTTP MCP / REST / A2A 게이트웨이**입니다.

- **무료 체험**: 별도 설치나 API 키 없이 `https://agent.goinsider.kr/mcp`를 연결하면 `company.lookup`(3국 종목/고유번호 검색)과 `bonds.yield`(채권 수익률 계산기)를 바로 무료로 호출할 수 있습니다.
- **GoInsider Pro 회원**: [마이페이지](https://goinsider.kr/my/membership)에서 `gi_live_...` API 키를 발급받아 `Authorization: Bearer` 또는 `X-API-Key` 헤더로 연결하면 14개 전체 도구를 추가 결제 없이(일 300회 공정 사용 한도) 이용할 수 있습니다.
- **자율 AI 에이전트**: 회원가입 없이 **Base Mainnet USDC(x402 v2)**로 건당 `0.05 USDC` 결제하거나 `/v1/credits/topup`(`1.00 USDC` = 20크레딧) 선불 충전 후 사용할 수 있습니다.
- **개발자 문서**: https://goinsider.kr/developers/agent

---

## 日本語ガイド

**GoInsider MCP Server** は、韓国（DART）・米国（SEC EDGAR）・日本（EDINET）の3市場における適時開示、インサイダー取引、サプライチェーン、台湾月次売上、マクロ経済データを提供する **リモート Streamable HTTP MCP / REST / A2A ゲートウェイ** です。

- **無料ツール**: `https://agent.goinsider.kr/mcp` に接続するだけで、`company.lookup` と `bonds.yield` を認証なしですぐに試せます。
- **GoInsider Pro APIキー**: [メンバーシップページ](https://goinsider.kr/my/membership) で取得した `gi_live_...` キーを `X-API-Key` または `Authorization: Bearer` ヘッダーに設定すると全ツールを利用できます。
- **自律型AIエージェント**: Base Mainnet 上の **x402 v2 USDC**（1回 `0.05 USDC` または `/v1/credits/topup` でプリペイドクレジット購入）でアカウント不要のまま即時利用可能です。

---

## Discovery & Machine-Readable Endpoints

- MCP Endpoint: `https://agent.goinsider.kr/mcp`
- MCP Server Card: `https://agent.goinsider.kr/.well-known/mcp/server-card.json`
- Capabilities JSON: `https://agent.goinsider.kr/.well-known/goinsider-capabilities.json`
- OpenAPI 3.1 (with `x-payment-info`): `https://agent.goinsider.kr/openapi.json`
- x402 Discovery Manifest: `https://agent.goinsider.kr/.well-known/x402`
- A2A Agent Card: `https://agent.goinsider.kr/.well-known/agent-card.json`
- Terms of Service: `https://agent.goinsider.kr/.well-known/tos`

## License

Documentation and registry metadata in this repository are licensed under MIT. Live API usage is subject to the [GoInsider Terms of Service](https://agent.goinsider.kr/.well-known/tos).
