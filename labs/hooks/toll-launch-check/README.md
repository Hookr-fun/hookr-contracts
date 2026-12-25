# Toll Launch Check

A read-only check that refuses **buys** of a pool's token while the first-block share or the funding-linked share that one detector recorded for that token in an ERC-8470 registry is over the pool's limits, and only for a fixed number of blocks after launch. After that window it allows every buy, for good. It never refuses a sell, takes nothing and adds no fee.

This is the policy-module form. The same check as an advisory for `HookrRoot` lives in Toll's own repository, as [CONTRIBUTING](../../../CONTRIBUTING.md) asks: [t0ll-xyz/toll-launch-check `hookr-advisory/`](https://github.com/t0ll-xyz/toll-launch-check/tree/4466e15d789758f8ca319bf49b7cc2afb0ee41a7/hookr-advisory), submitted with the advisory submission template.

| Form | Where | Interface | Builds with |
| --- | --- | --- | --- |
| Policy module | [`src/`](./src), [`test/`](./test) | `IHookrModuleV1`, from [`labs/templates/module`](../../templates/module) | solc 0.8.26, the `labs/` project |

ERC-8470 defines the two shares this way:

- **First-block share:** "Share of total supply acquired in the block of the token's first trade, by accounts other than the pool and the venue."
- **Funding-linked share:** "Share of total supply held at the observed block by accounts that share a funding source, within H transfers of native currency, with the creator or with another holder in the set." The detector pinned here writes it with H = 1 (`param` 1).

High values of these two shares are what a bundled launch leaves behind. The check does not decide whether a launch was bundled. It compares two recorded numbers with two limits.

## The decision

On a sell: allowed, before anything is read. On a buy at or after the window's end: allowed, before anything is read. On a buy inside the window, the registry is read for the pool's subject token:

| Registry state for the token | Result |
| --- | --- |
| The detector has no observation of it | `blockUnread == false`: allowed. `blockUnread == true`: refused, reason `not-observed` |
| First-block share > `maxFirstBlockBps` (limit not 0) | refused, reason `first-block-share` |
| Funding-linked share > `maxFundingLinkedBps` (limit not 0) | refused, reason `funding-linked-share` |
| Otherwise | allowed |

The first-block share is checked first; the funding-linked share is read only when its limit is on. A share equal to its limit is allowed. A finding the detector's latest observation does not carry (`type(uint256).max`) counts neither way. The module has a `check` view that returns the decision with its reason and share, without refusing anything.

## The window: `activeForBlocks`

Every pool sets `activeForBlocks`, a `uint32` count of `block.number` blocks. The check applies while `block.number < start + activeForBlocks` and never after; from that block on every buy is allowed without a registry read, and nothing can switch the check back on. **0 is rejected as invalid config**, so every pool's check has an end, and so is anything over `MAX_ACTIVE_FOR_BLOCKS` = 100,000 blocks, the longest liquidity lock `HookrRoot` lets a Rules contract set.

The module keeps no state, so its config carries `startBlock` next to `activeForBlocks`. `validateStack`, which runs when the pool's stack is created, refuses a `startBlock` after that block and a window already over in it, so the check ends at most `activeForBlocks` blocks after the stack is created. `startBlock` 0 is rejected too.

`block.number` is the chain's `NUMBER` opcode. Hookr's own types note that on Arbitrum-style chains it is the parent chain's height ([`hookr-1/src/types/HookrTypes.sol:77-78`](../../../hookr-1/src/types/HookrTypes.sol)), so a window's length in time depends on the chain. On Robinhood Chain that is about 12 seconds a block (Hookr's figure), so the longest window is about 14 days. The fork tests below run under forge, whose `block.number` is the fork's block number.

## What it reads

One function of an [ERC-8470 Token Launch Observations](https://eips.ethereum.org/EIPS/eip-8470) registry, `latestFinding(chainId, token, detector, kind, param)`, once or twice per buy inside the window:

| Read | `kind` | `param` |
| --- | --- | --- |
| First-block share | `keccak256("erc.launch-observations.first-block-share")` | 0 |
| Funding-linked share (only when that limit is on) | `keccak256("erc.launch-observations.funding-linked-share")` | 1 |

Both shares are basis points of total supply. The registry and the detector are constructor immutables, so they are part of the runtime code that is pinned by code hash. On Robinhood Chain (4663):

| | Address |
| --- | --- |
| ERC-8470 registry | `0x730E3C356299c9203cB042F6C0A9274aeABf9AF3` |
| Detector (Toll) | `0x02593AbFf31f4E8eC1D5c2F297a347C51ef06E5c` |

The registry is open, and it keys every observation by the address that recorded it. Toll's detector is an off-chain process that reads launches from the chain and records observations of them, each with the block it read at; it can record a token again later, and the newest observation is the one read here. Only the pinned detector's findings count; the test suite shows that another writer's findings are ignored.

## The module

Source: [`src/TollLaunchCheckModule.sol`](./src/TollLaunchCheckModule.sol), for the `IHookrModuleV1` interface in `src/` that [PREVIOUS_RELEASES.md](../../../PREVIOUS_RELEASES.md) describes. It is the logic of [t0ll-xyz/toll-launch-check](https://github.com/t0ll-xyz/toll-launch-check) (MIT) recast in the module template's shape.

The config is the ABI-encoded `Config` struct in the source: the pool id and the three addresses `validateStack` checks it against, then the limits and `blockUnread` above, then `uint64 startBlock` (not 0, not after the stack's block) and `uint32 activeForBlocks` (not 0).

`MODULE_VERSION` is 2 and the schema string is `labs.toll-launch-check.config.v2`. A refusal is a revert from `beforeSwap` with `LaunchCheckRefused(token, reason, value)`. A sell returns an all-zero result before the config is decoded or the registry is read. A buy at or after the window's end returns before the registry is read. Unlike the advisory, a registry that reverts makes a buy inside the window revert. `validateStack` returns every cap as zero, and also refuses a config bound to another pool or address. Registration it would need: read-only, `PHASE_BEFORE_SWAP`, all caps 0, a callback gas limit of 150,000.

[`test/TollLaunchCheckModule.t.sol`](./test/TollLaunchCheckModule.t.sol): 36 tests (4 fuzz) against a mock registry, including the window: a zero window, a window over 100,000 blocks or a zero start is rejected; `validateStack` refuses a start after its block and a window already over; a buy is refused at the window's last block and allowed from its end, also 10,000,000 blocks later, where `check` says `expired`; an unread coin with `blockUnread` is allowed after the window; after the window a reverting registry is not read; the window decides over fuzzed lengths and blocks; sells are never refused. [`test/TollLaunchCheckModule.fork.t.sol`](./test/TollLaunchCheckModule.fork.t.sol): 12 tests against the live registry.

Module gas: a STATICCALL into `beforeSwap` with 150,000 gas, one case per test, forked at the head of Robinhood Chain on 2026-11-23, forge 1.8.6:

| Case | Gas |
| --- | --- |
| Buy, both shares under the limits (two reads) | 42,525 |
| Buy refused on the first-block share (one read) | 27,376 |
| Buy of a coin the detector never observed (one read) | 13,902 |
| Sell (no read) | 4,035 |
| Buy after the window (no read) | 7,042 |

```sh
forge test --root labs --match-path 'hooks/toll-launch-check/*' -vv
forge test --root labs --fork-url <robinhood chain rpc> --match-path 'hooks/toll-launch-check/*' -vv
```

## Pinned observations

The fork suite pins two of the detector's observations by id; a recorded observation does not change:

- Observation 114, token `0x4Ad0…091C`: first-block share 3,356 bps, funding-linked share 0. A buy is refused at a 2,500 limit and its sell passes.
- Observation 77, token `0x4EC6…5Eae`: first-block share 209 bps, funding-linked share 0. A buy passes.

The token `0xdead` has no observation, so its buys follow `blockUnread`. It also checks that 114 and 77 are still each token's latest observation.

## What is unproven

- **No pool can use it today.** The module needs a catalog registration and a sealed profile that names it.
- **Early buys are unread.** In Toll's operation the detector records a launch about 17 to 20 minutes after it, so earlier buys take the `not-observed` branch and `blockUnread` alone decides them. With `blockUnread = true` a pool's launch dev buy is refused. The tests show the branch, not the latency.
- **The window in time.** `activeForBlocks` counts `block.number` blocks, about 12 seconds each on Robinhood Chain by Hookr's figure; the tests do not measure it.
- **Coverage and trust.** A token the detector never records stays unread forever. The check believes the pinned detector's numbers; the registry stores the block each was read at so anyone can recompute them, but nothing on chain does.
- **Latest observation only.** The decision uses the detector's latest observation of the token.
