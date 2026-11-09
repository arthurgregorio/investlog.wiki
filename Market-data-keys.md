# Market data keys

Prices come from three providers (see [Background jobs & market data](Background-jobs-and-market-data)). Only brapi.dev needs a key.

## brapi.dev — stocks and FIIs

1. Create a free account and token at [brapi.dev/dashboard](https://brapi.dev/dashboard).
2. Set it in your `.env` and run `docker compose up -d` again:
   ```
   BRAPI_TOKEN=<your token>
   ```

Without a token every stock sync request fails, so stock and FII holdings keep whatever price they last had (or the one you typed). The token is sent as an `Authorization: Bearer` header.

## CoinGecko — crypto

The crypto sync works **without any key**, on CoinGecko's public demo tier. A free demo key from [CoinGecko's developer dashboard](https://www.coingecko.com/en/developers/dashboard) raises the rate limit:

```
COINGECKO_KEY=<your demo key>
```

### CoinGecko Pro

A paid Pro key uses a different host and header. Set both on the server alongside the key:

| Variable | Pro value |
|---|---|
| `COINGECKO_BASE_URL` | `https://pro-api.coingecko.com/api/v3` |
| `COINGECKO_API_KEY_HEADER` | `x-cg-pro-api-key` |

The shipped `compose.yaml` files do not pass these two through (a blank passthrough would override the server's defaults and break the client with an empty URL), so add them to the `server` service's `environment:` block in your `compose.yaml`, set them on your platform when deploying without Compose, or edit `investlog.coingecko.base-url` and `api-key-header` in `server/src/main/resources/application.yaml` when building from source. See [Environment variables](Environment-variables#read-by-the-server-not-passed-through-by-compose).

## AwesomeAPI — USD rate

Used for the twice-daily USD rate; no key and no setting.

## Turning syncs off

Each sync can be switched off at runtime in **Configurações → Preços e Moedas**, with no restart, for example on an instance where you prefer to type every price yourself.
