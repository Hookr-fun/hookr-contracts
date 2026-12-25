# Contributing

This repository publishes verified sources, addresses and deployment records of Hookr's deployed contracts. Read, cite and build on them here; propose through an issue or a pull request.

## Proposing a Hook Block

`HookrRoot` is Hookr's shared hook. A pool on it binds a Rules contract, such as the core, and may bind one advisory beside it. A new idea fits one of three places.

- **An advisory.** A contract that implements [`IHookrAdvisory`](./hookr-1/src/interfaces/IHookrAdvisory.sol). It binds a pool's settings when the pool opens, and the hook asks it for bounded advice before and after each swap and before each liquidity addition, through static calls. The registry admits an advisory on `HookrRoot` at its exact code hash, behind a timelock, and a pool binds it at launch. Start from [`TemplateAdvisory.sol`](./hookr-1/test/kit/TemplateAdvisory.sol), the smallest advisory that passes the conformance suite, and inherit [`AdvisoryConformance.sol`](./hookr-1/test/kit/AdvisoryConformance.sol) in its test. It builds against `hookr-1/` with solc 0.8.37, so bring it from a repository of your own, at a pinned commit, with the [advisory submission](https://github.com/Hookr-fun/hookr-contracts/issues/new?template=module-submission.yml) template.
- **A Hook Block in the core.** A change to what `HookrRules` does arrives with a new core. Propose it with the [hook idea](https://github.com/Hookr-fun/hookr-contracts/issues/new?template=hook-idea.yml) template.
- **A hook of your own.** A standalone Uniswap v4 hook at its own address is reviewed for listing on hookr.fun, not admitted to the registry. Start from [`labs/templates/full-hook`](./labs/templates/full-hook) and use the [external hook](https://github.com/Hookr-fun/hookr-contracts/issues/new?template=external-hook.yml) template when it is ready for review. `HookrOwnedRootFactoryV2` deploys a hook of your own with the Hook Blocks built in, in one transaction.

### An advisory that takes a fee

A pool's Rules credit an advisory's whole quote take to the recipient its advice names, so an advisory that takes quote pays Hookr from its own code.

- **The share.** The pool's own `protocolShareBps` of every take, read from its Rules in `bind` and frozen for that pool.
- **Where it goes.** To the account those Rules name as `protocolRecipient()`, in the currency taken, not as a PoolManager claim. Nobody, the author included, can lower the share, change that account or withdraw in a way that leaves the share unpaid.
- **The payment test.** Hookr runs it on the exact code before the registry admits an advisory with a `maxQuoteTakePips` above 0. Run it first and send the result, with the copy of your advisory that keeps its whole take and fails the test. Hookr also reads the verified source for any path that changes the share or the account.

[Blocks that take a fee](https://hookr.fun/docs/integrations/build-a-hook-block#blocks-that-take-a-fee) has the full rule and the test's steps, and Directional Tax is a working example: [`HookrDirectionalTax.sol`](./hookr-1/hook-blocks/directional-tax/src/HookrDirectionalTax.sol) reads the share in `bind`, and [`HookrTaxQueue.sol`](./hookr-1/hook-blocks/directional-tax/src/HookrTaxQueue.sol) pays it. An LP fee surcharge goes to the pool's LPs and owes nothing.

The conformance suite passes only an advisory that takes no quote and refuses no swap. If yours does either, cover the suite's other checks in tests of your own.

## What lands here through a pull request

- Prototypes and templates under [`labs/`](./labs/README.md). CI builds and tests `labs/` as its own Foundry project. A merged pull request there means the code was reviewed and is worth reading; it deploys nothing, lists nothing and admits nothing.
- The gas bench in [`bench/`](./bench/README.md): a figure for a piece it does not measure yet, or a fix to one. `bench/gas-figures.json` is the output of `node bench/gas-figures.mjs`, never edited by hand.
- Fixes and additions to the README, this file, [PREVIOUS_RELEASES.md](./PREVIOUS_RELEASES.md) and the folder READMEs.
- Fixes to the deployment records that a chain read backs up.

## What does not

Sources. The contract sources under [`hookr-1/`](./hookr-1/README.md) are byte-identical to the verified sources of their contracts, and CI checks [`src/`](./src/) against [`SOURCE_MANIFEST.json`](./SOURCE_MANIFEST.json) and [`STORAGE_LAYOUT.json`](./STORAGE_LAYOUT.json) on every pull request. A changed source would describe code that is not on chain. New contracts arrive here after they are deployed and verified.

No secrets and no deployment configuration, anywhere. `node check-review-boundary.mjs` refuses `vm.env*` readers, `[rpc_endpoints]` blocks, broadcast cheatcodes and key-shaped strings, `labs/` included. A fork test takes its RPC from `--fork-url` on the command line. The gas bench forks through an rpc alias named `robinhood` that each reader defines in their own Foundry config ([`bench/README.md`](./bench/README.md)).

## Integrating

To integrate a launcher, an app or an agent, use the [partner integration](https://github.com/Hookr-fun/hookr-contracts/issues/new?template=partner-integration.yml) template. The [`hookr-sdk`](https://www.npmjs.com/package/hookr-sdk) package on npm builds launches, pool openings, quotes and swaps.

## Where to talk

Discussions are off on this repository, so questions go in an issue and code goes in a pull request. Issues are public: put no private contact details, keys or unpublished addresses in them.
