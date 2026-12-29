# Quentin Cody

Building self-serve verification tools that catch bugs passing test suites miss:

- **[GreenMain](https://greenmain.dev)**: Local mutation testing across TypeScript, JavaScript, Python, Go, and Rust. Mutates changed or recent logic on your machine and shows which bugs your passing suite missed. Run locally with zero sign-up or code uploads via `npx greenmain@latest check`, in GitHub Actions via [`QuentinCody/greenmain-action@v1`](https://github.com/QuentinCody/greenmain-action), or inspect any public repo in the browser at [`runner.greenmain.dev/scorecard`](https://runner.greenmain.dev/scorecard).
- **[SafeState](https://safestate.dev)**: Deterministic simulation and concurrency verification for Python today, with Node.js / TypeScript support in preview. Interleaves concurrent operations, retries, and out-of-order events to shrink multi-step state bugs into minimal reproducible traces.

### Merged Open-Source Fixes

- [`Effect-TS/effect#11900`](https://github.com/Effect-TS/effect/pull/11900) (TypeScript): fix and unit test ensuring `HashRing` allocates at least one virtual point for low-weight nodes.
- [`cockroachdb/apd#177`](https://github.com/cockroachdb/apd/pull/177) (Go): fix and test preventing `BigInt.Neg` from producing negative zero.
- [`weave-os/router#3134`](https://github.com/weave-os/router/pull/3134) (Python) & [`weave-os/router#3140`](https://github.com/weave-os/router/pull/3140) (Go): fixes and regression tests for pre-user assistant message handling and per-provider failover request preparation.

### Links

- Website: [quentincody.dev](https://quentincody.dev)
- X: [x.com/QuentinCody](https://x.com/QuentinCody)
- Email: [hello@greenmain.dev](mailto:hello@greenmain.dev)
