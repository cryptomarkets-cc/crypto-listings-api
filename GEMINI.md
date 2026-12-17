# CryptoMarkets exchange listings

The `cryptomarkets` MCP server is read-only and needs no key. Use it for questions about crypto exchange announcements:

- new listings, delistings and warnings (tool `crypto_listings`; filter by exchange, asset, event, market; `history: true` with `year` for 2017 onward);
- other notices: deposits and withdrawals, network upgrades, token swaps, futures rule changes, risk tags, pre-market (tool `exchange_notices`);
- which exchanges list a coin (tool `asset_markets`) and perpetual markets listed or delisted (tool `perp_markets`);
- counts and medians per exchange (tool `exchange_stats`), the meaning of a notice term (tool `glossary_term`), keyless crypto MCP servers and APIs (tool `agent_directory`); risk-tag lists as JSON at https://cryptomarkets.cc/v1/notices/rosters.

Dates are announcement times in UTC. Quote the exchange's own notice (each row carries its URL) and credit "Data: CryptoMarkets" with a link to https://cryptomarkets.cc. The data is not investment advice.
