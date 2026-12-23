# Simplicity FAQ

## Simplicity is so simple it fits on a [T-shirt](https://store.blockstream.com/products/simplicity-t-shirt). Does that mean it's as limited as Bitcoin Script?

No, the "simplicity" refers to its foundational design and formal semantics, not its expressiveness.

- [Bitcoin Script](../glossary.md#bitcoin-script) is deliberately limited; [Simplicity](../glossary.md#simplicity) is finitarily complete, meaning it can program any finite computation, within consensus resource limits.

- Complex off-chain (even [Turing-complete](../glossary.md#turing-complete)) computations can be verified on-chain with Simplicity, given a proof or execution trace supplied in the witness.

## Is Simplicity Turing-complete like the EVM?

No. Non-Turing-completeness is a deliberate design choice.

Every program has a statically bounded [cost](../glossary.md#cost), known before anyone funds it, so there are no "out of gas" failures. [Programs](../glossary.md#program) contain no unbounded loops or recursion, so every program halts. Programs are also analyzable; this property supports formal reasoning about program behavior.

## How does Simplicity handle state? Does it have global state like Ethereum?

Simplicity has no global state. It's a purely functional language: each program is just a function that maps inputs to outputs.

[Contracts](../glossary.md#contract) run within the [UTXO](../glossary.md#utxo) model used by Bitcoin and Liquid:

1. Contracts are small programs attached to UTXOs that guard the associated coins.

2. Spending a UTXO means providing [witness](../glossary.md#witness) data so the contract runs without failing.

3. State is carried forward explicitly by committing data into the next UTXO.

This design avoids shared mutable state (as in Ethereum). Instead, every transition is localized: a UTXO is consumed, and the updated state is re-committed into the new UTXO.

## How do I prove my Simplicity contract is correct?

Simplicity's semantics are formally defined in the [Rocq proof assistant](https://rocq-prover.org/) (formerly Coq), so properties of a Simplicity program can in principle be proved there. Tools and libraries for doing this with real contracts don't exist yet. There's no Rocq model of the transaction data that [introspection](../glossary.md#introspection) jets read, and proofs about SimplicityHL source code depend on a verified compiler.

Until then, test contracts thoroughly on Liquid testnet or the [Simplicity Signet](../glossary.md#signet). See [Formal verification](../documentation/formal-verification.md) for what has been verified and what's planned.

## Simplicity is low-level. Do I write contracts directly in it?

Not usually. Developers ordinarily write in high-level [SimplicityHL](../glossary.md#simplicityhl), which compiles down to Simplicity.

## What are jets, and how do they make programs efficient?

A [Simplicity jet](../documentation/jets.md) is a pre-defined, optimized function that replaces an equivalent Simplicity expression to speed up execution without changing its meaning.

Benefits:

- Programs remain formally verifiable.

- Heavy operations run in optimized native code instead of interpreted [combinators](../glossary.md#combinator).

- Keeps execution fast, compact, and analyzable.

## How does Simplicity exist alongside Bitcoin Script?

With [Taproot](../glossary.md#taproot)'s versioned leaves, a single Taproot [output](../glossary.md#output) can include both standard Script/Miniscript leaves and a Simplicity leaf. This allows mixing policies: simple paths can remain in Script while advanced paths use Simplicity, preserving flexibility and privacy under one Taproot tree.

## Can a Simplicity contract make partial payouts at several strike prices?

Yes. Simplicity can express this kind of financial logic, although no contract on this site implements it. Here's one possible design.

The contract commits to a table of strikes and their remaining notional amounts as part of its [state](../documentation/state.md), for example as the root of a Merkle tree. At each settlement, the spending transaction:

1. supplies the current reference price in the witness, as a signed [oracle](../documentation/oracle.md) statement that the contract checks;

2. pays out the strikes that the price matches; and

3. sends the remaining funds back to the contract, committed to an updated table in which the settled notional amounts are reduced.

Because each version of the table is committed on-chain, participants can work out their current positions and remaining exposure from the contract's latest UTXO and the table data it commits to.

See also AJ Towns's [comment on flexible coin earmarks](https://bitcoinops.org/en/newsletters/2024/11/29/#flexible-coin-earmarks) in the Bitcoin Optech newsletter.
