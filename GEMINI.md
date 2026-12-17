# CryptoMarkets exchange listings

The `cryptomarkets` MCP server is read-only and needs no key. Use it for questions about crypto exchange announcements:

- new listings, delistings and warnings (tool `crypto_listings`; filter by exchange, asset, event, market; `history: true` with `year` for 2017 onward);
- other notices: deposits and withdrawals, network upgrades, token swaps, futures rule changes, risk tags, pre-market (tool `exchange_notices`);
- which exchanges list a coin (tool `asset_markets`) and perpetual markets listed or delisted (tool `perp_markets`).

Dates are announcement times in UTC. Quote the exchange's own notice (each row carries its URL) and credit "Data: CryptoMarkets" with a link to https://cryptomarkets.cc. The data is not investment advice.
