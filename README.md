# VaultPilot

VaultPilot helps Torn players spread cash across stocks, build benefit blocks, and preview withdrawal gains or losses after fees.

[Install or update VaultPilot in Tampermonkey](https://raw.githubusercontent.com/sLurpiixD/torn-stock-vault-releases/main/torn-stock-vault.user.js)

## Getting started

1. Install the userscript and open [Torn’s Stocks page](https://www.torn.com/page.php?sid=stocks). If you have the older **Torn Stock Vault – Block Goals** script, disable that copy before refreshing.
2. Open **Settings → Vault** to choose stocks, a deposit strategy, a withdrawal strategy, and how much cash to keep.
3. In **Protection**, choose a benefit goal and the percentage of each deposit to put toward it. Enable block protection to reserve shares.
4. Preview the orders. Each trade requires a click. If Torn leaves an order unconfirmed, check your transaction history before reloading and trying again.

## Trading safeguards

- **Keep** accepts amounts such as `$1,000,000`, `1,000k` and `1m`. Invalid entries leave the saved reserve unchanged. Clearing the field sets it to zero.
- **Smart Mode** requires 30 consecutive daily price records ending today or yesterday UTC. A missing or stale signal can leave cash unspent.
- **Rebalance** targets movable shares. It rechecks buy quotes and signals before selling. Purchases are capped by sale receipts or the observed wallet increase, up to the planned after-fee proceeds. If an order pauses, check your holdings and wallet before recalculating.
- **Portfolio P&L** checks Torn’s current purchases on Sync New, Full Sync and once on opening Stocks with saved history and the portfolio enabled. It falls back to matching logs when necessary. Expand the unresolved count for ticker details and a subtotal of holdings with known costs. The full total stays Unknown until every position is accounted for. Withdrawal checks still require verified purchase order.
- **Quick Trade** pauses when a quote changes. If the page still shows an old share count after a trade, refresh and confirm the new balance before trading again.

## Withdrawals

**Prefer break-even, then cover the shortfall** lists qualifying sales first. Select **Include shortfall sales** to review additional sales that may realize a loss. Break-even checks require a Torn API key to verify purchase costs. Shares with unverified costs are excluded under both break-even policies.

[Report a problem](https://github.com/sLurpiixD/torn-stock-vault-releases/issues) with your script version and steps to reproduce it. Remove API keys and private account details from screenshots.

## Credits

**sLurpiixD** maintains VaultPilot, a fork of [Smart Stock Vault](https://greasyfork.org/en/scripts/564798-smart-stock-vault) by **Noobler [3661908]**, based on **Stock Manager & Advisor** by **TheALFA [2869953]**.

[MIT license](./LICENSE)
