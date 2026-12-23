# Gate Live Stats Data Service

![Gate Live Stats app, the front end of the data service, with the markets table, prices, volume and buy share](assets/gate-live-stats-desktop.png)

The data service behind [Gate Live Stats](https://logicencoder.com/gate-app/) records every trade of about 1,500 Gate.io USDT spot pairs from the exchange's public feed, keeps them in PostgreSQL and turns them into live and historical statistics: 24-hour figures per pair, order flow, whale orders, bot signals, order-book liquidity, market-wide views and a comparison with MEXC. The WordPress app on logicencoder.com reads everything from it, for traders and analysts who want the trade flow behind a price move.

## Tech stack

| Layer | Technologies |
|---|---|
| Service | Python with FastAPI and asyncio, WebSocket clients |
| Market data | Gate.io spot WebSocket API v4 with JSON messages; the public REST order book |
| Storage | PostgreSQL through asyncpg; hourly partitions for raw trades; optional Parquet archive of expired hours |
| Delivery | HTTP JSON API and a WebSocket feed with MessagePack frames to the app |
| Pages | Pair pages are rendered by the WordPress plugin from the service's stats response |

## Collecting the markets

The service subscribes to Gate.io's public trade stream and best-price stream for every tracked pair, 80 pairs per WebSocket connection. Every fill gets an identifier built from Gate.io's own trade id, and a unique key on pair, time and identifier drops duplicates, so a reconnect cannot count a trade twice. Trades are queued and written in batches. The pair list is checked against the exchange catalogue every hour: delisted pairs are dropped, and a check that would remove more than 20 % of the pairs at once is refused as suspicious.

## Storage and history

| Data | Kept |
|---|---|
| Raw trades, in hourly partitions | 26 hours; an expired hour is dropped as a whole partition, and can first be written to a Parquet file |
| 5-minute summaries per pair | 90 days |
| Hourly summaries per pair | no end date |
| Order-book samples, one per pair every 5 minutes | 30 days |

A summary row holds open, high, low, close, VWAP, buy and sell volume, trades and orders, the 50th, 90th and 99th percentile order size, whale buy and sell volume, small and medium trade counts and the largest trade; the hourly row adds the bot score. Each 5-minute bucket is rolled up 30 seconds after it ends, and the last three buckets are rolled up again to pick up late inserts. A daily profile per pair stores the order-size percentiles over 7 days and the whale threshold: the pair's own 99th percentile order size, never below $1,000. The 24-hour statistics read whole 5-minute buckets from the summaries and only the partial edges from raw trades.

<img src="assets/gate-live-stats-flow-history.png" width="420" alt="Flow history of BTC/USDT over 7 days built from the hourly summaries, with net flow, whale net flow and price impact">

## Statistics for each pair

For every pair the service publishes the 24-hour open, high and low, the change against the open, the volume-weighted average price, trade count with buy and sell counts and their ratio, net flow in USDT, the average trade size and the average interval between trades. A trading-direction label summarises which side dominates. Trades are split into small, medium and large by USDT size, the largest trade is reported with its size, side and time, and an hourly volume series is included. Fills that share a timestamp and side count as one taker order. Open pairs are refreshed every 5 seconds, busy pairs every minute and the rest every 5 minutes, which keeps the load on the database flat.

## Trading pattern signals

The service counts four patterns that often accompany automated trading: repeated identical trade sizes, round-lot sizes, bursts of trades and repeated time intervals. Together they form a bot score from 0 to 100 for each pair, scored only on the part of each pattern above what chance alone would give, with the share and count of each pattern. The score is recalculated every 15 minutes per pair, and the hourly summaries keep it as a time series. The score is an indicator calculated from observed trades and does not identify who traded.

## History and market views

Beyond the live statistics the API serves ready-made history for the app: flow history in 5-minute or hourly buckets with the fitted price impact per $100,000 of net taker buying, order-book liquidity (spread, the cost of a $1,000, $10,000 and $100,000 market buy and sell, depth within ±2 %, bid share), the typical day by UTC hour, candles, and a market list with price, change, volume, buy share and bot score for every pair. Market-wide endpoints rank unusual volume against each pair's own 7-day usual and give the hourly breadth of buying. The MEXC comparison reads the MEXC trades that Logic Encoder records the same way, and lines up price gap, volume share and which exchange moves first.

## Order-book liquidity

One order-book sample per pair every 5 minutes is read from Gate.io's public REST order book, 100 levels a side, paced so that every active pair is sampled once per bucket at about 6 requests per second at most. The sampler pauses for a minute when the exchange answers with a rate limit. Depth and market-order cost are what those 100 levels cover, and an order the levels cannot fill is reported as not fillable instead of guessed.

## Two data servers

The service runs on two servers, each with its own database. The page and the WordPress plugin ask the main server first and the second one when it does not answer, and the browser makes the same switch. A server reports itself ready only when trades are coming in and no 5-minute bucket of the last 24 hours is missing. After an outage a gap job copies the trades one server missed from the other, in whole 5-minute buckets, with inserts that cannot create duplicates, and then rolls the summaries up again; until it has finished, the restarted server stays not ready so that nobody sees 24-hour figures with a hole in them.

## Pair list and operations

Operators can fetch coin information, add or remove pairs, list the backups of the pair list and revert to one, and prune pairs that have not traded; these actions need an admin key. A status call shows for each pair whether it is subscribed, blocked or unknown, and a dead-symbol report lists pairs without trades. A monitoring view shows connection health, activity, storage figures and the memory held per pair, and a workers view lists both servers with their status, database size and PostgreSQL load. The service also pushes structured data for each pair to WordPress in batches of 40 every 10 minutes, so the plugin pages carry current schema.

---

Private code: [gate-live-stats](https://github.com/logicencoder/gate-live-stats)

[Gate Live Stats app](https://github.com/logicencoder/gate-live-stats-plugin-overview)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
