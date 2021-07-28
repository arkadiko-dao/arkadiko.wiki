All documentation related to the product, incentives, governance token etc can be found on https://docs.arkadiko.finance/

We are aiming for a mainnet release in Q4. The following priorities still need to be finished:

- Vault overview page (too many actions with same visibility/hierarchy, burning is confusing etc)
- Onboarding
- Liquidity/Pool overview (UI only)
- 10-day staking cooldown?
- Run through all TODOs in code

Documentation:
- Make flow chart of how Arkadiko makes money
- Make simulation of how 10% stacking yield postively impacts liquidation risk
- Make chart of initial liquid supply

The following needs to be tested thoroughly with real data:
- Collateral auctions
- Debt auctions
- PoX cycle payouts
- Check all list lengths and constraints 
- Check all dynamic contract resolutions (e.g. .arkadiko-dao contract-call). Will they always resolve to the correct address?

The following can be launched post mainnet launch:

- xSTX staking pool?
- Stable Swap (smart contracts + UI)
