# Payment Pacts Contributor Setup and Ownership Map

> Reference for `PACT-010` (#361). Covers required local tools, verified repository commands, module ownership, and fixture account setup without secrets.

## Required Tools

- **Node.js 26.15.1 & npm 10.9.9** (pinned): Required for workspace scripts, frontend/backend, and `sdk/js`; the root `.npmrc` enables `engine-strict`, so other versions cannot install. See [Pinned toolchains](../reproducible-installs.md#pinned-toolchains).
- **Rust & Cargo** (`rustup`): For Soroban smart contract builds and unit tests; `rust-toolchain.toml` pins the toolchain.
- **Git**: For branch management and PR submission.

## Local Commands

| Area            | Directory    | Command                                                                      | Purpose                                                                                          |
| --------------- | ------------ | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Workspace root  | `.`          | `npm ci`                                                                     | Install the locked JS/TS dependency graph ([reproducible installs](../reproducible-installs.md)) |
| JS SDK          | `sdk/js`     | `npm test`                                                                   | Run SDK unit tests                                                                               |
| Smart contracts | `contracts/` | `cargo test`                                                                 | Run Soroban contract tests                                                                       |
| Docs            | `.`          | `npx prettier --check docs/payment-pacts/contributor-setup-and-ownership.md` | Check Markdown formatting                                                                        |
| Git hygiene     | `.`          | `git diff --check`                                                           | Check whitespace errors                                                                          |

## Module Ownership & Reviewers

- `contracts/` — Soroban contract logic, storage, and authorization invariants.
- `sdk/js/` — TypeScript/JavaScript client bindings and transaction builders.
- `docs/payment-pacts/` — Payment Pacts architecture, runbooks, and contributor guides.
- `.github/workflows/` — CI checks and release automation.

Reviewer assignments are not yet maintained in a `CODEOWNERS` file; identify the active reviewer from recent merged PRs touching the module and request their review on the issue or PR, or ask in the [LynxXProtocol Discord](https://discord.gg/DpzQthg8Y).

## Fixture Accounts (No Secrets)

- Never commit secret keys (`S...`), `.env` files, or production credentials.
- For local/testnet testing, generate ephemeral keypairs in memory or fund disposable testnet accounts via Stellar Friendbot (`https://friendbot.stellar.org/?addr=<PUBLIC_KEY>`).
- For deterministic buyer/seller/resolver fixtures and their test-only keys, see [tests/payment-pacts/README.md](../../tests/payment-pacts/README.md).

## Common Setup Failures

- **Missing Rust target (`wasm32-unknown-unknown`)**: Run `rustup target add wasm32-unknown-unknown` before building contracts.
- **Node dependency mismatch**: Run `npm ci` from the repository root; if it fails, the lockfile has drifted and must be updated at the root as described in [reproducible installs](../reproducible-installs.md).
- **Testnet RPC timeouts**: Retry against `https://soroban-testnet.stellar.org` or use local unit tests (`cargo test` / `npm test`) for deterministic verification.
