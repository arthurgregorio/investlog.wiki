# Sample data

A fresh install starts empty. The sample data fills the admin account with a realistic portfolio, the same one the [live demo](https://demo.investlog.com.br) shows.

## Load it

```bash
./sample-data/load-sample-data.sh        # Windows PowerShell: ./sample-data/load-sample-data.ps1
```

Run it **after** the stack is up and the server has finished migrating. The script first checks that `admin@admin.com` exists and refuses to run otherwise. It is **not idempotent**: running it twice duplicates the data. To start over, reset the database (see [Health, logs & reset](Health-logs-and-reset)) and load it once.

It only needs the postgres container running; it doesn't read any `compose.yaml`. It targets the `investlog-postgres` container by default, which is what both Compose stacks and the [local development](Local-development) database are called. Override what you need, in any order:

| Flag | Default |
|---|---|
| `--container` | `investlog-postgres` |
| `--db` | `investlog` |
| `--user` | `sa_investlog` |

```bash
./sample-data/load-sample-data.sh --container some-other-container-name
```

Like the backup script, it is [Docker-only](Backup-and-restore#docker-only-scripts).

## What it contains

`sample-data/sample-data.sql` loads, for the admin account, a moderate portfolio in BRL and USD:

- the wallets **Ações e FIIs**, **Exterior**, **Cripto**, **Fundos** and **Renda Fixa**: stocks such as WEGE3, BBAS3 and EGIE3, FIIs such as HGLG11, KNRI11 and XPML11, BTC, ETH and SOL, and funds, with dated lots and contributions;
- dividends, JCP and distributions on stocks and FIIs, always with some in the current month, and funds with maturity dates, one of them due in 25 days and one overdue;
- resgates with fees and taxes, reinvestments, wallet cash, a cash transfer and a bank withdrawal;
- types and segments for every holding;
- the **Carteira Moderada** strategy with classes and targets, so the allocation dashboard and the contribution planner have something to show;
- daily wallet and holding snapshots covering each wallet's whole life, so every chart, the wallet deltas, Resultados and the Overview's "Neste mês" card (with WEGE3 as the month's gainer and BTC as its loser) have real content.

**Every movement is dated relative to the day it is loaded**, in São Paulo time, so the history always ends today and the current month always has activity.

## The nightly demo reset

The demo instance reloads this data every night through `sample-data/reset-demo-data.sql`; see [Releases & deployment](Releases-and-deployment#the-demo). Never run that script against a real instance: it deletes every non-admin account.
