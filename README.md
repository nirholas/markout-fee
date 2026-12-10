# MarkoutFee

MarkoutFee is a Uniswap v4 dynamic-fee hook that grades each swap by whether the price kept moving the same way afterwards, keeps a running toxicity score from those verdicts, and charges the next swap a fee that rises with the score.

**Unaudited.** No third party has reviewed this code. This repository publishes no deployed address: the deterministic addresses in `hook.json` have no code at them, so you mine a salt and deploy your own copy.

- **Site:** https://markout-fee.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/MarkoutFeeHook.sol`](src/hooks/MarkoutFeeHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
| --- | --- |
| Callbacks | `afterInitialize`, `beforeSwap`, `afterSwap` (3 of 14) |
| Address mask | `0x10c0` (`AFTER_INITIALIZE` 1<<12, `BEFORE_SWAP` 1<<7, `AFTER_SWAP` 1<<6) |
| Fee | Dynamic. Each swap pays `baseFee + maxSurcharge * toxicity`, capped at the 100% protocol maximum. The pool must be created with `LPFeeLibrary.DYNAMIC_FEE_FLAG`. |
| Where the fee goes | To in-range liquidity providers. It is an LP fee override: the hook takes none and no return-delta flag is set. |
| Funds | None held. Its storage is the last-swap mark and a toxicity score per pool. |
| Pools served | Any number. Each pool key is configured separately with its own five parameters. |
| Signal | The pool's own tick history only. No oracle, no external data. |
| Admin | None. No owner, no pause, no upgrade path. |

## What it does not do

- It does not price a swap from the swap itself. Size, volatility and gas play no part; the fee comes only from the score earned by earlier swaps.
- It does not grade a swap until a later swap arrives, and the evidence is the tick that later swap leaves behind, so it includes that swap's own price impact.
- It does not grade swaps that follow each other closer than `minHorizon`. Every swap replaces the stored mark whether or not it was graded, so a pool whose swaps usually arrive less than `minHorizon` seconds apart rarely updates its score (a new pool stays at `baseFee`).
- It does not tell informed flow from a trend. A sustained one-directional run grades as informed.
- It does not react quickly to a change of regime: the score is an exponentially weighted average (`alphaWad` per verdict), so the old fee persists until it catches up.
- It does not work on a static-fee pool: initialization is rejected with `NotDynamicFee`.
- It does not allow its five parameters to change once the pool exists.

## How it works

Every dynamic-fee hook published so far prices a swap from something observable at the moment it arrives: the size, the recent volatility, the gas it bid, the distance from an oracle. All of those are proxies for the question that actually matters, which is whether the person on the other side knew something. None of them measure it, because at the moment a swap arrives that fact has not happened yet.

It has happened a few seconds later. If a swap pushed the price down and the price kept falling, the seller was right and the liquidity that filled them lost; that is an informed trade, and it is the cost the LP literature calls adverse selection. If the price came back, the swap was noise and the fee it paid was pure revenue.

This is the markout that every market maker computes on their own flow, and a pool has everything needed to compute it: the tick it was left at, and the tick it is at now. So this hook grades each swap after the fact. On the next swap it compares the current tick to the tick the previous swap left behind, decides whether that swap was informed, and folds the verdict into an exponentially weighted average.

The fee it quotes is: fee = baseFee + maxSurcharge * toxicity A pool whose flow is mostly retail converges toward `baseFee` and becomes cheap. A pool being picked off converges toward the cap and becomes expensive, without anybody deciding that, and without an oracle to manipulate or a governance process to capture. The score is public, so anything else on-chain can read a pool's measured toxicity rather than guessing at it.

Two details keep the measurement honest. A verdict is only recorded once `minHorizon` seconds have passed, because a comparison inside the same block is measuring the swap's own price impact rather than what happened next. And the verdict is graded by magnitude rather than treated as a coin flip: a move that continues by a tenth of a tick is weak evidence, a move that continues by a hundred ticks is strong, so the observation is scaled and clamped instead of being rounded to a yes or a no.

{FlowClassifierHook} measures a related quantity and deliberately does nothing with it; this hook is the other half of that pair, the one that acts on what it measures. The hook takes no fee for itself, custodies nothing, and has no privileged role. `baseFee`, the cap, the smoothing and the horizon are fixed before the pool exists and can never be changed.

## Prior art

Dynamic fees keyed on realized volatility, swap size, price movement or an oracle gap are all well covered, and markout is the standard way a market maker grades its own flow off-chain. Computing markout on-chain, from the pool's own tick history, and feeding it back as the pool's fee, is the contribution here. It is the difference between reacting to a proxy for adverse selection and measuring the thing itself.

## Where it does not help

The verdict on a swap arrives with the next swap, so a pool that trades once a day prices today's flow on yesterday's evidence, and a pool with no second swap never grades the first. It is a lagging signal by construction: a regime change is paid for at the old rate until the average catches up. Note also that a sustained one-directional run grades as informed, because every swap in it is followed by one pushing the same way. That is the intended reading rather than a flaw, but it does mean a pool tracking a strong trend will quote its trend-following flow expensively even when that flow is not picking anyone off.

## Using it

The constructor takes one argument, the chain's Uniswap v4 `PoolManager`. The address must carry the `0x10c0` permission bits, so it is deployed with a mined CREATE2 salt (`script/Deploy.s.sol` mines it and resolves the `PoolManager` from the chain id).

Uniswap v4 removed `hookData` from `initialize`, so per-pool parameters arrive out of band. Call `configure` for a pool key whose pool does not exist yet, then initialize. Once the pool exists the terms are final. Until then anyone can call `configure` again for the same key and replace them, so configure and initialize in one transaction (or read `configOf` right before you initialize).

```solidity
MarkoutFeeHook hook = new MarkoutFeeHook{salt: salt}(poolManager);

hook.configure(
    key, // key.fee must be LPFeeLibrary.DYNAMIC_FEE_FLAG and key.hooks the hook
    MarkoutFeeHook.Config({
        baseFee: 500,          // 0.05% while measured flow is harmless
        maxSurcharge: 9_500,   // up to 1.00% in total at a toxicity of 1
        alphaWad: 0.1e18,      // each verdict moves the score by 10%
        minHorizon: 60,        // seconds before a swap can be graded
        saturationTicks: 50    // 50 ticks of continuation reads as fully informed
    })
);

poolManager.initialize(key, startingSqrtPriceX96);
```

Read the measurement with `toxicityOf(id)` (WAD, 1e18 = fully informed), `gradedCount(id)`, `quoteFee(id)`, `previewGrade(id)` and `feeAtToxicity(id, toxicityWad)`. The hook emits `FlowGraded` and `FlowPriced`.

### Parameters

| Parameter | Type | Units |
| --- | --- | --- |
| `baseFee` | `uint24` | hundredths of a bip (`3000` = 0.30%), the fee at zero toxicity |
| `maxSurcharge` | `uint24` | hundredths of a bip, added at a toxicity of 1. `baseFee + maxSurcharge` must stay below 1,000,000 |
| `alphaWad` | `uint64` | fixed point, `1e18` = 1.0. In (0, 1e18]: the weight of each new verdict |
| `minHorizon` | `uint32` | seconds a swap must age before it can be graded |
| `saturationTicks` | `uint24` | ticks of continuation scored as fully informed, larger moves are clamped. Not zero |

## What it reverts with

| Error | Meaning |
| --- | --- |
| `FeeTooLarge(uint24)` | A fee was configured above the protocol maximum of 100%. |
| `InvalidSaturation()` | `saturationTicks` of zero would make every move maximally informed. |
| `InvalidSmoothing()` | `alphaWad` must be in (0, 1e18]: zero never learns, above one overshoots. |
| `NotDynamicFee()` | The hook was attempted to be initialized with a non-dynamic fee. |
| `PoolAlreadyInitialized()` | The pool already exists, so its configuration is final. |
| `PoolNotConfigured()` | The pool was initialized without a configuration for this hook. |
| `SurchargeTooLarge()` | `baseFee + maxSurcharge` must leave room under the 100% protocol maximum. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 3 of the fourteen:

- `afterInitialize`
- `beforeSwap`
- `afterSwap`

Mask: `0x10c0`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # MarkoutFee
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # mev, dynamic-fee, markout, adverse-selection, oracle-free
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/markout-fee
cd markout-fee
forge build
forge test
```

Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage). The tests were run with Foundry 1.10.1.

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs `PRIVATE_KEY` in the environment and a funded deployer on the target chain. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** The hook extends OpenZeppelin's `BaseHook` from the `uniswap-hooks` library and is tested against a real `PoolManager`. No third party has reviewed it. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

## FAQ

### What is MarkoutFee?

A Uniswap v4 hook (`MarkoutFeeHook`) that overrides the pool's LP fee on every swap. The fee comes from a toxicity score the pool computes from its own past swaps, not from the incoming swap.

### How does it decide that a swap was informed?

When a swap lands, the hook compares the tick it leaves with the tick the previous swap left. If the price moved further in the direction the previous swap pushed it, that swap is scored as informed, scaled by the distance and clamped at `saturationTicks`. If the price came back, it scores zero. This is a markout, the standard way a market maker grades its own flow.

### What fee does it charge?

`fee = baseFee + maxSurcharge * toxicity`, where toxicity runs from 0 to 1 (WAD) and the result is capped at the 100% protocol maximum. A new pool starts at `baseFee`.

### How quickly does the fee react?

Slowly by design. Each graded swap moves the score by `alphaWad` of the gap between the score and the new verdict. A swap is graded only if at least `minHorizon` seconds have passed since the previous swap, and the verdict arrives with the next swap, so a regime change is charged at the old rate until the average catches up.

### Why does the pool have to use a dynamic fee?

Only a pool created with `LPFeeLibrary.DYNAMIC_FEE_FLAG` lets a hook set the fee per swap. The hook rejects other pools at initialization with `NotDynamicFee`.

### Does the hook keep any of the fee?

No. The override sets the pool's LP fee, which is paid to in-range liquidity. The hook sets no return-delta flag and holds no tokens.

### Can I read a pool's toxicity score on-chain?

Yes. `toxicityOf(id)` and `gradedCount(id)` are public, `quoteFee(id)` returns the fee the next swap would pay, `previewGrade(id)` shows what the pending swap would score now, and `feeAtToxicity(id, x)` evaluates the fee curve at any score.

### Can the parameters change after the pool exists?

No. `configure` reverts with `PoolAlreadyInitialized` once the pool exists. Before that it has no one-shot guard, so anyone can call it again for the same key and overwrite the terms: configure and initialize in one transaction.

### Which permission bits does it need, and is it deployed or audited?

`afterInitialize`, `beforeSwap` and `afterSwap`: mask `0x10c0`. It is unaudited and this repository lists no live deployment. `forge test` runs 13 tests, and `script/Deploy.s.sol` takes only the `PoolManager` for the current chain.

<!-- three.ws:growth -->
## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/markout-fee/issues) or [start a discussion](https://github.com/nirholas/markout-fee/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
