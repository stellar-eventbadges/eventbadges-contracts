# eventbadges synthetic testnet demonstration

## Current deployment

Deployed December 24, 2026 with the claim fix from
[ADR 0004](decisions/0004-merkle-domain-separation.md). The maintainer authorized
this synthetic demonstration. No real pilot, partner agreement, security audit or
production readiness is claimed.

- Network: Stellar **testnet**, protocol 30 at deployment.
- Contract ID: `CDZAVDSKMKMV4DHT5VZE7GBMAUD34NQWYJWN6X3G2K7JHCKD5FJVF6HD`.
- [Stellar Expert contract](https://stellar.expert/explorer/testnet/contract/CDZAVDSKMKMV4DHT5VZE7GBMAUD34NQWYJWN6X3G2K7JHCKD5FJVF6HD).
- [Stellar Lab contract explorer](https://lab.stellar.org/r/testnet/contract/CDZAVDSKMKMV4DHT5VZE7GBMAUD34NQWYJWN6X3G2K7JHCKD5FJVF6HD).
- Source commit: `fbad3c3f9f7444b68a1b70a921cabe95aacf488e`, built from a clean checkout.
- Wasm SHA-256: `926beed9c7f0c7654adfa7b1e72f253d2e6ba7b82056defe70226aed1692d86a`. Local and deployed hashes matched.
- Public deployer account: `GBHVPV4S3JRAOPQYODNULNPBW57REIJ2SDNAHYHN6SXGOKJCS3XLPVZD`.

| Transaction | Hash / explorer | Horizon verification |
|---|---|---|
| upload | [f295e3476a6873ba7f1a8bd6abcdc928ddf358ecc9fe3e46cecca2ebc4d0a6c4](https://stellar.expert/explorer/testnet/tx/f295e3476a6873ba7f1a8bd6abcdc928ddf358ecc9fe3e46cecca2ebc4d0a6c4) | successful; ledger 6425614 |
| creation | [bc1c98490829a54733e6c85132205032e42c43de2e8ded438f5e939cbb9dbe45](https://stellar.expert/explorer/testnet/tx/bc1c98490829a54733e6c85132205032e42c43de2e8ded438f5e939cbb9dbe45) | successful; ledger 6425616 |

After deployment, two calls were simulated with `--send=no`: `create_event`
succeeded, and `get_event` for a missing event returned error **1**
(`EventNotFound`). No event, claim or badge has been written to this contract, so
the claim fix is shown by the local tests and not yet by a live claim.

## Previous deployment (October 8, 2026)

> **Superseded, 2026-12-24.** This contract runs the claim-tree formula from
> before ADR 0004: in an event with several attendees, one claim publishes values
> that others can claim with. Do not create new events on it. The rest of this
> file is a record of that contract.

Deployed October 8, 2026. Reverified `2026-10-08T18:52:08.061Z`.
The maintainer explicitly authorized this demonstration using synthetic data.
No real pilot, partner agreement, security audit or production readiness is claimed.

- Network: Stellar **testnet**, protocol 29 at verification.
- Contract ID: `CAHAB7ABUENVP7SZW37V3VRSAAASB6SV7FOBNWS2JYGUU7W6GHYY6JWR`.
- [Stellar Expert contract](https://stellar.expert/explorer/testnet/contract/CAHAB7ABUENVP7SZW37V3VRSAAASB6SV7FOBNWS2JYGUU7W6GHYY6JWR).
- [Stellar Lab contract explorer](https://lab.stellar.org/r/testnet/contract/CAHAB7ABUENVP7SZW37V3VRSAAASB6SV7FOBNWS2JYGUU7W6GHYY6JWR).
- Source commit: `cae1bd867433ed3dca1463a961ae306f848a1aac`; runtime source matched the rebuilt artifact. The worktree also contains contributor documentation changes.
- Wasm SHA-256: `671a29a1cc65df5b7de8952b276b765db3b5a2e048cfacd7d8ae707f4bfb62bf`. Local and deployed hashes matched.
- Public deployer account: `GBHVPV4S3JRAOPQYODNULNPBW57REIJ2SDNAHYHN6SXGOKJCS3XLPVZD`. Signing material stays outside Git.

| Transaction | Hash / explorer | RPC verification |
|---|---|---|
| creation | [9c769b49e9d26e4a3895dac51402f546b46f6ae86529e512ff3e831f7f67deb5](https://stellar.expert/explorer/testnet/tx/9c769b49e9d26e4a3895dac51402f546b46f6ae86529e512ff3e831f7f67deb5) | SUCCESS; ledger 5078364 |
| upload | [6f24bd81fd49b3e655a1cde8565dfc436978667c08b95a026de3a700de18fe49](https://stellar.expert/explorer/testnet/tx/6f24bd81fd49b3e655a1cde8565dfc436978667c08b95a026de3a700de18fe49) | SUCCESS; ledger 5078362 |

## Observed checks

Before deployment, formatting, locked clippy with warnings denied, locked Rust tests,
Node checker tests, error/documentation checks and the Stellar CLI 28.1.0 Wasm build passed.
35 Rust tests and 23 Node tests; event synchronization also passed.
During verification, all listed transactions were `SUCCESS` through the testnet RPC
and the deployed Wasm hash matched the tested local artifact.

This contract has no initializer.

## Remaining boundaries

[Live synthetic CLI/RPC smoke tests](LIVE_TESTNET_SMOKE.md) have now passed.
Browser-wallet integration has not been tested.
Local tests do not establish real-user outcomes. No mainnet deployment is authorized.
Pilot deployment still requires the documented real-user agreement. Testnet resets
and storage expiry can make this address or its state unavailable later.
