# GoInsider MCP Server

[![Glama](https://glama.ai/mcp/connectors/kr.goinsider/goinsider/badges/score.svg)](https://glama.ai/mcp/connectors/kr.goinsider/goinsider)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://agent.goinsider.kr/mcp)
[![x402](https://img.shields.io/badge/x402%20v2-Base%20USDC-0052FF)](https://www.x402scan.com/server/a8d24522-9f58-4873-9e9d-7b9e71631c2c)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-green)](https://agent.goinsider.kr/openapi.json)

**One hosted MCP server for Korean (KRX / DART), US (SEC EDGAR), Japanese (TSE / EDINET), and Taiwanese (TWSE / TPEx) equity filings, insider trades, ETF flows, supply-chain nowcasts, country revenue exposure, bio patent cliffs, governance audits, and global macro intelligence.**

- **Remote MCP Endpoint (Free Trial / API Key / x402):** `https://agent.goinsider.kr/mcp`
- **Remote MCP Endpoint (OAuth 2.1 for Claude & ChatGPT):** `https://agent.goinsider.kr/mcp/oauth`
- **Glama Registry (Grade A):** https://glama.ai/mcp/connectors/kr.goinsider/goinsider
- **x402scan Explorer (17 Paid Endpoints):** https://www.x402scan.com/server/a8d24522-9f58-4873-9e9d-7b9e71631c2c
- **Developer Docs:** https://goinsider.kr/developers/agent
- **Pro API Keys (300 calls/day):** https://goinsider.kr/my/membership

> **Try immediately with zero signup, zero install, and zero wallet:** connect `https://agent.goinsider.kr/mcp` to get **3 free daily trial calls across all 16 paid research tools** (resets midnight KST), plus unlimited free `company.lookup` and `bonds.yield`.

---

## 5 Copy-Paste Prompts to Try Right Now

Paste any of these straight into Claude, ChatGPT, or Cursor after connecting `https://agent.goinsider.kr/mcp/oauth` (OAuth 2.1) or `https://agent.goinsider.kr/mcp`:

1. **Cross-Border AI / Semiconductor Supply-Chain Nowcast + Briefing**
   > *"Run a `supplychain.nowcast` and `company.briefing` on NVIDIA (`NVDA`, US) and Samsung Electronics (`005930`, KR), plus the latest Taiwan TWSE monthly revenue trend for TSMC (`2330`). Highlight any recent executive insider activity."*
2. **Portfolio Deep X-Ray Across 4 Markets (1 Call)**
   > *"Run `portfolio.deep_xray` and `disclosures.summarize` for my 4-market portfolio: `005930` (KR), `NVDA` (US), `7203` (JP), and `2330` (TW). Surface shared supply-chain bottlenecks and indirect regulatory/sanction risks."*
3. **Country Revenue Exposure & Tariff Policy Check**
   > *"Which KR, US, and JP listed companies have the highest reported revenue exposure to China (`CN`) or Vietnam (`VN`) using `exposure.country`, and what recent Federal Register tariff notices appear in `events.search`?"*
4. **Multi-Signal Stock Discovery & Governance Audit**
   > *"Screen KR, US, JP, and TW equities where 2+ verifiable filing signals overlapped in the last 14 days using `signals.confluence`, then run `governance.red_flags` on the top match."*
5. **Bio Patent Cliff & Reverse ETF Flows**
   > *"Show the largest upcoming Medicare `$`-at-risk patent cliffs and biosimilar challengers using `bio.loe_landscape`, and check top US ETF 3-month net inflows via `etf.exposure`."*

### 한국어 바로 복붙 질문 예시
- *"삼성전자(`005930`)와 엔비디아(`NVDA`)의 최근 공시·내부자 거래·ETF 비중·공급망 매출 나우캐스트를 `company.briefing`과 `supplychain.nowcast`로 정리해줘."*
- *"내 보유 종목 삼성전자(`005930`, KR), 엔비디아(`NVDA`, US), 도요타(`7203`, JP), TSMC(`2330`, TW)의 숨은 공급망 병목과 간접 리스크를 `portfolio.deep_xray`로 진단해줘."*
- *"최근 공시 기준 중국(`CN`) 또는 미국(`US`) 매출 비중이 높은 한국·미국·일본 상장사를 `exposure.country`로 찾아줘."*
- *"최근 14일간 한·미·일·대만에서 2개 이상 공시 시그널이 겹친 종목을 `signals.confluence`로 찾고 상위 종목을 `governance.red_flags`로 점검해줘."*

---

## 30-Second Quick Start

### 1. Claude.ai Web / Mobile & ChatGPT Connectors

- **Option A — OAuth 2.1 (Recommended for Claude & ChatGPT):** add `https://agent.goinsider.kr/mcp/oauth` and sign in with your GoInsider account (Email, Google, or Naver). Signed-in Free accounts get **3 calls/day per account** across all 16 paid data tools (19 read-only tools total); **Pro accounts** automatically unlock **300 calls/day** with zero API key setup.
- **Option B — Custom Connector (No Login / API Key URL):** set **Authentication: None** and paste:

```text
# Free trial (3 calls/day per IP across all 16 paid data tools + unlimited free tools)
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

## Available Tools (20)

### Free (Unlimited, Subject to Per-IP Rate Limit)

| Tool | REST Endpoint | Description |
|---|---|---|
| `goinsider.capabilities` | `GET /.well-known/goinsider-capabilities.json` | Live pricing, auth modes, limits, and transport discovery metadata. |
| `company.lookup` | `POST /v1/company/lookup` | Resolve company names, tickers, and canonical IDs across KR (DART), US (SEC CIK), JP (EDINET), and TW (TWSE/TPEx). |
| `bonds.yield` | `POST /v1/bonds/yield` | Compute YTM, duration, convexity, accrued interest, and dirty price from bond terms. |

### Paid Data Tools (3 Free MCP Trial Calls/Day · Included in Pro API Key · `0.05 USDC` x402 / 1 Credit)

| Tool | REST Endpoint | Description |
|---|---|---|
| `company.briefing` | `POST /v1/company/briefing` | One-shot KR/US/JP/TW company dossier: disclosures, insider/5% activity, catalysts, ETF holders, supply chain, a risk & regulatory snapshot, and revenue by country/region. |
| `disclosures.summarize` | `POST /v1/disclosures/summarize` | Pre-generated KR (DART), US (SEC EDGAR), and JP (EDINET) disclosure summaries plus TW (TWSE/TPEx MOPS) material announcements for up to 50 holdings. |
| `insider.activity` | `POST /v1/insider/activity` | Executive insider trades & >=5% ownership filings (SEC Form 4/13D/13G, DART, EDINET, TWSE/TPEx insider pre-transfers). |
| `signals.confluence` | `POST /v1/signals/confluence` | Rule-based KR/US/JP/TW screener finding companies where 2+ verifiable filing signals overlap (7/14/30d). |
| `company.catalysts` | `POST /v1/company/catalysts` | Deep regulatory dossier: 8-K events, offerings, gov contracts, bio/FDA trials & patent cliffs, CPSC/EU/UK recalls, EPA ECHO cases, sanctions checks, patents, lobbying, and subsidiaries. |
| `events.search` | `POST /v1/events/search` | Search unified KR/US/JP/TW catalyst streams (8-K, TWSE/TPEx material events, tender/activist, bio/FDA, NHTSA/CPSC/EU/UK recalls, Federal Register policy/tariffs, EPA ECHO, gov contracts, offerings). |
| `etf.exposure` | `POST /v1/etf/exposure` | Reverse ETF holdings (US N-PORT and JP EDINET ETFs) for any KR/US/JP/TW stock + top US ETF 3M SEC Form N-PORT inflows/outflows. |
| `exposure.country` | `POST /v1/exposure/country` | KR/US/JP listed companies ranked by the share of revenue their latest annual filing (SEC XBRL, DART XBRL, EDINET) attributes to one country, with basis and filing links. |
| `trade.graph` | `POST /v1/trade/graph` | Filing-backed cross-border supplier-customer relationship graph around a KR/US/JP/TW company with optional GLEIF parent rollups. |
| `supplychain.taiwan_revenue` | `POST /v1/supplychain/taiwan-revenue` | Taiwan TWSE/TPEx monthly tech revenue, 6-sector momentum, margins, dividends, insider transfers, and Korea customs exports. |
| `supplychain.nowcast` | `POST /v1/supplychain/nowcast` | East Asia supply-chain earnings nowcast: links Taiwan TWSE/TPEx supplier monthly QTD revenue acceleration and Korea customs exports to KR/US/JP/TW companies via filing trade graphs; core metrics use filing-backed links only, curated sector-bellwether proxies appear as a separate `bellwether_reference`. |
| `bio.loe_landscape` | `POST /v1/bio/loe-landscape` | Bio patent-cliff `$`-at-risk (FDA Orange/Purple Book LOE × CMS Medicare spending) and biosimilar/generic challenger landscape. |
| `governance.profile` | `POST /v1/governance/profile` | KR/US/JP executive pay (DEF 14A / DART), AGM proxy votes (EDINET / N-PX), board/auditor fees, subsidiaries, and UK Companies House corporate PSC links. |
| `governance.red_flags` | `POST /v1/governance/red-flags` | Cross-dataset governance & capital stress divergence audit (pay-vs-perf, buyback vs insider exit, pledge/CB/FTD overhang, NPS headcount, 13F/Form D/ADV). |
| `portfolio.deep_xray` | `POST /v1/portfolio/deep-xray` | 1-hop & 2-hop portfolio bottleneck overlap, indirect contagion risks (sanctions, CISA KEV, EPA, recalls, Bio LOE), and supply-chain nowcast across holdings. |
| `macro.snapshot` | `POST /v1/macro/snapshot` | KR/US/JP/EU/UK/CA/AU central bank rates, yields, CPI, GDP, Fed H.4.1/H.8, OFR MMF, NY Fed GSCPI/dealer positions, EIA energy & electricity, US TSA & EU-27 air traffic, CFTC disaggregated, BLS ECI/import price, OECD CLI, KR customs, and UK FCA/AU ASIC/FR AMF shorts. |

### Wallet Billing

| Tool | REST Endpoint | Description |
|---|---|---|
| `credits.topup` | `POST /v1/credits/topup` | Top up `20` prepaid wallet credits for `1.00 USDC` via x402 (wallet-bound; x402 only). |

---

## 한국어 요약

**GoInsider MCP 서버**는 한국(DART)·미국(SEC EDGAR)·일본(EDINET)·대만(TWSE/TPEx) 4개 시장의 공시, 내부자 거래, ETF 수급, 공급망 나우캐스트, 국가별 매출 노출, 바이오 특허 절벽, 지배구조 감사, 포트폴리오 X-Ray, 글로벌 거시경제 데이터를 제공하는 **원격 Streamable HTTP MCP / REST / A2A 게이트웨이**입니다.

- **OAuth 2.1 원클릭 연결 (Claude · ChatGPT)**: `https://agent.goinsider.kr/mcp/oauth`를 연결하고 GoInsider 계정으로 로그인하면 API 키 복사 없이 **읽기 전용 도구 19종**을 바로 사용할 수 있습니다(무료 계정 일 3회 · Pro 계정 일 300회).
- **무료 체험**: 별도 가입·결제 없이 `https://agent.goinsider.kr/mcp`만 연결하면 **유료 데이터 도구 16종 전체를 하루 3회 무료 체험**(매일 자정 KST 초기화)할 수 있고, `company.lookup`과 `bonds.yield`는 계속 무료입니다.
- **GoInsider Pro 회원**: [마이페이지](https://goinsider.kr/my/membership)에서 `gi_live_...` 키를 발급받으면 Claude.ai·ChatGPT 웹(`https://agent.goinsider.kr/mcp?api_key=...`), Claude Code, Cursor, REST에서 **일 300회** 추가 결제 없이 이용할 수 있습니다.
- **자율 AI 에이전트**: Base Mainnet **x402 v2 USDC** 건당 `0.05 USDC` 또는 `/v1/credits/topup`(`1.00 USDC` = 20크레딧) 선불 충전으로 계정 없이 바로 결제·호출할 수 있습니다.

---

## 日本語ガイド

**GoInsider MCP Server** は、韓国（DART）・米国（SEC EDGAR）・日本（EDINET）・台湾（TWSE/TPEx）の4市場における適時開示、インサイダー取引、ETF保有比率、サプライチェーン・ナウキャスト、国別売上エクスポージャー、バイオ特許崖、ガバナンス監査、ポートフォリオX-Ray、マクロ経済データを提供する **リモート Streamable HTTP MCP / REST / A2A ゲートウェイ** です。

- **OAuth 2.1（Claude・ChatGPT向け）**: `https://agent.goinsider.kr/mcp/oauth` を接続して GoInsider アカウントでログインすると、APIキー不要で**読み取り専用ツール19種**を利用できます（無料アカウント1日3回・Proアカウント1日300回）。
- **無料トライアル**: `https://agent.goinsider.kr/mcp` を接続するだけで、有料データツール16種を**1日3回まで無料でお試し**いただけます（`company.lookup` と `bonds.yield` は常時無料）。
- **GoInsider Pro**: [メンバーシップページ](https://goinsider.kr/my/membership) で取得した `gi_live_...` キーを `X-API-Key` ヘッダーまたは `https://agent.goinsider.kr/mcp?api_key=...` に設定すると1日300回まで利用可能です。
- **自律型AIエージェント**: Base Mainnet の **x402 v2 USDC**（1回 `0.05 USDC` またはプリペイドクレジット）でアカウント不要のまま即時決済できます。

---

## Machine-Readable Discovery Endpoints

- MCP Streamable HTTP (Public / Free Trial / API Key / x402): `https://agent.goinsider.kr/mcp`
- MCP Streamable HTTP (OAuth 2.1, 19 read-only tools): `https://agent.goinsider.kr/mcp/oauth`
- OAuth 2.1 Protected Resource Metadata (RFC 9728): `https://agent.goinsider.kr/.well-known/oauth-protected-resource/mcp/oauth`
- OAuth 2.1 Authorization Server Metadata (RFC 8414): `https://goinsider.kr/.well-known/oauth-authorization-server`
- MCP Server Card: `https://agent.goinsider.kr/.well-known/mcp/server-card.json`
- Capabilities JSON: `https://agent.goinsider.kr/.well-known/goinsider-capabilities.json`
- OpenAPI 3.1 (with `x-payment-info`): `https://agent.goinsider.kr/openapi.json`
- x402 Discovery Manifest: `https://agent.goinsider.kr/.well-known/x402`
- A2A Agent Card: `https://agent.goinsider.kr/.well-known/agent-card.json`
- LLMs.txt Routing Index: `https://goinsider.kr/llms.txt`
- Real-Time Disclosure Feeds (RSS / JSON Feed 1.1): `https://goinsider.kr/rss/disclosures.json`
- Terms of Service: `https://agent.goinsider.kr/.well-known/tos`

## License

Documentation and registry metadata in this repository are licensed under MIT. Live API usage is subject to the [GoInsider Terms of Service](https://agent.goinsider.kr/.well-known/tos).
