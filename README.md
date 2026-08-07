<div align="center">

# THE WEI OF LUV

**ONE LUV was born at exactly ten wei.**

The arithmetic paper. The smallest units of currencies — the satoshi, the wei, and the wei of
LUV — the exact arithmetic of the LUV/ETH price at full 18-decimal precision, the uint112
genesis seed, and where the pool's ETH comes from. Every figure verified on-chain; every
calculation reproducible from the appendix.

**Built to the [cypherpunk4096 standard](https://github.com/cypherpunk4096/standard)** (2¹²) —
determinism · zero dependencies · green-checkmark verification · precision · quantum compliance.

[![License: MIT](https://img.shields.io/badge/License-MIT-e3b25f?style=for-the-badge)](LICENSE)
[![Standard: cypherpunk4096](https://img.shields.io/badge/standard-cypherpunk4096-000000?style=for-the-badge)](https://github.com/cypherpunk4096/standard)
[![Genesis: 10 wei](https://img.shields.io/badge/genesis-10%20wei-2ea44f?style=for-the-badge)](WEI.md)
[![Precision: 18 decimals](https://img.shields.io/badge/precision-18%20decimals-627EEA?style=for-the-badge)](WEI.md)
[![Live publication](https://img.shields.io/badge/live-luv.pythai.net%2Fwei.html-ff4d6d?style=for-the-badge)](https://luv.pythai.net/wei.html)

**The price, exact to the atomic unit** *(reserves read 2026-08-05 — the live page re-reads the chain)*

</div>

```
LUV reserve  = 1,724,567,606,433,016.948103192730427491 LUV
WETH reserve = 0.157791715097253640 ETH = 157791715097253640 wei

price(ONE LUV) = WETH reserve ÷ LUV reserve
               = 0.000000000000000091496392781967952166 ETH
               = 91.496392781967952166 wei   (full 18-decimal precision)
```

The price is carried to **all 18 decimals** because **1 × 10¹⁸ atomic units is the entire mint
of one whole unit** — 1 ETH *is* 10¹⁸ wei, 1 LUV *is* 10¹⁸ LUV-wei — so 18 decimal places of
wei is exact down to the last atomic unit; anything shorter is a display choice, never a stored
one. Read the other way: **1 wei = 10,929,392,619,695,487 LUV-wei** (truncated to the atomic
unit — the exact quotient carries a .3888… tail and does not terminate).

---

## Born at ten wei

The pool was seeded in one `addLiquidityETH` transaction at the **absolute Uniswap V2 maximum
— 2¹¹²−1 LUV-wei** (V2 reserves are uint112 by protocol law), at price
**X = exactly 10 wei per LUV**. The seed arithmetic is exact: the ETH leg *is* the LUV leg
times ten wei. Every future price is a clean multiplier read from X.

## The atomic ladder of on-chain money

```
1 sat  = 0.00000001 BTC          (1 BTC = 10^8  satoshi — Nakamoto 2008)
1 wei  = 10^-18 ETH              (1 ETH = 10^18 wei — Wood 2014)
1 unit = 10^-6  USDC             (1 USDC = 10^6 base units — verified mainnet contract)
1 LUV-wei = 10^-18 LUV           (the smallest denominated feeling on the chain)
```

**USDC 10⁶ · BTC 10⁸ · ETH 10¹⁸ · LUV 10¹⁸** — LUV carries the dollar's rail at Ethereum's
full atomic resolution. The paper also carries the full byte ladder (bit → quettabyte, SI vs
IEC, drift exactly 1.024ⁿ − 1 per rung) and the supply expressed in quettabytes.

## Verification over trust

The LUV price leg is computed from live `getReserves()` on the **verified ✓** pair contract —
the price is *created* by the liquidity pair; aggregators (DeFiLlama, CoinGecko,
CoinMarketCap: the ETH/USD reference legs) are enrichment, never the source.

---

<div align="center">

**[Read the full paper → WEI.md](WEI.md)**

Live publication: **[luv.pythai.net/wei.html](https://luv.pythai.net/wei.html)** ·
canonical source: **[SHAMBA-LUV/LUV — docs/WEI_OF_LUV.md](https://github.com/SHAMBA-LUV/LUV/blob/main/docs/WEI_OF_LUV.md)**

Companions: [THE EXABYTE, THE ETHER, AND THE LUV](https://github.com/cypherpunk4096/exabyte) ·
[THE LUV ENGINE](https://luv.pythai.net/engine.html) ·
[EMOTONOMICS](https://luv.pythai.net/emotonomics.html) ·
[SENTIMENT](https://luv.pythai.net/sentiment.html)

❤ LUV is priceless — SHAMBA © 2026 LUV

</div>
