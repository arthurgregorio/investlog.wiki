# Background jobs & market data

The server runs seven scheduled jobs. All of them except the crypto sync run on **America/Sao_Paulo** time, so the schedule is the same wherever the container runs. Scheduling is off in tests.

| Job | Schedule | What it does | Toggle |
|---|---|---|---|
| Stock and FII prices | Every hour 10:00–18:00, Monday to Friday (B3 trading hours) | Fetches each distinct stock ticker from [brapi.dev](https://brapi.dev/) and updates its current price | `stock_price_sync_enabled` |
| Crypto prices | Every hour, around the clock (server time) | Resolves each crypto ticker to its CoinGecko coin and fetches its price in each wallet's currency (BRL or USD) | `crypto_price_sync_enabled` |
| USD rate | 07:00 and 18:00 daily | Refreshes the USD reference rate from [AwesomeAPI](https://economia.awesomeapi.com.br) | `usd_price_sync_enabled` |
| Wallet snapshots | 23:45 daily | Records each wallet's and each active holding's value for the day; these rows feed every chart, the wallet deltas, "Neste mês" and the e-mail reports | `wallet_snapshot_enabled` |
| Performance reports | 07:00 daily | Sends the daily, weekly, 15-day and month-end reports that are due that day | per user, see [Notifications](Notifications) |
| Frozen-holding alert | Every 2 hours | Emails a user, at most once a day between 08:00 and 22:00, when a frozen holding newly rises above their minimum gain | per user, see [Notifications](Notifications) |
| Fund maturity reminder | 08:00 daily | Emails a user when a fund matures that day or in the number of days they chose | per user, see [Notifications](Notifications#fund-maturity-reminder) |

The four toggles are runtime settings stored in the database, switched by admins in **Configurações → Preços e Moedas** (or via `PATCH /private/v1/configurations/{key}`), so no restart is needed. Admins can also trigger the stock and crypto syncs on demand from the same page.

## Failure rules

- A ticker that fails, times out or is unknown to the provider is logged as a warning and skipped, keeping its last-known price; one bad ticker never blocks the rest of a run.
- Without `BRAPI_TOKEN`, every stock request fails, so stock and FII prices simply stay at their last value. The crypto sync works without a key.
- A hand-edited price is a temporary override: the next scheduled run overwrites it for synced kinds. Fund values are never synced and are always entered by hand.
- Wallet history starts with the first snapshot run. A fresh install shows no wallet charts or deltas until snapshots have accumulated, and if snapshots are turned off, the reports that need a missing day are skipped.
- Every report and alert is recorded before it is sent, uniquely per user, kind and period, so a restart or a second instance never sends the same e-mail twice.

## Providers

| Provider | Used for | Key |
|---|---|---|
| brapi.dev | Stock and FII quotes (`/v2/stocks/quote`) | `BRAPI_TOKEN`, required; free at [brapi.dev/dashboard](https://brapi.dev/dashboard) |
| CoinGecko | Crypto symbol resolution (`/coins/markets`) and prices (`/simple/price`) | `COINGECKO_KEY`, optional; raises the rate limit |
| AwesomeAPI | USD exchange rate | none |

Crypto symbols are not unique on CoinGecko (`btc` matches more than ten coins), so tickers are resolved through `/coins/markets` ordered by market cap, and only the resolution is cached (10 minutes); prices are always fetched fresh. See [Market data keys](Market-data-keys) for setting up keys, including a CoinGecko Pro account.
