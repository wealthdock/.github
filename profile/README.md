# wealthdock
 
**Personal wealth management that brings bank accounts, cash, real estate, and vehicles together in one place — with line-item detail that typical finance apps don't offer.**

---
 
## What we're building
 
Most finance apps are good at one thing: some aggregate bank accounts and contracts, others scan receipts. None combine full multi-account wealth management (bank accounts, cash, real estate, vehicles, investments) with the kind of line-item detail that turns a single lump-sum purchase into what was actually bought. wealthdock is the dock where all of it comes together — a central view of net worth across every asset you own, with the option to go as granular as a single item on a single receipt.
 
## Repositories
 
| Repo | Description |
|---|---|
| [`wealthdock`](https://github.com/wealthdock/wealthdock) | Main product — a central wealth-management dashboard bringing together bank accounts (multi-banking), real estate, vehicles, cash, and investments. Tracks net worth across all asset classes over time. |
| [`wealthdock-server`](https://github.com/wealthdock/wealthdock-server) | Self-hostable backend — cross-device sync, bank-API integration, data storage, auth, and encryption of sensitive financial data. |
| [`receipt-itemizer`](https://github.com/wealthdock/receipt-itemizer) | OCR and line-item parsing of receipts — breaks a purchase down into individual line items with per-item categorization instead of one lump sum. Works fully standalone. |
| [`cash-ledger`](https://github.com/wealthdock/cash-ledger) | Manual cash tracking — quick-entry for cash spending and income, with a running balance. Standalone for cash-only users. |
| [`contract-detector`](https://github.com/wealthdock/contract-detector) | Detects recurring contracts and subscriptions from any transaction stream, flags price increases, and reminds about cancellation windows. |
| [`shared-expense-splitter`](https://github.com/wealthdock/shared-expense-splitter) | Splits shared expenses among roommates or groups, with settlement suggestions. Fully standalone. |
| [`budget-forecaster`](https://github.com/wealthdock/budget-forecaster) | Forecasts future account balance and spending from historical category data, regardless of where the transaction history comes from. |
 
## How the repos fit together
 
```text
Core product                          Add-on modules (each standalone-usable)
─────────────                         ────────────────────────────────────────
wealthdock            ◀────────────   receipt-itemizer      (itemized receipts)
(dashboard, net worth,  optionally     cash-ledger            (manual cash entries)
 all asset classes)      plugs in      contract-detector      (subscription detection)
      │                                shared-expense-splitter (group expense splitting)
      ▼                                budget-forecaster      (spend/balance forecasting)
wealthdock-server
(sync, bank API,
 auth, storage)
```
 
- **`wealthdock`** is the core product — the dashboard a user opens to see everything they own, across accounts and physical assets, in one net-worth view.
- **`wealthdock-server`** is the backend it depends on for multi-device sync and live bank-account integration.
- The remaining repos are **independent modules**: each works entirely on its own (a photo in, structured data out for `receipt-itemizer`; manual entries for `cash-ledger` or `shared-expense-splitter`), but each can also feed its output into `wealthdock` for a more detailed combined view. None of them require each other.
## Getting started
 
- Want the full picture across your accounts and assets? Start with [`wealthdock`](https://github.com/wealthdock/wealthdock).
- Only need itemized receipt scanning, cash tracking, or expense splitting on their own? [`receipt-itemizer`](https://github.com/wealthdock/receipt-itemizer), [`cash-ledger`](https://github.com/wealthdock/cash-ledger), and [`shared-expense-splitter`](https://github.com/wealthdock/shared-expense-splitter) work without any of the other repos.
- Self-hosting for a team or household? See [`wealthdock-server`](https://github.com/wealthdock/wealthdock-server).
## Contributing
 
We welcome contributions across all repositories — new bank/API integrations, categorization improvements, receipt-parsing accuracy, and forecasting models. See each repository's `CONTRIBUTING.md` for specifics, or the shared guidelines in this organization's [`.github`](https://github.com/wealthdock/.github) repo.
