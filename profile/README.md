# nectar

**Committed exit liquidity for tokenized collateral on Stellar.**

Lending markets can only list an asset if someone will buy its collateral in a liquidation. Nectar sells that
promise as a product: markets and issuers pay for **commitment lines** — capacity that is guaranteed to
absorb liquidations at a discount — and depositors fund those lines from a USDC vault split into a
**Senior** tranche (protected, lower yield) and a **Junior** tranche (first-loss, higher yield).

| Role | What they do | What they earn |
|---|---|---|
| Depositors | Supply USDC to Senior or Junior | Line premiums, liquidation discounts, base yield |
| Markets & issuers | Buy commitment lines for their collateral | Credible liquidations, so the asset can be listed |
| Operators | Run bonded keepers that trigger atomic executions | Execution fees, without ever holding user funds |

**Design principles.** Keepers never custody funds: every fill, repay and withdraw settles atomically in one
transaction. Collateral is only bought at a discount and marked at the lower of cost or market. The circuit
breaker trips when the oracle is stale or the two Reflector feeds disagree. Admin is a 3-of-5 multisig behind a timelock, and withdrawals can never be blocked by an admin.

## Repositories

| Repo | What |
|---|---|
| [nectar-contracts](https://github.com/NectarLabsio/nectar-contracts) | Soroban contracts (v2): NectarPool, OperatorRegistry, Timelock, Blend modules |
| [nectar-keeper](https://github.com/NectarLabsio/nectar-keeper) | Go operator daemon and SDK |
| [nectar-app](https://github.com/NectarLabsio/nectar-app) | Web app: [nectarlabs.io](https://nectarlabs.io) and [testnet.nectarlabs.io](https://testnet.nectarlabs.io) |
| [nectar](https://github.com/NectarLabsio/nectar) | v1 (SCF #42 Tranches 1–2), tag `audit-freeze-v1` |

## Links

[App](https://nectarlabs.io) · [About](https://nectarlabs.io/about) · [Docs](https://nectarlabs.io/docs) ·
[Security](https://nectarlabs.io/security) · Funded by the Stellar Community Fund (SCF #42)

Report vulnerabilities privately: [SECURITY.md](https://github.com/NectarLabsio/.github/blob/main/SECURITY.md)

---

*Committed liquidity, verifiable settlement.*
