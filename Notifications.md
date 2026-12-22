# Notifications

Every approved user can receive e-mail about their own portfolio. Notifications need [E-mail](E-mail) set up by an admin; until it is, the Notificações page says so and nothing is sent. Pending and blocked users never receive anything, and [demo mode](Spring-profiles#demo-mode) sends nothing.

## The Notificações page

Open it from the avatar menu → **Notificações** (`/notifications`). Each change is saved as soon as it is made.

| Setting | Options | Default |
|---|---|---|
| **Relatório periódico** | Diário, Semanal, Quinzenal, Desativado | Desativado |
| **Relatório de fim de mês** | on / off | on |
| **Alerta de congelados no positivo** | on / off | on |
| **Ganho mínimo** for that alert | 0 to 100%, two decimals | 1,00% |
| **Vencimento de fundos** | on / off | on |
| **Antecedência (dias)** for that reminder | 1 to 365 | 30 |

## Performance reports

Reports are built from the nightly wallet snapshots and sent at **07:00 São Paulo time**. Each period starts exactly where the previous one ended, so consecutive reports neither overlap nor leave gaps.

| Report | Sent | Compares |
|---|---|---|
| Diário (daily) | Tuesday to Saturday | the previous business day against the business day before it — Tuesday's report compares Monday with Friday, and no report arrives on Sunday or Monday |
| Semanal (weekly) | Monday | last Sunday against the Sunday before |
| Quinzenal (15 days) | 1st and 16th | on the 16th, the 15th against the last day of the previous month; on the 1st, the last day of the previous month against its 15th |
| Fim de mês (month-end) | 1st | the last day of the previous month against the last day of the month before |

Each report lists, per wallet and in total:

- **current value**, cash included, matching the Overview;
- **current result**, the unrealised gain of open positions;
- **result in the period**: profit realised in the period, from exits and [payments](Features#dividends-and-other-payments-proventos), plus the change in current result, so neither new contributions nor a profitable sale read as performance;
- the period's **gain %**.

A wallet created during the period is compared from its first snapshot and flagged as new. The month-end report also carries the Overview's **Neste mês** block for the closed month: contributions, realised profit, change in result, and the month's biggest gainer and loser.

A user on Quinzenal receives both the 15-day and the month-end report on the 1st; they cover different periods. If the snapshot for a period's end date is missing (snapshots turned off, or the job failed), that report is skipped and logged. There is no holiday calendar, so a report covering a B3 holiday shows a near-zero day.

## Frozen-holding alert

A [frozen holding](Features#investments-investimentos) is usually one you are waiting to exit, so InvestLog tells you when it turns positive. Every two hours the server checks each user's frozen holdings and treats as **green** those whose gain is above the user's **Ganho mínimo** (with 0, any gain above zero).

- An e-mail goes out when at least one frozen holding has **newly** turned green since its last alert. It lists every frozen holding currently green, with the new ones marked.
- At most **one alert e-mail per day**, only between **08:00 and 22:00**. A holding that turns green overnight is reported at the first check from 08:00; one that turns green after the day's e-mail waits for the next day.
- A holding that drops back to or below the minimum and later passes it again counts as new again. A changed minimum applies from the next check.

## Fund maturity reminder

Funds can have a [maturity date](Features#investments-investimentos). Every day at **08:00 São Paulo time** the server looks for active funds that mature today or in exactly the number of days set in **Antecedência (dias)**, and sends one e-mail listing them with their wallet, current value and date. So each fund is announced twice: once ahead of time and once on the day.

- A fund past its maturity gets no further reminder, and neither does a fully redeemed one.
- Only exact days count. A fund added when it is already closer than your number of days is announced only on the day it matures, and a day on which nothing could be sent (e-mail off, server down at 08:00) is not made up for later.

## Never twice

Every report and alert is recorded before it is sent, uniquely per user, kind and period. A restart, a second server instance or a re-run never sends the same e-mail twice, and a send that fails releases its record so the next run retries.

Schedules for all jobs are on [Background jobs & market data](Background-jobs-and-market-data).
