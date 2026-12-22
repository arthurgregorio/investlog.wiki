# InvestLog

InvestLog is a self-hosted logbook for your investments. You record wallets of stocks and FIIs, crypto and funds, every purchase, contribution, withdrawal, reinvestment and dividend, and it gives you a consolidated view of your portfolio across currencies (BRL and USD): what you put in, what it is worth, what you realised and how each wallet and strategy is doing. Stock, FII and crypto prices are refreshed automatically; funds are valued by hand. The interface is in Brazilian Portuguese.

- **Website:** https://investlog.com.br
- **Live demo:** https://demo.investlog.com.br (reset every night)
- **Source and issues:** https://github.com/arthurgregorio/investlog

## Where to find things

| Section | Pages | Read it when you want to |
|---|---|---|
| **Getting started** | [Quick start](Quick-start) · [Features](Features) | run InvestLog in a few minutes, or see what it can do |
| **Technology & design** | [Architecture](Architecture) · [Server stack](Server-stack) · [Client stack](Client-stack) · [Security model](Security-model) · [Background jobs & market data](Background-jobs-and-market-data) | understand how the project is built and why |
| **Build & run** | [Build from source](Build-from-source) · [Local development](Local-development) · [CI pipeline](CI-pipeline) | run unreleased code, work on the code, or understand the checks on a PR |
| **Configuration** | [Environment variables](Environment-variables) · [Spring profiles](Spring-profiles) · [Google OAuth2 login](Google-OAuth2-login) · [E-mail](E-mail) · [Notifications](Notifications) · [Market data keys](Market-data-keys) | tune a deployment or turn on an optional integration |
| **Operations** | [Backup & restore](Backup-and-restore) · [Sample data](Sample-data) · [Health, logs & reset](Health-logs-and-reset) · [Deploying without Compose](Deploying-without-Compose) · [Troubleshooting](Troubleshooting) | keep a running instance healthy |
| **Project** | [Releases & deployment](Releases-and-deployment) · [Contributing](Contributing) | follow how releases ship, or contribute |

## Following development

Every piece of work starts as a [GitHub issue](https://github.com/arthurgregorio/investlog/issues), grouped into [milestones](https://github.com/arthurgregorio/investlog/milestones). Releases and release candidates are listed on the [releases page](https://github.com/arthurgregorio/investlog/releases). See [Contributing](Contributing) for how issues, branches and PRs fit together.

## License

InvestLog is licensed under the [Apache License 2.0](https://github.com/arthurgregorio/investlog/blob/main/LICENSE).
