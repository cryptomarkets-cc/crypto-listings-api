# CryptoMarkets：加密货币交易所上线与下架 API 及 MCP 服务器

[English](README.md) | 简体中文

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-cryptomarkets-cc-crypto-listings-api-b32169b2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-cryptomarkets-cc-crypto-listings-api-b32169b2)

免费，无需密钥。各大加密货币交易所（Binance、OKX、Bybit、Bitget、MEXC、KuCoin、Upbit、Bithumb、Coinbase、Kraken 等）发布的上线、下架、风险提示及其他公告，由 [cryptomarkets.cc](https://cryptomarkets.cc/zh) 直接读取自交易所官方公告页，并附带可追溯至 2017 年的上线历史。

每条记录包含：交易所、事件（上线、下架或风险提示）、市场（现货、合约、杠杆、闪兑、传统金融）、公告中提到的代币、生效时间（交易所注明时）、发布时间（UTC）、CryptoMarkets 读取到该公告的实测延迟，以及交易所原始公告链接。

## JSON API

```
GET https://cryptomarkets.cc/v1/listings
```

无需密钥、无需注册，开放 CORS。返回最近 30 天的数据，最多每 30 分钟重建一次。字段说明：<https://cryptomarkets.cc/developers>

- 其他交易所公告（充提暂停与恢复、网络升级、代币置换、合约规则变更）：`GET https://cryptomarkets.cc/v1/notices`
- 某个代币在哪些交易所上线（12 家交易所的现货计价币种与永续合约）：`GET https://cryptomarkets.cc/v1/markets/<ticker>`
- 上线历史（一次性回填的交易所公告，最早至 2017 年；每次返回都会说明各交易所的覆盖范围）：`GET https://cryptomarkets.cc/v1/listings/history?asset=LUNA` 或 `?exchange=binance&event=delisting&year=2023`
- 风险标签名单（Binance 观察标签、Upbit 与 Bithumb 投资警示、MEXC 专区）及被标记代币的后续结果：`GET https://cryptomarkets.cc/v1/notices/rosters`
- OpenAPI 3.1 描述：<https://cryptomarkets.cc/openapi.json>

```bash
curl -s https://cryptomarkets.cc/v1/listings | jq '.items[0]'
```

## MCP 服务器（供 AI 智能体使用）

远程 Model Context Protocol 服务器，Streamable HTTP，无需密钥：

```
https://cryptomarkets.cc/mcp
```

已收录于官方 MCP Registry：`cc.cryptomarkets/exchange-listings`。服务器卡片：<https://cryptomarkets.cc/mcp/server-card>

| 工具 | 用途 |
|---|---|
| `crypto_listings` | 交易所上线或下架了什么（筛选：事件、交易所、代币、市场、即将生效、天数）；加上 `history: true` 或 `year` 可查询最早至 2017 年的历史公告 |
| `exchange_announcements` | 某交易所最新的官方公告（上线、下架、维护、产品） |
| `exchange_notices` | 充提暂停、网络升级与代币置换、合约规则变更（筛选：类型、交易所、代币、天数） |
| `asset_markets` | 某个代币在哪些交易所上线：现货计价币种与永续合约 |
| `perp_markets` | 衍生品平台新上线或下架的永续合约市场（筛选：平台、事件、代币、天数） |
| `exchange_stats` | 各交易所的公告数量与中位数，均附样本量 |
| `glossary_term` | 交易所公告中术语的含义（观察标签、投资警示、评估区等），附来源 |
| `agent_directory` | 无需密钥的加密货币 MCP 服务器与 API，附各自最近一次响应的日期 |

### 接入方式

**Trae**、**Cursor**、**LM Studio**（mcp.json）：

```json
{ "mcpServers": { "cryptomarkets": { "url": "https://cryptomarkets.cc/mcp" } } }
```

**Qwen Code**、**Kimi Code CLI**、**Gemini CLI**、**Claude Code**：

```bash
qwen mcp add --transport http cryptomarkets https://cryptomarkets.cc/mcp
kimi mcp add --transport http cryptomarkets https://cryptomarkets.cc/mcp
gemini mcp add --transport http cryptomarkets https://cryptomarkets.cc/mcp
claude mcp add --transport http cryptomarkets https://cryptomarkets.cc/mcp
```

**Cline**：

```json
{ "mcpServers": { "cryptomarkets": { "type": "streamableHttp", "url": "https://cryptomarkets.cc/mcp" } } }
```

**Dify**：工具 > MCP > 添加服务器，填入上面的 URL。

**扣子（Coze）**：扩展 > MCP > 添加自定义 MCP，粘贴：

```json
{ "mcpServers": { "cryptomarkets": { "url": "https://cryptomarkets.cc/mcp" } } }
```

**腾讯云 CodeBuddy**（`~/.codebuddy/.mcp.json`）：

```json
{ "mcpServers": { "cryptomarkets": { "type": "http", "url": "https://cryptomarkets.cc/mcp" } } }
```

**Cherry Studio**：设置 > MCP > MCP 服务器 > 添加 > 从 JSON 导入：

```json
{ "mcpServers": { "cryptomarkets": { "type": "streamableHttp", "baseUrl": "https://cryptomarkets.cc/mcp" } } }
```

**通义灵码**及其他只支持本地（STDIO）服务的客户端：命令 `npx`，参数 `-y mcp-remote https://cryptomarkets.cc/mcp`。

只支持本地（stdio）服务器的客户端可通过 `mcp-remote` 桥接：`npx -y mcp-remote https://cryptomarkets.cc/mcp`

其余客户端（VS Code、Roo Code、Zed、Goose、Open WebUI、LibreChat、LangChain、OpenAI Agents SDK 等）的配置见 [README.md](README.md)。

## 网页

- 上线与下架：<https://cryptomarkets.cc/zh/listings>
- 下架：<https://cryptomarkets.cc/zh/delistings>
- 按年份查看上线历史：<https://cryptomarkets.cc/listings/2021>（以及 /delistings/<年份>）
- 简体中文首页：<https://cryptomarkets.cc/zh>
- 面向语言模型的概览：<https://cryptomarkets.cc/llms.txt>

## 使用条款

可免费使用，包括商业用途。发布数据时请注明来源 CryptoMarkets 并附上 https://cryptomarkets.cc 链接。公告版权归各交易所所有，每条记录均链接至原文。代币、市场与生效时间是按固定规则从公告标题中读取的：凡涉及资金操作，请以交易所官方页面为准。

联系方式：contact@cryptomarkets.cc
