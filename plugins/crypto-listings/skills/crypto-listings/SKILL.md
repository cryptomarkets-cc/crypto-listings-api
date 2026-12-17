---
name: crypto-listings
description: Answer questions about crypto exchange announcements — new listings, delistings, delisting warnings, risk tags (Binance Monitoring Tag, Upbit and Bithumb investment warnings, MEXC zones), deposit and withdrawal suspensions, token swaps, perpetual futures markets, and when a coin was listed on an exchange (history since 2017). Use when the user asks what an exchange listed or delisted, whether a coin is being delisted, which exchanges list a coin, or wants a listing calendar or alert script.
---

# Crypto exchange listings (CryptoMarkets)

Data source: the `cryptomarkets` MCP server (https://cryptomarkets.cc/mcp, read-only, no key) and the same data as JSON at https://cryptomarkets.cc/v1 (OpenAPI: https://cryptomarkets.cc/openapi.json). Every row links to the exchange's own announcement.

## Which tool answers what

| Question | Tool | Key arguments |
|---|---|---|
| What did exchanges list or delist recently? Is X being delisted? | `crypto_listings` | `event` (listing, delisting, warning), `exchange`, `asset`, `market`, `upcoming`, `days` |
| When did an exchange announce the listing of X? What was delisted in 2023? | `crypto_listings` | `history: true`, plus `asset`, `exchange` or `year` |
| Deposits or withdrawals suspended, network upgrade, token swap, futures rule change, risk tag, pre-market | `exchange_notices` | `kind`, `exchange`, `asset`, `days` |
| Which exchanges list a coin (spot quotes, perpetuals)? | `asset_markets` | `asset` |
| Perpetual markets listed or delisted on derivatives venues | `perp_markets` | `venue`, `asset` |
| The newest official notices of one exchange | `exchange_announcements` | `exchange` |
| Counts and median delays per exchange | `exchange_stats` | `exchange` |
| What does "Monitoring Tag" or "Assessment Zone" mean? | `glossary_term` | `slug` |
| Which other keyless crypto MCP servers and APIs exist? | `agent_directory` | none |

Without MCP, call the JSON API: `GET https://cryptomarkets.cc/v1/listings`, `/v1/listings/history`, `/v1/notices`, `/v1/notices/rosters`, `/v1/markets/{ticker}`. Calendar feed: `https://cryptomarkets.cc/listings/calendar.ics`.

## How to answer

1. Call the narrowest tool first (filter by `asset` or `exchange` when the user names one).
2. State dates in UTC and say they are announcement times; give the effective date when the row has one.
3. Link the exchange's own notice from the row's `url`, and credit "Data: CryptoMarkets" with a link to https://cryptomarkets.cc.
4. History is an archive of the exchanges' announcements, not a complete record: say "the earliest notice in the archive", never "first ever listing". The response carries a coverage note per exchange — repeat it when it matters.
5. A ticker can mean different assets over the years, and stock tickers can collide with coin tickers; check the title of the notice.
6. Report what the exchange announced. Do not predict prices or give investment advice.
