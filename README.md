# CryptoMarkets: crypto exchange listings API and MCP server

English | [简体中文](README.zh-CN.md)

[![CryptoMarkets MCP connector](https://glama.ai/mcp/connectors/cc.cryptomarkets/exchange-listings/badges/score.svg)](https://glama.ai/mcp/connectors/cc.cryptomarkets/exchange-listings)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-cryptomarkets-cc-crypto-listings-api-b32169b2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-cryptomarkets-cc-crypto-listings-api-b32169b2)

Free, no key. Listings, delistings, warnings and other notices announced by crypto exchanges
(Binance, OKX, Bybit, Bitget, MEXC, KuCoin, Upbit, Bithumb, Coinbase, Kraken and others),
read from the exchanges' own announcement pages by [cryptomarkets.cc](https://cryptomarkets.cc),
with a listing history back to 2017.

Every item carries the exchange, the event (listing, delisting or warning), the market
(spot, futures, margin, convert, tradfi), the tickers named in the announcement, the time it
takes effect when the exchange states it, the publication time (UTC), the measured delay until
CryptoMarkets read it, and a link to the exchange's own announcement.

## JSON API

```
GET https://cryptomarkets.cc/v1/listings
```

No key, no sign-up, CORS open. The last 30 days, rebuilt at most every 30 minutes.
Field reference and terms: <https://cryptomarkets.cc/developers>

A free API key (sign in on the site, then make it at https://cryptomarkets.cc/developers#key) returns data rebuilt within a minute of a new exchange announcement. Send it as a header: Authorization: Bearer YOUR_KEY. The MCP server takes the same header. Without a key everything works as before. Every answer says which data it is: the `tier` field of the JSON (`open` or `key`) and the `X-API-Tier` response header, which is also on a 304 answer.

The other exchange notices (deposits and withdrawals suspended or resumed, network upgrades, token swaps, futures rule changes, splits and dividends of tokenized stocks, risk tags and zones, pre-market trading, collateral changes): `GET https://cryptomarkets.cc/v1/notices`

```bash
curl -s https://cryptomarkets.cc/v1/listings | jq '.items[0]'
```

Filters (optional query parameters): `exchange` (an exchange id such as `binance`), `asset` (a ticker), `event` (`listing`, `delisting`, `warning`), `market` (`spot`, `futures`, `margin`, `convert`, `tradfi`), `days` (1 to 30), `limit`, `upcoming=true`. A wrong value answers 400 with a JSON body that lists the allowed values.

```bash
curl -s "https://cryptomarkets.cc/v1/listings?exchange=binance&event=delisting&days=7" | jq '.matched, .items[].title'
```

How each line is made (sources, rules, corrections): <https://cryptomarkets.cc/methodology>

Which exchanges list a coin (the public pair lists of 12 exchanges: spot quote currencies and
perpetual contracts per exchange): `GET https://cryptomarkets.cc/v1/markets/<ticker>`

```bash
curl -s https://cryptomarkets.cc/v1/markets/pepe | jq '.exchanges[] | {id, spot, perp}'
```

Listing history back to 2017 (a one-time backfill of the exchanges' announcements; every answer says how far back each exchange goes):
`GET https://cryptomarkets.cc/v1/listings/history?asset=LUNA` or `?exchange=binance&event=delisting&year=2023`

Risk-tag lists rebuilt from archived notices (Binance Monitoring Tag, Upbit and Bithumb investment warnings, MEXC zones), with what happened to the tagged coins: `GET https://cryptomarkets.cc/v1/notices/rosters`

Perpetual futures markets that appear on or leave derivatives venues: `GET https://cryptomarkets.cc/v1/perps`

OpenAPI 3.1 description of every endpoint: <https://cryptomarkets.cc/openapi.json>

## MCP server (for AI agents)

A remote Model Context Protocol server, Streamable HTTP, no key:

```
https://cryptomarkets.cc/mcp
```

Listed in the official MCP Registry as `cc.cryptomarkets/exchange-listings`.

Tools:

| Tool | What it answers |
|---|---|
| `crypto_listings` | What exchanges listed, delisted or flagged (filters: event, exchange, asset, market, upcoming, days); with `history: true` or `year`, the archived announcements back to 2017 |
| `exchange_announcements` | The newest official notices of an exchange (listing, delisting, maintenance, product) |
| `exchange_notices` | Wallet suspensions, network upgrades and token swaps, futures rule changes, stock corporate actions, risk tags and zones, pre-market trading, collateral changes (filters: kind, exchange, asset, days) |
| `asset_markets` | Which exchanges list a coin: spot quotes and perpetual contracts from the exchanges' public pair lists (input: asset) |
| `perp_markets` | Perpetual futures markets listed or delisted on derivatives venues (filters: venue, event, asset, days) |
| `exchange_stats` | Per exchange: notice counts and medians, each with its sample size |
| `glossary_term` | What a term in an exchange notice means (Monitoring Tag, investment warning, assessment zone and others), with sources |
| `agent_directory` | Keyless crypto MCP servers and APIs, with the date each last answered |

### Install as a plugin or extension

**Claude Code plugin** (the MCP server plus a skill that knows the tools):

```
/plugin marketplace add cryptomarkets-cc/crypto-listings-api
/plugin install crypto-listings@cryptomarkets
```

**Gemini CLI extension:**

```bash
gemini extensions install https://github.com/cryptomarkets-cc/crypto-listings-api
```

### Connect from your client

One URL for every client, no key and no sign-in: `https://cryptomarkets.cc/mcp` (Streamable HTTP). Each snippet below follows the
client's own documentation as read on 2026-12-10. A client that is not listed takes the same URL wherever it asks for a
remote (HTTP) MCP server.

**Claude Code**

```bash
claude mcp add --transport http cryptomarkets https://cryptomarkets.cc/mcp
```

**Claude (desktop and web):** Customize > Connectors > Add custom connector, paste the URL, choose "No sign-in".

**ChatGPT (developer mode):** Add custom MCP server, paste the URL, Authentication "No authentication".

**Cursor** (`~/.cursor/mcp.json`), **LM Studio** (Program > Install > Edit mcp.json), **Trae** (MCP settings, add manually),
**Kiro** (`~/.kiro/settings/mcp.json`), **Warp** (`~/.warp/.mcp.json`), **JetBrains AI Assistant** (Settings > Tools > AI Assistant >
Model Context Protocol > Add > HTTP), **JetBrains Junie** (`~/.junie/mcp/mcp.json`), **Coze / 扣子** (扩展 > MCP > 添加自定义 MCP):

```json
{ "mcpServers": { "cryptomarkets": { "url": "https://cryptomarkets.cc/mcp" } } }
```

**Windsurf** (Cascade > Open MCP config file)

```json
{ "mcpServers": { "cryptomarkets": { "serverUrl": "https://cryptomarkets.cc/mcp" } } }
```

**VS Code (GitHub Copilot):** Command Palette > "MCP: Add Server" > HTTP, or in the MCP config file. The same entry works in
**Amazon Q Developer CLI** (the agent's `mcpServers`), **Augment Code** (Settings > MCP > Import from JSON) and
**Tencent CodeBuddy** (`~/.codebuddy/.mcp.json`):

```json
{ "mcpServers": { "cryptomarkets": { "type": "http", "url": "https://cryptomarkets.cc/mcp" } } }
```

**Cline**

```json
{ "mcpServers": { "cryptomarkets": { "type": "streamableHttp", "url": "https://cryptomarkets.cc/mcp" } } }
```

**Cherry Studio** (Settings > MCP > MCP Servers > Add > Import from JSON)

```json
{ "mcpServers": { "cryptomarkets": { "type": "streamableHttp", "baseUrl": "https://cryptomarkets.cc/mcp" } } }
```

**Roo Code**

```json
{ "mcpServers": { "cryptomarkets": { "type": "streamable-http", "url": "https://cryptomarkets.cc/mcp" } } }
```

**Gemini CLI** and **Qwen Code** (`~/.gemini/settings.json`, `~/.qwen/settings.json`)

```bash
gemini mcp add --transport http cryptomarkets https://cryptomarkets.cc/mcp
qwen mcp add --transport http cryptomarkets https://cryptomarkets.cc/mcp
```

```json
{ "mcpServers": { "cryptomarkets": { "httpUrl": "https://cryptomarkets.cc/mcp" } } }
```

**Kimi Code CLI**

```bash
kimi mcp add --transport http cryptomarkets https://cryptomarkets.cc/mcp
```

**opencode**

```bash
opencode mcp add cryptomarkets --url https://cryptomarkets.cc/mcp
```

**Crush**

```json
{ "mcp": { "cryptomarkets": { "type": "http", "url": "https://cryptomarkets.cc/mcp" } } }
```

**OpenAI Codex CLI** (`~/.codex/config.toml`)

```toml
[mcp_servers.cryptomarkets]
url = "https://cryptomarkets.cc/mcp"
```

**Zed** (`settings.json`)

```json
{ "context_servers": { "cryptomarkets": { "url": "https://cryptomarkets.cc/mcp" } } }
```

**Continue** (`config.yaml`)

```yaml
mcpServers:
  - name: cryptomarkets
    type: streamable-http
    url: https://cryptomarkets.cc/mcp
```

**LibreChat** (`librechat.yaml`)

```yaml
mcpServers:
  cryptomarkets:
    type: streamable-http
    url: https://cryptomarkets.cc/mcp
```

**Goose** (`~/.config/goose/config.yaml`)

```yaml
extensions:
  cryptomarkets:
    name: cryptomarkets
    type: streamable_http
    uri: https://cryptomarkets.cc/mcp
    enabled: true
```

**AnythingLLM** (`anythingllm_mcp_servers.json`)

```json
{ "mcpServers": { "cryptomarkets": { "type": "streamable", "url": "https://cryptomarkets.cc/mcp" } } }
```

**Open WebUI:** Admin Settings > External Tools > add a connection, Type "MCP (Streamable HTTP)", the URL, Auth "None".

**Dify:** Tools > MCP > add a server with the URL.

**Jan:** Settings > MCP Servers > Add MCP Server, Transport "HTTP", the URL.

**Msty Studio:** Toolbox > Tools > Add New Tool > HTTP, the URL.

**Chatbox:** Settings > MCP > Add Server > Remote, the URL.

**Raycast:** command "Install MCP Server", Transport "HTTP", the URL.

**Mistral Le Chat:** Connectors > Add Connector > Custom MCP Connector, the URL, no authentication.

**Perplexity (Mac app):** Plugins > Add custom > Connector > Add MCP connector, the URL, Authentication "None".

**Microsoft Copilot Studio:** Tools > Add a tool > New tool > Model Context Protocol, the URL, Authentication "None".

**n8n** (MCP Client Tool node): Endpoint = the URL, Server Transport "HTTP Streamable", Authentication "None".

**LangChain (Python)**

```python
from langchain_mcp_adapters.client import MultiServerMCPClient
client = MultiServerMCPClient({"cryptomarkets": {"transport": "http", "url": "https://cryptomarkets.cc/mcp"}})
tools = await client.get_tools()
```

**OpenAI Agents SDK (Python)**

```python
from agents import Agent
from agents.mcp import MCPServerStreamableHttp
async with MCPServerStreamableHttp(name="cryptomarkets", params={"url": "https://cryptomarkets.cc/mcp"}) as server:
    agent = Agent(name="Assistant", mcp_servers=[server])
```

**Vercel AI SDK (TypeScript)**

```ts
import { createMCPClient } from "@ai-sdk/mcp";
const client = await createMCPClient({ transport: { type: "http", url: "https://cryptomarkets.cc/mcp" } });
const tools = await client.tools();
```

**LlamaIndex (Python)**

```python
from llama_index.tools.mcp import BasicMCPClient, McpToolSpec
tools = await McpToolSpec(client=BasicMCPClient("https://cryptomarkets.cc/mcp")).to_tool_list_async()
```

**Pydantic AI (Python)**

```python
from pydantic_ai import Agent
from pydantic_ai.mcp import MCPToolset
agent = Agent("<model>", toolsets=[MCPToolset("https://cryptomarkets.cc/mcp")])
```

**CrewAI (Python)**

```python
from crewai_tools import MCPServerAdapter
with MCPServerAdapter({"url": "https://cryptomarkets.cc/mcp", "transport": "streamable-http"}) as tools:
    ...
```

**Google ADK (Python)**

```python
from google.adk.tools.mcp_tool import McpToolset
from google.adk.tools.mcp_tool.mcp_session_manager import StreamableHTTPConnectionParams
toolset = McpToolset(connection_params=StreamableHTTPConnectionParams(url="https://cryptomarkets.cc/mcp"))
```

A client that only starts local (stdio) servers can reach the same URL through the `mcp-remote` bridge:
`npx -y mcp-remote https://cryptomarkets.cc/mcp`

## Pages for people

- Listings and delistings: <https://cryptomarkets.cc/listings>
- Which exchanges list a coin: <https://cryptomarkets.cc/markets> (one coin: <https://cryptomarkets.cc/markets/pepe>)
- Calendar of what takes effect when: <https://cryptomarkets.cc/listings/calendar>
- Coins at delisting risk (exchange warning notices): <https://cryptomarkets.cc/delistings/risk>
- Exchanges compared: <https://cryptomarkets.cc/listings/compare>
- Listing history by year: <https://cryptomarkets.cc/listings/2021> (and /delistings/<year>)
- Risk-tag lists, for example the Binance Monitoring Tag: <https://cryptomarkets.cc/notices/tags/binance-monitoring-tag>
- New and delisted perpetual markets: <https://cryptomarkets.cc/perps>
- Data pages with CSV (delisting timelines, announcement delay, per-exchange numbers): <https://cryptomarkets.cc/data>
- Calendar feed to subscribe to: <https://cryptomarkets.cc/listings/calendar.ics> (one exchange: /listings/<exchange>/calendar.ics)
- Glossary of notice terms: <https://cryptomarkets.cc/glossary>
- Markdown and RSS forms of every page, and an overview for language models: <https://cryptomarkets.cc/llms.txt>

## Embed

```html
<iframe src="https://cryptomarkets.cc/embed/listings" width="100%" height="420" style="border:0" loading="lazy" title="Latest crypto listings"></iframe>
```

## Terms

Free to use, also commercially. Credit CryptoMarkets with a link to https://cryptomarkets.cc
when you publish the data. The announcements belong to the exchanges; each item links to the
original. The assets, market and effective time are read from the announcement's title by fixed
rules: for anything that moves money, open the exchange's own page.

Contact: contact@cryptomarkets.cc
