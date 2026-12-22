<p align="center">
  <img src="./banner.jpg" alt="Veris: Private AI. Verifiable actions." width="100%">
</p>

<h3 align="center">The trust layer for private AI agents that handle money</h3>

AI agents are starting to trade, pay and use apps for people. Private AI keeps what they think secret, which also makes it hard to see whether they can be trusted. Veris checks the agent without seeing its secrets.

### How it works

1. **The agent asks first.** Before each trade, payment or app call, it asks Veris.
2. **Was it really the agent's own AI?** Veris checks the signed receipt from the agent's private AI provider (Phala today).
3. **Is it within the limits?** Veris checks the action against the rules the owner set, and answers allow or block.
4. **What really happened?** Every hour Veris compares the wallet's real activity on Robinhood Chain with what was allowed. A clean record earns a trust badge that others can check.

Veris is advisory. It never holds keys or funds, and it can't stop a transaction: an agent that ignores a "block" or doesn't ask is shown on its record.

### Status

Live at [verisproof.org](https://verisproof.org), and still in active development. Log in with your wallet: each account gets 5 free checks, then a check costs $0.05 in USDG.

[Website](https://verisproof.org) · [Developer guide](https://verisproof.org/docs) · [X](https://x.com/verisproof)

### Open source

These repositories are the first public release, from when Veris was a report card for trading agents. They don't contain the trust layer described above.

| Repo | What |
|---|---|
| [engine](https://github.com/verisapp/engine) | The first release of the rule calculations, with an invented sample agent (MIT) |
| [registry](https://github.com/verisapp/registry) | The Robinhood Chain stock tokens and price pools Veris reads, as plain JSON (CC0) |
| [platform](https://github.com/verisapp/platform) | The earlier report-card app (AGPL-3.0) |

Found a missing token or a calculation that looks wrong? Open an issue or a pull request in that repository.

<sub>A badge describes past behaviour against the owner's limits. It is not a promise of future results and not financial advice.</sub>
