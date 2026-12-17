# Development ecosystem and wallet integration

A [Simplicity](../glossary.md#simplicity) [contract](../glossary.md#contract) enforces financial logic through on-chain [transactions](../glossary.md#transaction), but it's only one piece of a complete financial application. By itself, a contract lacks a user interface or discovery mechanism. To make a Simplicity contract useful, developers need to provide other software, such as a dedicated native app, a web app, or a wallet extended to support the contract.

These supporting applications need to handle integration tasks such as finding active instances of a contract on the blockchain and validating that they have the intended or desired functionality, determining the current contract state and the actions a user can take, creating transactions that send or claim [assets](../glossary.md#asset) or that update a contract's state, and representing this information in a meaningful way for an end user.

Because Simplicity and the blockchains that support it are open source, developers have the flexibility to create tools that facilitate these actions in a variety of development environments.

## Tooling (contract compilation and transaction generation)

### Command line

[Command-line tools for developing, testing, and exploration](toolchain.md) (`simc` and `hal-simplicity`) are available.

### SimplicityHL, rust-simplicity, and Simplex

The recommended development environment for building production applications that directly interact with Simplicity contracts is based on Rust. Three projects are most relevant to Rust developers.

* The [SimplicityHL](../glossary.md#simplicityhl) [project](https://github.com/BlockstreamResearch/SimplicityHL) includes a Rust library that lets you compile SimplicityHL to low-level Simplicity from inside a Rust program. The compilation logic is the same as in the `simc` compiler, but doesn't require a command-line invocation.

* The [`rust-simplicity`](https://github.com/BlockstreamResearch/rust-simplicity) library provides low-level functionality related to building [witnesses](../glossary.md#witness) and transactions. It can also derive on-chain [addresses](../glossary.md#address) from a compiled Simplicity [program](../glossary.md#program).

* The [Simplex](simplex.md) orchestration tool can automatically generate [code artifacts](../glossary.md#artifacts) in Rust, compatible with `rust-simplicity`, that provide basic witness and transaction-building logic for a specified SimplicityHL program. It also provides dependency management and a test framework.

### LWK

The [Liquid Wallet Kit](https://github.com/Blockstream/lwk/) ([LWK](../glossary.md#lwk)) provides higher-level functionality in Rust, with bindings also available for several other languages. Simplicity features are still being added in LWK as of April 2026, but are available as an alpha release behind the LWK compile-time feature `simplicity`.

You can use LWK to build a complete wallet or blockchain app that interacts with the [Liquid](../glossary.md#liquid) Network, including interfacing with Simplicity contracts. LWK can also store [private keys](../glossary.md#private-key) directly in the app, and can generate addresses from a supplied seed. LWK's Simplicity support includes higher-level abstractions for transaction building for both commit and redeem transactions.

LWK can be used in native apps, and it provides JavaScript bindings with a WASM compile target for building web apps.

A sample web app built in JavaScript using LWK's WASM target to generate Simplicity transactions is the [lending contract demo](https://lending.blockstream.com/). Its source code is available at [`BlockstreamResearch/simplicity-lending`](https://github.com/BlockstreamResearch/simplicity-lending).

## Tooling (blockchain indexing and discovery)

The main API for discovering and analyzing transactions on a blockchain, including to determine [smart contract](../glossary.md#smart-contract) state, is [Esplora](../glossary.md#esplora). You can use Blockstream's public Esplora instance or run your own [Esplora service](https://github.com/Blockstream/esplora).

If you'd like to run your own Liquid Network node, you can do so with [a local instance](https://github.com/ElementsProject/elements) of [Elements](../glossary.md#elements). The local storage footprint of a Liquid [node](../glossary.md#node), as of December 2026, is near 100 gigabytes.

## About transaction-building for interacting with Simplicity contracts

Sending an asset to a Simplicity smart contract requires calculating the appropriate on-chain address for the contract, possibly including a [state commitment](./state.md) representing the contract's new state. This is called a *commit* transaction.

Determining the appropriate address for a commit transaction may involve moderately complex logic, including [Taproot](../glossary.md#taproot) details (creating a P2TR address where the Simplicity program and state are committed in the Taproot tree). If the contract doesn't require updated state commitments, the address of a particular instance of a particular contract won't change from transaction to transaction, and so can be hard-coded or provided by an external tool. The overall form of the commit transaction is an ordinary transaction that pays to a P2TR output; Simplicity-specific transaction-building logic may not be required.

Claiming an asset from a [UTXO](../glossary.md#utxo) controlled by a Simplicity contract is called a *redeem* transaction. It requires building a complete transaction with witness data, control block, and possibly appropriate signatures. Simplicity-specific transaction-building logic is usually required for such a transaction.

A [covenant](../glossary.md#covenant) transaction, in which assets controlled by a contract are sent back to a version of that same contract, generally includes *both* redeem and commit halves in the same transaction.

If an application needs signatures from an existing wallet, a [PSET](../glossary.md#pset) representing a redeem transaction can be built by Simplicity-aware software, and external software can produce an appropriate signature over the proposed PSET transaction. These signatures can be inserted into the witness data.

## Wallet connection mechanisms

An official wallet connection recommendation is currently in development to connect external wallets with Simplicity clients.

Work on this mechanism is built on top of the existing [WalletConnect protocol](https://walletconnect.com/), including a facility for pairing an external wallet with a web application via WebSockets. This permits an existing wallet, with minimal changes, to provide signatures for transactions with Simplicity smart contracts.

In this model, the web application (for example, one built with LWK targeting WASM) provides the main user interface for a given smart contract, including visualizing contract state and initiating actions with the contract, but users' digital assets can be held in an existing external application or device.

The interface is general in order to enable interoperability with any third-party wallet that supports the appropriate wallet connect extensions. However, if the wallet doesn't provide UI support for a specific contract, the web application must be trusted to accurately represent the meaning and effects of the contract state and requested signatures.

A proof of concept of some wallet connect mechanisms is available in the lending contract demo. Lightly customized versions of Blockstream Jade, the Blockstream App, and other wallet applications can pair with this demo and authorize lending contract transactions on Liquid testnet, in both lender and borrower roles.

[Build a complete application from web to wallet](../getting-started/build-end-to-end-app.md) shows these components working together, including an LWK build with Simplicity support.
