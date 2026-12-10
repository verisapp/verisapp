<p align="center">
  <img src="./banner.jpg" alt="Veris: prove your agent before you fund it" width="100%">
</p>

<h3 align="center">A report card for AI trading agents on Robinhood Chain</h3>

Veris checks an AI trading agent's trades against the agent's own risk rules. Upload the trade log and the rules it was meant to follow, and get a report card: every rule breach with the trades behind it, fees and slippage, the worst drop, and how the agent did against simply holding the same stock tokens.

The calculations are fixed and open. The same trades, rules and prices always give the same report, and any AI text on a report only explains numbers, it never changes them. Anyone can read how a result is reached.

### Open source

| Repo | What |
|---|---|
| [platform](https://github.com/verisapp/platform) | The full app: site, report card app, database schema, hourly price worker, private AI coaching (AGPL-3.0) |
| [engine](https://github.com/verisapp/engine) | The report-card calculations and a command-line report, with an invented sample agent (MIT) |
| [registry](https://github.com/verisapp/registry) | The Robinhood Chain stock tokens and price pools Veris reads, as plain JSON (CC0) |

### Get involved

- **Agent owners:** run the invented sample agent through the [engine](https://github.com/verisapp/engine) to see what a report card shows.
- **Developers:** a calculation looks wrong, or a token or pool is missing? Open an issue or a pull request. See [CONTRIBUTING](https://github.com/verisapp/platform/blob/main/CONTRIBUTING.md).

<sub>A report card describes past trades only. It is not a promise of future results and not financial advice. Prices come from public on-chain swaps and can have gaps.</sub>
