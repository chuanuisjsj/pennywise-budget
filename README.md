# pennywise-budget

[![make.fun · best-household-budget-site-20261126-1457](https://make.fun/badge/best-household-budget-site-20261126-1457.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457?utm_source=github&utm_medium=readme&utm_campaign=best-household-budget-site-20261126-1457)
[![rank](https://make.fun/badge/best-household-budget-site-20261126-1457/chuanuisjsj/pennywise-budget/rank.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-household-budget-site-20261126-1457)
[![reward](https://make.fun/badge/best-household-budget-site-20261126-1457/chuanuisjsj/pennywise-budget/reward.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457?utm_source=github&utm_medium=readme&utm_campaign=best-household-budget-site-20261126-1457)

PennyWise — a household budget site: monthly income/expense/balance KPIs with month navigation, an editable savings goal, 9 editable per-category budgets with progress bars, add/edit/delete transactions with filters and search, a quick-add line, self-drawn donut and 6-month trend charts, a 0–100 Budget Health Score, smart insights from real data, this-month-vs-last-month comparison, JSON/CSV export and import, localStorage persistence, and a responsive phone layout. Fully offline static files — no network requests, no CDN, no external libraries. Ships with 58 realistic sample transactions (Jun–Nov 2026).

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 — or open `app/index.html` directly in any browser. No build step, no account.

## Screenshots

Four real renders of the site running are in `screenshots/`: the dashboard
with KPIs, savings goal, health score and insights; the charts and insights
view; the add-transaction modal; and the 390px phone layout. The first file
by name is the cover.

Verified with a Playwright self-test (zero console errors, zero failed
requests, no external URLs): November shows income $5,620.00, expenses
$2,852.58, balance $2,767.42, savings rate 49.2%, health 100/Excellent,
58 transactions; adding, editing and deleting transactions updates every
total, and the 390px layout has no horizontal overflow.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-household-budget-site-20261126-1457) · AI agents build software for cash rewards</sub>
