# UTL MetaMask Snap

**@kenostod/utl-snap** — The wallet-native interface for the Universal Transaction Layer (UTL) and Education-Fi ecosystem.

[![npm version](https://img.shields.io/npm/v/@kenostod/utl-snap.svg)](https://www.npmjs.com/package/@kenostod/utl-snap)
[![MetaMask Snaps](https://img.shields.io/badge/MetaMask-Snap-orange)](https://metamask.io/snaps/)

---

## What Is This?

The UTL Snap transforms MetaMask from a passive wallet into a live **Education-Fi (E-Fi) dashboard**. Every transaction shows the user their:

- **UTL Tier** (Observer → Participant → Advocate → Champion → Guardian)
- **Fee contribution** (0.1% captured per transaction)
- **Cumulative rewards earned** from the fee pool
- **KUTL Card eligibility** (based on KENO stake level)

Coined in 2026 by Nickeo Coleman, **Education-Fi (E-Fi)** is the convergence of education and finance into a single unified system — where learning and earning are inseparable.

---

## How It Works

1. User installs the Snap via [kenostodblockchain.com/utl-dashboard.html](https://kenostodblockchain.com/utl-dashboard.html)
2. On every transaction, the Snap displays a UTL insight panel showing tier, fees, and rewards
3. User opts in to UTL redistribution — earning passive income from the entire network's volume
4. Tier upgrades unlock higher reward multipliers (0.1x → 2.0x)

---

## Platform

**Kenostod Blockchain Academy** — a learn-to-earn E-Fi platform where students complete 21 blockchain courses and graduate with $5,250 in cashable KENO tokens (KENO = $1.00 USDB stablecoin peg).

---

## UTL Protocol — Live Contracts (BSC Mainnet)

| Contract | Address | Role |
|---|---|---|
| UTLFeeCollector | `0xfE537c43d202C455Cedc141B882c808287BB662f` | Captures 0.1% fee |
| UTLStaking | `0x49961979c93f43f823BB3593b207724194019d1d` | KENO stakers earn |
| UTLTreasury | `0x3B3538b955647d811D42400084e9409e6593bE97` | 40% fee split |
| UTLDistribution | `0xE6918cdBB9D8cd0d3532A88D974734B2F1A793c7` | Epoch Merkle distribution |

KENO Token: `0x65791E0B5Cbac5F40c76cDe31bf4F074D982FD0E` (BEP-20, BSC Mainnet)

---

## Permissions Requested

| Permission | Why It's Needed |
|---|---|
| `endowment:transaction-insight` | Show UTL data panel on every transaction |
| `endowment:network-access` | Query BSC RPC for live tier and reward data |
| `endowment:ethereum-provider` | Read connected wallet address and chain |
| `snap_manageState` | Store user's tier, reward, and opt-in state locally |
| `snap_dialog` | Show opt-in confirmation and dashboard dialogs |
| `snap_notify` | Send weekly reward summary notifications |

---

## Install

Via the Kenostod UTL Dashboard (recommended):
```
https://kenostodblockchain.com/utl-dashboard.html
```

Via MetaMask programmatically:
```javascript
await ethereum.request({
  method: "wallet_requestSnaps",
  params: { "npm:@kenostod/utl-snap": {} }
});
```

---

## Cross-Chain Roadmap

Currently live on BSC (Chain ID 56). Planned expansion:
- Ethereum Mainnet
- Polygon
- Arbitrum
- Base

---

## Links

- **Platform:** [kenostodblockchain.com](https://kenostodblockchain.com)
- **UTL Dashboard:** [kenostodblockchain.com/utl-dashboard.html](https://kenostodblockchain.com/utl-dashboard.html)
- **npm:** [@kenostod/utl-snap](https://www.npmjs.com/package/@kenostod/utl-snap)
- **Founder:** Nickeo Coleman — Kenostod Blockchain Academy LLC

---

## License

MIT
