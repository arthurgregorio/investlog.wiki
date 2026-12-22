# Features

A tour of what InvestLog does, by screen. The interface is in Brazilian Portuguese, so screen and button names are given as they appear in the app. Try it on the [live demo](https://demo.investlog.com.br).

## Wallets (Carteiras)

A wallet is one kind of asset in one currency: **Ações** (stocks and FIIs), **Cripto** or **Fundos**, in **BRL** or **USD**. The wallets page shows a card per wallet with its invested amount, current value and holdings; clicking a card opens the wallet's own page.

**Wallet detail** (`/wallets/:id`) has:

- a header with the wallet's figures, its **Caixa** (cash) when it has any, and an **Ações** menu (Ver investimentos, Mover, Reinvestir, Transferir caixa, Sacar para o banco, and Remover for admins);
- a strip with the best and worst performer and the largest position, with a warning when one holding is more than half the wallet;
- **Desempenho**: the wallet's value over time with day, week and month changes, built from the nightly snapshots (see [Background jobs](Background-jobs-and-market-data));
- **Distribuição**: an allocation donut by asset, by type or by segment, by current value or by amount invested;
- **Investimentos**: the wallet's holdings;
- **Movimentações**: the wallet's whole ledger, newest first — purchases, contributions, withdrawals, reinvestments, payments received, moves in and out, cash transfers and bank withdrawals — with the cash balance after each event. Completed holdings keep their history here after leaving the investments list.

**Moving holdings (Mover)** relocates some or all of a wallet's holdings to another wallet of the same kind and currency. A move is not a sale, so it realises no result.

## Wallet cash (Caixa)

Every wallet has a cash balance in its own currency. A withdrawal (resgate) or a [payment from a stock](#dividends-and-other-payments-proventos) puts its net amount into the wallet's cash; a later purchase in that wallet spends the cash first and only the rest counts as new money. Cash can be **transferred** to another wallet (with an exchange rate across currencies) or **withdrawn to the bank**. Cash counts toward a wallet's current value, never toward its gain.

Exits recorded before cash existed left cash nobody had placed; **Conciliar caixa** (`/wallets/conciliar`) walks through each such wallet, suggests where the money probably went, and records it as a transfer, a bank withdrawal, or cash that stays.

## Investments (Investimentos)

Every holding across all wallets in one table. A filter rail narrows by wallet, asset type (only the types you actually hold are offered) and frozen status; rows sort by gain % by default and by asset, result and other columns. Clicking a row opens the **holding drawer** with its average price, figures, history (ten entries at first, more as you scroll) and actions:

- **Adicionar** a purchase (lot) or a fund contribution;
- **Resgatar** (withdraw) part or all of a position, with fees and taxes; a **Tudo** checkbox fills the whole position;
- **Reinvestir**: exit one holding and land the net amount in another, in one step (it cannot be undone);
- **Mover** to another wallet;
- **Registrar provento**, for stocks and FIIs;
- edit the price, type, segment, strategy class or a fund's maturity date, or **freeze** the holding.

A **frozen** holding (congelado) blocks new purchases into it and nothing else; it is meant for positions you are waiting to exit. Frozen holdings can be hidden from the list and trigger the [frozen-holding alert](Notifications).

New investments are added through one modal, which preselects the type and the wallet you have filtered. Date fields accept `dd/mm/yyyy` or eight digits typed straight in, and number fields fill in the thousands and decimal separators while you type.

**Fund maturity (vencimento).** Any fund can have an optional maturity date, set when it is added or later with **Editar vencimento**. It shows under the fund's name in the investments table, in the drawer and wherever a fund is picked; in the last 30 days the table also shows how many days are left. Two funds with the same name and type but different maturities are treated as different assets, in wallet moves and in the PDF report. The date changes nothing else: a fund past its maturity stays active. InvestLog can [remind you by e-mail](Notifications#fund-maturity-reminder).

**Exportar relatório** downloads the investment report as an A4 landscape PDF, with the current filters, every asset consolidated across wallets and grouped by class and type, in your preferred currency, with average price, invested amount, current value and result.

## Dividends and other payments (Proventos)

Record what a stock, FII, ETF or BDR pays you as a **Dividendo**, **JCP** or **Rendimento**, with its date, gross amount and optional tax withheld. The net amount enters the wallet's cash and counts as realised profit on that date; quantity, average price and invested amount don't change.

- **One payment:** **Registrar provento** in the stock's drawer, also when it is frozen.
- **Several at once:** **Registrar proventos** in Resultados (`/overview/resultados/proventos`) builds a list and records it in one step, all or nothing. It also offers stocks you have already sold.
- **Edit or remove** a payment from the drawer's history or from the Proventos card in Resultados.

Payments are entered by hand; nothing is imported. Future dates are refused. A payment dated in the past also reclassifies later purchases in that wallet, since its cash was available to them. If the cash of a payment has already left the wallet, lowering or removing the payment is refused until you delete that transfer or bank withdrawal.

## Holding taxonomy

There is one admin-managed list of **types**, each declaring which kinds of holding it applies to, and a list of **segments** (for example Energia, Bancos, Logística). A fresh install comes with the types Ações, FII and ETF for stocks, Multimercado, Renda Fixa and Renda Variável for funds, and Cripto for crypto, and with no segments. Every stock and fund holding needs a type; on crypto holdings the type is optional, and a segment is optional on every holding. Types and segments drive the allocation donuts, the filter rail and the PDF report. They are managed in **Configurações → Tipos**.

## Strategies (Estratégias)

A strategy splits your portfolio into **classes** with target percentages that add up to 100 (for example 40% Ações, 30% FIIs, 30% Renda fixa), and each holding belongs to exactly one class, optionally with its own target inside that class. Holdings start in the built-in "Sem estratégia" strategy's "Não definida" class.

- The **allocation dashboard** shows each class and holding against its target: actual share, drift in percentage points and in money, and a breakdown by segment.
- The **contribution planner** (`/strategies/:id/plan`) takes an amount and splits it across the classes and holdings that are below target, skipping frozen ones, so the portfolio moves toward the targets. It only plans; nothing is recorded.

## Dashboards

**Visão geral** (Overview, the landing page) shows:

- the portfolio's current value, cost basis and unrealised result, and the **lifetime result** (current value minus all the money you put in, so it includes realised profit);
- the monthly series of patrimônio, split into own money and reinvested profit, with the result per month;
- **Neste mês**: contributions, realised profit (with the part that came from payments) and change in result for the current month, plus the month's biggest gainer and loser;
- **Onde está o dinheiro**: the split by wallet kind, with links into each area.

**Resultados** (`/overview/resultados`) totals what you withdrew, the payments received, the realised profit (payments included), fees and taxes, and lists every payment, every reinvestment and every withdrawal with its gross, costs, net, cost basis and profit.

Amounts on the dashboards are converted into your preferred display currency using the rates in **Configurações → Preços e Moedas**.

## Prices and currencies

Stock, FII and crypto prices are refreshed automatically, and the USD rate twice a day (see [Background jobs & market data](Background-jobs-and-market-data)). Fund values are entered by hand. Any price can still be edited by hand; an automatic price is overwritten again on the next sync. Admins can turn each sync on or off, and trigger the stock and crypto syncs manually, in **Configurações → Preços e Moedas**, which also holds the currency rates.

## Accounts and users

- **Self-registration** creates a pending account; an admin approves it in **Configurações → Usuários** before it can be used. Admins can also block and unblock, change role, reset TOTP or the password, and delete users.
- **Password recovery:** **Esqueci a senha** on the login screen e-mails a link to create a new password. It needs [E-mail](E-mail) set up; see [Security model](Security-model#password-recovery).
- **Google login** (optional) — see [Google OAuth2 login](Google-OAuth2-login).
- **Two-factor authentication** with an authenticator app (TOTP), with a **trusted devices** list to skip the code on known devices.
- The avatar menu holds **Alterar senha**, **Dispositivos confiáveis**, **Notificações**, the accent colour (blue, indigo, teal or yellow) and light/dark mode.
- The session ends automatically after **30 minutes** of inactivity, and after logging in again you land back on the page you were on, including shared links.

See [Security model](Security-model) for the details.

## E-mail and notifications

With an SMTP server configured by an admin (**Configurações → E-mail**), InvestLog emails admins when a new account is waiting for approval and emails users when their account is approved or when they recover their password. Each user can then choose, in **Notificações**, to receive periodic performance reports, a month-end report, an alert when a frozen holding turns positive and a reminder before a fund matures. See [E-mail](E-mail) and [Notifications](Notifications).

## Demo mode

The public demo runs with demo mode on (the `railway` profile, see [Spring profiles](Spring-profiles)). In demo mode the login form is prefilled with the demo credentials, the protected `admin@admin.com` account cannot be blocked, deleted, demoted or have its password changed, the e-mail settings are read-only, password recovery is not available and nothing is ever emailed. The demo's data is reset every night (see [Releases & deployment](Releases-and-deployment)).
