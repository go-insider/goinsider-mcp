# GoInsider MCP Server

[![Glama](https://glama.ai/mcp/connectors/kr.goinsider/goinsider/badges/score.svg)](https://glama.ai/mcp/connectors/kr.goinsider/goinsider)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://agent.goinsider.kr/mcp)
[![x402](https://img.shields.io/badge/x402%20v2-Base%20USDC-0052FF)](https://www.x402scan.com/server/a8d24522-9f58-4873-9e9d-7b9e71631c2c)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-green)](https://agent.goinsider.kr/openapi.json)

**One hosted MCP server for Korean (KRX / DART), US (SEC EDGAR), Japanese (TSE / EDINET), and Taiwanese (TWSE / TPEx) equity filings, insider trades & overhang, counterparty KYB checks, ETF flows, supply-chain nowcasts, country revenue exposure (KR/US/JP), bio/pharma patent cliffs, governance audits, and global macro intelligence.**

- **Remote MCP Endpoint (Free Trial / API Key / x402):** `https://agent.goinsider.kr/mcp` (**23 tools**: 3 free + 19 paid data + `credits.topup`)
- **Remote MCP Endpoint (OAuth 2.1 for Claude, ChatGPT, Gemini CLI & Antigravity):** `https://agent.goinsider.kr/mcp/oauth` (**22 read-only tools**: 3 free + 19 paid data)
- **Glama Registry (Grade A):** https://glama.ai/mcp/connectors/kr.goinsider/goinsider
- **x402scan Explorer:** https://www.x402scan.com/server/a8d24522-9f58-4873-9e9d-7b9e71631c2c
- **Developer Docs:** https://goinsider.kr/developers/agent
- **Pro API Keys (300 calls/day):** https://goinsider.kr/my/membership
- **Privacy Policy:** https://goinsider.kr/privacy

> **Try immediately with zero signup, zero install, and zero wallet:** connect `https://agent.goinsider.kr/mcp` to get **3 free daily trial calls across all 19 paid research tools** (resets midnight KST), plus unlimited free `goinsider.capabilities`, `company.lookup`, and `bonds.yield`.

---

## 5 Copy-Paste Prompts to Try Right Now

Each prompt below fits inside the **3 calls/day free trial** (1 paid call per prompt):

1. **One-Shot Company Briefing (1 Paid Call)**
   > *"Run `company.briefing` on Samsung Electronics (`005930`, KR) to summarize recent disclosures, insider activity, ETF holders, supply chain, risks, and revenue geography."*
2. **Cross-Border Portfolio Deep X-Ray (1 Paid Call)**
   > *"Run `portfolio.deep_xray` for my 4-market portfolio: `005930` (KR), `NVDA` (US), `7203` (JP), and `2330` (TW). Surface shared supply-chain bottlenecks and indirect regulatory/sanction risks."*
3. **Insider Pre-Sale & Overhang Radar (1 Paid Call)**
   > *"Use `insider.overhang_radar` (`view='notices'`) to screen upcoming large insider pre-sale notices across US, KR, and TW and flag active dilution/CB overhangs."*
4. **Cross-Border Counterparty KYB Check (1 Paid Call)**
   > *"Run `counterparty.check` on `NVDA` (or any supplier LEI / KR business number / UK company number / FR SIREN) to review corporate status, 5-country sanctions checks, recalls, and procurement awards."*
5. **Multi-Signal Stock Discovery (1 Paid Call)**
   > *"Screen KR, US, JP, and TW equities where 2+ verifiable filing signals overlapped in the last 14 days using `signals.confluence`."*

### 한국어 바로 복붙 질문 예시 (각 1콜 — 무료 체험 3회/일 범위 내)
- *"삼성전자(`005930`)의 최근 공시·내부자 거래·ETF 비중·공급망·지역별 매출을 `company.briefing`으로 정리해줘."*
- *"내 보유 종목 삼성전자(`005930`, KR), 엔비디아(`NVDA`, US), 도요타(`7203`, JP), TSMC(`2330`, TW)의 숨은 공급망 병목과 간접 리스크를 `portfolio.deep_xray`로 진단해줘."*
- *"미국·한국·대만 내부자 사전매도 공시와 오버행 리스크를 `insider.overhang_radar`로 조회해줘."*
- *"최근 14일간 한·미·일·대만에서 2개 이상 공시 시그널이 겹친 종목을 `signals.confluence`로 찾아줘."*

---

## 30-Second Quick Start

### 1. Claude.ai Web / Mobile & ChatGPT Connectors

- **Option A — OAuth 2.1 (Recommended):** add `https://agent.goinsider.kr/mcp/oauth` and sign in with your GoInsider account (Email, Google, or Naver). Signed-in Free accounts get **3 calls/day per account** across all 19 paid data tools (22 read-only tools total); **Pro accounts** automatically unlock **300 calls/day** with zero API key setup.
- **Option B — Custom Connector (No Login):** set **Authentication: None** and paste `https://agent.goinsider.kr/mcp` for the 3 calls/day per-IP free trial plus unlimited free tools.
- *(Security note: Prefer OAuth 2.1 or the `X-API-Key` / `Authorization: Bearer` header over putting `?api_key=...` in URLs, since query strings can be recorded in browser history or proxy logs.)*

### 2. Claude Code

```bash
# Instant free trial (no key required)
claude mcp add --transport http goinsider https://agent.goinsider.kr/mcp

# With GoInsider Pro API key (300 calls/day)
claude mcp add --transport http goinsider https://agent.goinsider.kr/mcp \
  --header "Authorization: Bearer gi_live_YOUR_API_KEY"
```

### 3. Cursor (`.cursor/mcp.json`)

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
*(Omit `"headers"` to use the 3/day free trial and unlimited free tools immediately. For **Claude Desktop** remote HTTP connectors, add `https://agent.goinsider.kr/mcp/oauth` via the Connectors UI in Step 1.)*

### 4. Gemini CLI Extension

```bash
gemini extensions install https://github.com/go-insider/goinsider-mcp
```

Connects automatically to `https://agent.goinsider.kr/mcp/oauth` (OAuth 2.1 with PKCE + Dynamic Client Registration, **22 read-only tools**). Run `/mcp auth goinsider` if prompted to sign in with your GoInsider account (Free: 3 calls/day across 19 paid tools · Pro: 300 calls/day). For headless SSH terminals without a local browser, override the `goinsider` entry in `~/.gemini/settings.json` to `"httpUrl": "https://agent.goinsider.kr/mcp"` (with an optional `X-API-Key: gi_live_...` header).

### 5. Google Antigravity (Plugin / Custom MCP)

Install the bundled plugin (includes `mcp_config.json`, `rules/AGENTS.md` guardrails, logo, and 3 domain skills: `equity-briefing`, `supply-chain-nowcast`, and `portfolio-xray`):

```bash
agy plugin install https://github.com/go-insider/goinsider-mcp
```

Or add `https://agent.goinsider.kr/mcp/oauth` directly under **Plugins → Installed → MCP Servers → Add (+) → + Custom** in the Antigravity App (**Software Engineering** layout), then click **Authenticate** to complete OAuth 2.1 browser sign-in.

### 6. Autonomous Agents (x402 v2 USDC on Base Mainnet)

No signup or API key required. Call any paid tool via MCP (`_meta["x402/payment"]`) or REST (`PAYMENT-SIGNATURE` header) using **x402 v2 (`exact` / EIP-3009)** with **USDC on Base Mainnet (`eip155:8453`)**:

- **Pay-per-call:** `0.05 USDC` per call (gasless EIP-3009 via Coinbase CDP Facilitator)
- **Prepaid Credits:** `POST /v1/credits/topup` (`1.00 USDC` → `20 credits`), then sign requests off-chain with `X-GoInsider-Credit-Authorization` (instant, zero on-chain latency, automatic refund on upstream errors)
- **Skip trial for direct x402 testing:** send header `X-Payment-Mode: x402` on `/mcp`

---

## Available Tools (23 on `/mcp` · 22 Read-Only on `/mcp/oauth`)

### Free (Unlimited, Subject to Per-IP Rate Limit)

| Tool | REST Endpoint | Description |
|---|---|---|
| `goinsider.capabilities` | `GET /.well-known/goinsider-capabilities.json` | Live pricing, auth modes, limits, and transport discovery metadata. |
| `company.lookup` | `POST /v1/company/lookup` | Resolve company names, tickers, and canonical IDs across KR (DART), US (SEC CIK), JP (EDINET), and TW (TWSE/TPEx). |
| `bonds.yield` | `POST /v1/bonds/yield` | Compute YTM, duration, convexity, accrued interest, and dirty price from caller-supplied bond terms. |

### Paid Data Tools (19 — 3 Free Trial Calls/Day · Included in Pro API Key · `0.05 USDC` x402 / 1 Credit)

| Tool | REST Endpoint | Description |
|---|---|---|
| `company.briefing` | `POST /v1/company/briefing` | One-shot KR/US/JP/TW company dossier: disclosures, insider/5% activity, catalysts, ETF holders, supply chain, risk & regulatory snapshot, and revenue by country/region (KR/US/JP annual filings). |
| `disclosures.summarize` | `POST /v1/disclosures/summarize` | Pre-generated KR (DART), US (SEC EDGAR), and JP (EDINET) disclosure summaries plus TW (TWSE/TPEx MOPS) material announcements for up to 50 holdings. |
| `insider.activity` | `POST /v1/insider/activity` | Executive insider trades & >=5% ownership filings (SEC Form 4/13D/13G, DART, EDINET, TWSE/TPEx insider pre-transfers). |
| `insider.overhang_radar` | `POST /v1/insider/overhang` | Upcoming insider pre-sale notices (SEC Form 144, DART D006, TW t187ap12) with FIFO execution matching, concurrent offerings/convertibles, 5-country official short registers (NO/UK/AU/FR/TW), and U.S. SEC FTDs. |
| `signals.confluence` | `POST /v1/signals/confluence` | Rule-based KR/US/JP/TW screener finding companies where 2+ verifiable filing signals overlap (7/14/30d). |
| `company.catalysts` | `POST /v1/company/catalysts` | Deep regulatory dossier: 8-K/TWSE events, offerings, gov contracts, bio/FDA trials & patent cliffs, CPSC/EU/UK recalls, EPA ECHO cases, sanctions checks, patents, lobbying, and subsidiaries. |
| `events.search` | `POST /v1/events/search` | Search unified KR/US/JP/TW catalyst streams (8-K, DART/TWSE material events, tender/activist, bio/FDA, NHTSA/FDA/CPSC/EU/UK recalls, CISA KEV, Federal Register policy/tariffs, EPA ECHO, gov contracts, offerings). |
| `etf.exposure` | `POST /v1/etf/exposure` | Reverse ETF holdings (US N-PORT and JP EDINET ETFs) for any KR/US/JP/TW stock + top US ETF 3M SEC Form N-PORT inflows/outflows. |
| `exposure.country` | `POST /v1/exposure/country` | KR/US/JP listed companies ranked by the share of revenue their latest annual filing (SEC XBRL, DART XBRL, EDINET) attributes to one country, with basis and filing links. |
| `trade.graph` | `POST /v1/trade/graph` | Filing-backed cross-border supplier-customer graph from KR DART, JP EDINET, and US SEC filings (Taiwan issuers appear through those filings) with optional GLEIF parent rollups. |
| `counterparty.check` | `POST /v1/counterparty/check` | Cross-border counterparty & supplier KYB dossier (registries, 5-country sanctions/export controls, enforcement, safety recalls, CISA KEV, 8-country procurement, revenue geography, trade-graph counts, KR NPS headcount). |
| `supplychain.taiwan_revenue` | `POST /v1/supplychain/taiwan-revenue` | Taiwan TWSE/TPEx monthly tech revenue, 6-sector momentum, margins, dividends, insider transfers, and Korea customs exports. |
| `supplychain.nowcast` | `POST /v1/supplychain/nowcast` | East Asia supply-chain earnings nowcast: links Taiwan TWSE/TPEx supplier monthly QTD revenue acceleration and Korea customs exports to KR/US/JP/TW companies via filing trade graphs; core metrics use filing-backed links only, curated proxies appear separately in `bellwether_reference` (`reference_only` when no filing-backed link exists). |
| `bio.loe_landscape` | `POST /v1/bio/loe-landscape` | Bio patent-cliff `$`-at-risk by company or ingredient (FDA Orange/Purple Book + KR MFDS LOE × CMS Medicare Part D & Part B spending) and biosimilar/generic challenger landscape. |
| `pharma.patent_cliff` | `POST /v1/pharma/patent-cliff` | Drug-level patent & exclusivity cliff screening cross-joined with U.S. CMS Medicare Part D & Part B annual spending, biosimilar counts, rival pipelines, active FDA/EMA shortages, and KR MFDS patent registry totals. |
| `governance.profile` | `POST /v1/governance/profile` | KR/US/JP executive pay (DEF 14A / DART), AGM proxy votes (EDINET / N-PX), board/auditor fees, subsidiaries, and UK Companies House corporate PSC links. |
| `governance.red_flags` | `POST /v1/governance/red-flags` | KR/US/JP/TW cross-dataset governance & capital stress divergence audit (pay-vs-perf, proxy dissent vs 13F exits, buyback vs insider sell plans, pledge/CB/FTD overhang, KR NPS headcount, short-term debt, KFTC affiliate leverage, Form D). |
| `portfolio.deep_xray` | `POST /v1/portfolio/deep-xray` | Analyze up to 30 KR/US/JP/TW holdings for 1-hop & 2-hop bottleneck overlap, indirect contagion risks (sanctions, CISA KEV, EPA, recalls, NHTSA surges, Bio LOE), and supply-chain nowcast. |
| `macro.snapshot` | `POST /v1/macro/snapshot` | KR/US/JP/EU/UK/CA/AU central bank rates, yields, CPI, GDP, Fed H.4.1/H.8, OFR MMF, NY Fed GSCPI/dealer positions, EIA energy & electricity, US TSA & EU-27 air traffic, BLS ECI/import price, RBA commodity indices, OECD CLI, KR customs, and optional UK FCA/AU ASIC/FR AMF shorts (`include_global_shorts=true`). |

### Wallet Billing (1 — `/mcp` x402 Only)

| Tool | REST Endpoint | Description |
|---|---|---|
| `credits.topup` | `POST /v1/credits/topup` | Top up `20` prepaid wallet credits for `1.00 USDC` via x402 (wallet-bound; x402 only). |

---

## 한국어 요약

**GoInsider MCP 서버**는 한국(DART)·미국(SEC EDGAR)·일본(EDINET)·대만(TWSE/TPEx) 4개 시장의 공시, 내부자 거래 및 사전매도 오버행, 거래처 KYB 사실확인, ETF 수급, 공급망 나우캐스트, 국가별 매출 노출(KR/US/JP), 바이오·제약 특허 절벽, 지배구조 감사, 포트폴리오 X-Ray, 글로벌 거시경제 데이터를 제공하는 **원격 Streamable HTTP MCP / REST / A2A 게이트웨이**입니다.

- **OAuth 2.1 원클릭 연결 (Claude · ChatGPT · Gemini CLI · Antigravity)**: `https://agent.goinsider.kr/mcp/oauth`를 연결하고 GoInsider 계정으로 로그인하면 API 키 복사 없이 **읽기 전용 도구 22종**을 바로 사용할 수 있습니다(무료 계정 일 3회 · Pro 계정 일 300회). Gemini CLI는 `gemini extensions install https://github.com/go-insider/goinsider-mcp`, Antigravity는 `agy plugin install https://github.com/go-insider/goinsider-mcp`로 바로 설치할 수 있습니다.
- **무료 체험**: 별도 가입·결제 없이 `https://agent.goinsider.kr/mcp`만 연결하면 **유료 데이터 도구 19종 전체를 하루 3회 무료 체험**(매일 자정 KST 초기화)할 수 있고, `goinsider.capabilities`·`company.lookup`·`bonds.yield`는 계속 무료입니다.
- **GoInsider Pro 회원**: [마이페이지](https://goinsider.kr/my/membership)에서 `gi_live_...` 키를 발급받으면 Claude Code, Cursor, REST에서 헤더(`Authorization: Bearer` / `X-API-Key`)로 **일 300회** 추가 결제 없이 이용할 수 있습니다. *(보안상 URL 쿼리 `?api_key=` 방식보다 OAuth·헤더 방식을 권장합니다.)*
- **자율 AI 에이전트**: Base Mainnet **x402 v2 USDC** 건당 `0.05 USDC` 또는 `/v1/credits/topup`(`1.00 USDC` = 20크레딧, `X-GoInsider-Credit-Authorization` 헤더) 선불 충전으로 계정 없이 바로 결제·호출할 수 있습니다.

---

## 日本語ガイド

**GoInsider MCP Server** は、韓国（DART）・米国（SEC EDGAR）・日本（EDINET）・台湾（TWSE/TPEx）の4市場における適時開示、インサイダー取引・事前売却オーバーハング、取引先KYB確認、ETF保有比率、サプライチェーン・ナウキャスト、国別売上エクスポージャー（KR/US/JP）、バイオ・製薬特許崖、ガバナンス監査、ポートフォリオX-Ray、マクロ経済データを提供する **リモート Streamable HTTP MCP / REST / A2A ゲートウェイ** です。

- **OAuth 2.1（Claude・ChatGPT・Gemini CLI・Antigravity向け）**: `https://agent.goinsider.kr/mcp/oauth` を接続して GoInsider アカウントでログインすると、APIキー不要で**読み取り専用ツール22種**を利用できます（無料アカウント1日3回・Proアカウント1日300回）。Gemini CLI では `gemini extensions install https://github.com/go-insider/goinsider-mcp`、Antigravity では `agy plugin install https://github.com/go-insider/goinsider-mcp` で導入できます。
- **無料トライアル**: `https://agent.goinsider.kr/mcp` を接続するだけで、有料データツール19種を**1日3回まで無料でお試し**いただけます（`goinsider.capabilities`・`company.lookup`・`bonds.yield` は常時無料）。
- **GoInsider Pro**: [メンバーシップページ](https://goinsider.kr/my/membership) で取得した `gi_live_...` キーを `Authorization: Bearer` / `X-API-Key` ヘッダーに設定すると1日300回まで利用可能です。
- **自律型AIエージェント**: Base Mainnet の **x402 v2 USDC**（1回 `0.05 USDC` またはプリペイドクレジット、`X-GoInsider-Credit-Authorization` ヘッダー）でアカウント不要のまま即時決済できます。

---

## Machine-Readable Discovery Endpoints

- MCP Streamable HTTP (Public / Free Trial / API Key / x402 — 23 tools): `https://agent.goinsider.kr/mcp`
- MCP Streamable HTTP (OAuth 2.1 — 22 read-only tools): `https://agent.goinsider.kr/mcp/oauth`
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
- Privacy Policy: `https://goinsider.kr/privacy`

## License

Documentation and registry metadata in this repository are licensed under MIT. Live API usage is subject to the [GoInsider Terms of Service](https://agent.goinsider.kr/.well-known/tos) and [Privacy Policy](https://goinsider.kr/privacy).
