# Changelog

## v1.2.0 (2026-11-29)

### 🚨 **Breaking Changes**

- Exported constant `NANO_WILDCARD_CAIP2` removed as the concept of a wildcard CAIP-2 identifier is no longer supported.

### 🗨️ **Changes**

- **`Facilitator`** now verifies that a **Supported Network** identifier is being used, namely `nano:mainnet`, `nano:betanet`, or  `nano:testnet`.  Other network identifiers are not supported and return an Invalid Verification Response upon an attempted Verification.

## v1.1.0 (2026-11-19)

### 🗨️ **Changes**

- `work_generate` RPC calls no longer transmit the send block ([#8](https://github.com/x402nano/exact/issues/8), thanks [@pursekeeper](https://github.com/pursekeeper)   ).
- Difficulty thresholds are now hard-coded based on documented values in the official Nano node documentation.
- Clearer documentation for spend controls in [Client](https://github.com/x402nano/exact/blob/main/src/typescript/client/#set-spend-controls-required-step).

### 🐛 **Bugs**

- Fixed incorrect difficulty threshold for `nano:testnet`.

## v1.0.0 (2026-11-18)

`@x402nano/exact` **v1.0.0** introduces a wide codebase change to match the much improved [exact scheme](https://github.com/x402nano/schemes/blob/main/exact.md) for Nano payments.

### 🚨 **Breaking Changes**

- Custom `workGenerator` function parameters have changed. The new function signature takes an object with two fields, `block` and `network`, as opposed to the older `hash` parameter. See the READMEs for [Client](https://github.com/x402nano/exact/blob/main/src/typescript/client/) and [Facilitator](https://github.com/x402nano/exact/blob/main/src/typescript/facilitator/) for more details.
- The location of `.env.example` (and consequently `.env`) for tests and example scripts execution has moved to the root directory of the project.

### ⚠️ **Deprecations**

- Packages `@x402nano/helper` and `@x402nano/typescript-common` are now deprecated and no longer dependencies of `@x402nano/exact`. Their functionality has been combined into the `@x402nano/exact` package (three separate packages vs. one package = easier maintainability).
- `Helper` has been deprecated and replaced with `Signer`. Use [createClientNanoSigner](https://github.com/x402nano/exact/blob/main/src/typescript/client/#create-signer-required-step) and [createFacilitatorNanoSigner](https://github.com/x402nano/exact/blob/main/src/typescript/facilitator/#create-signer-required-step) to create the `Signer` instance for your chosen component (**`Client`** or **`Facilitator`**).
- Error code `error_invalid_helper` is removed due to deprecation of package `@x402nano/helper`.

### 🗨️ **Other Changes**
- Settlement by **`Facilitator`** has been strengthened. Now waits for send blocks to be confirmed rather than just broadcast to the network.
- Verification of payment payloads by **`Facilitator`** has become stricter. Also more granular error codes are returned to match the [Nano exact scheme](https://github.com/x402nano/schemes/blob/main/exact.md).
- Set an API key (Bearer token) for Nano RPC endpoint and Work Generation endpoint via `Signer` config fields `rpcApiKey` and `workGenerationApiKey` respectively.
- `fromHelperConfig` utility function added to convert deprecated `Helper`config to new `Signer` config shape for [Client](https://github.com/x402nano/exact/blob/main/src/typescript/client/#deprecation-notice) and [Facilitator](https://github.com/x402nano/exact/blob/main/src/typescript/facilitator/#deprecation-notice).
- More unit testing added for better code coverage.
- Integration test added to test live transactions on the Nano network.
- Documentation added for each component - [Client](https://github.com/x402nano/exact/blob/main/src/typescript/client/), [Resource Server](https://github.com/x402nano/exact/blob/main/src/typescript/server/), and [Facilitator](https://github.com/x402nano/exact/blob/main/src/typescript/facilitator/).
- Package updates for `zod`, `nano-sdk` and `bignumber.js`.

### ✍️ **Notes**
- Due to Verification and Settlement changes, the **`Facilitator`** now makes more RPC calls to a Nano node endpoint. Please monitor your Nano node RPC usage to avoid running into usage quota restrictions.
