# Finance tool picker

Use this skill to choose a financial data provider. It compares directory entries and does not supply a live quote, trade or buy data.

## Install

Review [SKILL.md](SKILL.md) before installing. With Node.js installed, run the following in your project.

```sh
npx skills add lilsoli/agent-tool-map-skills --skill finance-tool-picker
```

## Try these requests

- Find a free, keyless source of daily EUR/USD reference rates. Show the start date and any gaps in coverage.
- Compare an API that returns a converted amount with one that only returns a rate. Identify which inputs each needs.
- Find filing data for annual revenue. Keep the filing date separate from the fiscal year and check the unit.

A useful answer names the source, shows what the listing confirms, and flags unknown fees, licensing or delays. Only send public keywords. Never submit account details, portfolio data or credentials.

[Historical rate guide](https://skills.agenttoolmap.com/guides/historical-exchange-rates/) · [Financial filings and indicators](https://skills.agenttoolmap.com/guides/company-data-and-macro/)
