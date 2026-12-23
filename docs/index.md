---
title: Simplicity is a typed, combinator-based smart contract language for Bitcoin-like blockchains, with formally specified semantics and predictable execution costs.
hide:
  - navigation
  - toc
---

Simplicity is a low-level [smart contract](glossary.md#smart-contract) language for Bitcoin-like blockchains, built on a small set of functional [combinators](glossary.md#combinator) rather than a growing opcode set. [Programs](glossary.md#program) are statically analyzable: every [contract](glossary.md#contract) has a maximum resource [cost](glossary.md#cost) that can be computed before you fund it, and the exact cost of a spend is known before you broadcast it, and the language's formal semantics support machine-checked proofs of contract behavior.

You write contracts in [SimplicityHL](glossary.md#simplicityhl), a higher-level language with Rust-like syntax that compiles down to Simplicity.

The tutorials on this site currently target [Liquid](glossary.md#liquid) testnet; production deployments run on Liquid mainnet.

<!-- ## Why Simplicity

<div class="grid cards" markdown>

- ### :material-microscope: Formally specified
  Simplicity's semantics are formally defined, which makes machine-checked proofs about programs possible. See [what has been formally verified so far](documentation/formal-verification.md).

- ### :material-gauge: Predictable execution cost
  Before you fund a contract, you can compute the maximum cost of spending from it. Once you've built a spending transaction, its exact cost is known before you broadcast it.

- ### :material-source-branch: Introspection and covenants
  A program can inspect the inputs and outputs of the transaction that spends it, so a [covenant](glossary.md#covenant) can enforce rules across a series of transactions. On Liquid, a program can also check the assets and amounts of explicit outputs.

- ### :material-shield-check: Bounded, deterministic evaluation
  Programs don't have unbounded loops or recursion, and evaluation is deterministic: a program's result depends only on the program, its witness and the transaction.

</div>

## Simplicity examples

<div class="grid cards" markdown>

- ### :material-lock-clock: Hash time-locked contracts (HTLCs)
  Funds stay locked until a secret is revealed or a timeout passes. HTLCs are a building block for payment channels and atomic swaps. See [`htlc.simf`](https://github.com/BlockstreamResearch/SimplicityHL/blob/master/examples/htlc.simf).

- ### :material-swap-horizontal-bold: Asset swaps
  A program can require the transaction that spends it to pay a specified amount of another asset to the seller, so the trade settles in one transaction or not at all.

- ### :material-chart-line: Options
  A seller locks collateral to issue an option, which a buyer can exercise at the strike price before the expiry date. See the [options contract](https://github.com/BlockstreamResearch/simplicity-contracts/blob/main/crates/contracts/src/finance/options/source_simf/options.simf) and the [Simplicity DEX](use-cases/simplicity-dex.md).

- ### :material-cash-lock: Collateralized loans
  A borrower locks collateral to borrow assets. The lender can claim the collateral if the borrower defaults, and the borrower reclaims it on repayment. See the [lending protocol](use-cases/lending-protocol.md).

</div> -->

## Write in a language you already know

You can use SimplicityHL, a high-level language with a clean, Rust-like syntax. This abstracts away low-level complexity, making it straightforward to write clear and reliable financial contracts with minimal code.

The contract below is an allowance: a beneficiary can withdraw up to a set amount, no more often than once every set number of blocks. Each partial withdrawal is an ordinary [transaction](glossary.md#transaction) whose first [output](glossary.md#output) re-creates the [covenant](glossary.md#covenant) at the same [address](glossary.md#address), as a fresh [UTXO](glossary.md#utxo) with a smaller balance. Once the balance is `ALLOWANCE_AMOUNT` or less, the beneficiary can take all of it.

```simplicityhl title="Allowance Covenant"
// An allowance covenant.
//
// A beneficiary may withdraw up to ALLOWANCE_AMOUNT, no more often
// than once every MIN_DISTANCE blocks, returning the remainder to a
// fresh copy of this same contract. Once the remaining balance is
// ALLOWANCE_AMOUNT or less, the beneficiary may take all of it and the
// covenant ends.
//
// Each UTXO at this address is an independent allowance.// (1)!
//
// Fund this address only with explicit (non-confidential) outputs.

fn checksig(pk: Pubkey, sig: Signature) {
    let msg: u256 = jet::sig_all_hash();
    jet::bip_0340_verify((pk, msg), sig);
}

fn not(bit: bool) -> bool {
    <u1>::into(jet::complement_1(<bool>::into(bit)))
}

fn same_asset(x: (Asset1, Amount1), y: (Asset1, Amount1)) -> (u64, u64) {
    // Confirm that two (asset, amount) pairs are denominated in the same
    // asset, and return their explicit amounts.// (2)!
    // Panics if either asset or either amount is confidential.
    let (x_asset, x_amount): (Asset1, Amount1) = x;
    let (y_asset, y_amount): (Asset1, Amount1) = y;
    let x_asset_id: u256 = unwrap_right::<(u1, u256)>(x_asset);// (3)!
    let y_asset_id: u256 = unwrap_right::<(u1, u256)>(y_asset);
    assert!(jet::eq_256(x_asset_id, y_asset_id));
    (unwrap_right::<(u1, u256)>(x_amount), unwrap_right::<(u1, u256)>(y_amount))
}

fn recursive_covenant() {
    // Enforce the covenant to repeat in the first output.
    //
    // Output 0: the covenant
    // Output 1: the beneficiary's withdrawal
    // Output 2: the fee (Liquid has explicit fee outputs)
    // Disallow further outputs.
    assert!(jet::eq_32(jet::num_outputs(), 3));
    let this_script_hash: u256 = jet::current_script_hash();// (4)!
    let output_script_hash: u256 = unwrap(jet::output_script_hash(0));
    assert!(jet::eq_256(this_script_hash, output_script_hash));
    assert!(unwrap(jet::output_is_fee(2)));// (5)!
}

fn full_withdrawal() -> bool {
    // Is the beneficiary currently allowed to take all of the
    // remaining funds? (return true or false)
    let (_, available_amount): (Asset1, Amount1) = jet::current_amount();
    let explicit_amount: u64 = unwrap_right::<(u1, u256)>(available_amount);
    jet::le_64(explicit_amount, param::ALLOWANCE_AMOUNT)// (6)!
}

fn partial_withdrawal() {
    // Is the beneficiary validly taking an appropriate amount of
    // the funds and returning the rest to a new instance of this
    // same contract? (panic if not)

    // Ensure some funds are being sent back to the same contract on
    // output 0.
    recursive_covenant();

    // The covenant's current balance, and the amount retained on output 0.
    // Both must be denominated in the same asset.
    let (remaining_amount, retained_amount): (u64, u64) =
        same_asset(jet::current_amount(), unwrap(jet::output_amount(0)));

    let (borrow, difference): (bool, u64) = jet::subtract_64(remaining_amount, param::ALLOWANCE_AMOUNT);// (7)!
    // Ensure calculated amount didn't go negative.
    assert!(not(borrow));
    // Ensure retained amount is large enough.
    assert!(jet::le_64(difference, retained_amount));
}

fn enforce_signature(sig: Signature) {
    checksig(param::BENEFICIARY_KEY, sig);
}

fn enforce_single_input() {
    // Only one copy of this covenant may run per transaction, so
    // co-spent balances can't be taken by checking them all against
    // the same output.// (8)!
    assert!(jet::eq_32(jet::num_inputs(), 1));
}

fn enforce_relative_distance(min_distance: Distance) {
    // Assert that the current input is spent at least min_distance
    // blocks after the block containing its UTXO. Panic otherwise.// (9)!

    // Transaction version must be at least 2.
    assert!(jet::le_32(2, jet::version()));

    // Fetch and parse sequence
    let actual_data: Either<Distance, Duration> = unwrap(jet::parse_sequence(jet::current_sequence()));// (10)!
    let actual_distance: Distance = unwrap_left::<Duration>(actual_data);

    assert!(jet::le_16(min_distance, actual_distance));
}

fn enforce_time_delay() {
    enforce_relative_distance(param::MIN_DISTANCE);
}

fn main(){
    // Transactions must be signed by the beneficiary.
    enforce_signature(witness::SIGNATURE);

    // Transactions must not be too frequent.
    enforce_time_delay();

    // Only one instance of this covenant may be spent per transaction.
    enforce_single_input();

    // If the amount remaining is no more than the allowance amount,
    // the beneficiary is allowed to take all of it without sending
    // anything back to the covenant.
    match full_withdrawal() {
        true => (),
        false => partial_withdrawal(),
    }
}
```

1.  Every spend of this contract uses exactly one [input](glossary.md#input) (see `enforce_single_input`), so an existing instance's balance can only decrease, and a second payment to this address creates a separate allowance rather than adding to the first. Merging the two would need a separate deposit path, which this contract omits for simplicity.

2.  Comparing amounts without also checking assets is unsafe: anyone can issue a new Liquid [asset](glossary.md#asset) carrying any amount at no cost, so an amount check on its own can be satisfied with a worthless asset. Because `same_asset` returns the amounts only after checking the assets, `partial_withdrawal` can't compare them without that check.

3.  [Elements](glossary.md#elements) assets and amounts can be [confidential](glossary.md#confidential) (encrypted) or explicit; `unwrap_right` assumes explicit and panics on a confidential value, since this contract only knows how to check plaintext amounts. A confidential output sent to this contract can therefore never be spent, and its funds would be stuck permanently.

4.  A [recursive covenant](glossary.md#recursive-covenant) requires the same script to reappear in an output; `current_script_hash` is how the contract refers to its own code to check for that.

5.  Elements (Liquid's underlying protocol) pays [fees](glossary.md#fee) through an explicit fee output rather than Bitcoin's implicit input/output-value difference.

6.  `param::` values aren't defined in this file: they're compile-time [parameters](glossary.md#parameter) bound when the contract is instantiated, and they become part of the resulting address.

7.  Arithmetic [jets](glossary.md#jet) like `subtract_64` return a borrow flag alongside the wrapped result, so the program must check for underflow explicitly.

8.  If several inputs of this contract were spent together, each would check its own balance against the same output 0; only the largest check would actually bind, so the rest could be taken. Enforcing this here (rather than inside `partial_withdrawal`) makes the restriction hold on every spending path, including a full withdrawal. One consequence: since no other input is available, fees can only come out of the allowance's own balance. On Liquid, fees must be paid in the policy asset, Liquid bitcoin (LBTC), so the allowance works only when it's funded with LBTC. Other Elements-based blockchains can set a different fee policy.

9.  This replaces the deprecated `jet::check_lock_distance`.

10. Bitcoin's `nSequence` field is overloaded to encode either a block-count or a time-duration relative [timelock](glossary.md#timelock); `parse_sequence` decodes which one the input uses.

The beneficiary's wallet software proposes a full transaction; the Simplicity program enforces that it satisfies every condition.

```mermaid
flowchart TD
    F((Funder's wallet)) -->|Deposit| U["Allowance contract<br>(holds the remaining balance)"]

    U --> G{"Last<br>withdrawal?"}

    G -->|"Yes: <code>ALLOWANCE_AMOUNT</code> or less left"| C["<code>full_withdrawal</code><br>Take all that is left"]
    G -->|"No: more than <code>ALLOWANCE_AMOUNT</code> left"| P["<code>partial_withdrawal</code><br>Take up to <code>ALLOWANCE_AMOUNT</code>"]

    P -->|The rest goes back| U
    P -->|"Beneficiary signs,<br>after <code>MIN_DISTANCE</code> blocks"| B((Beneficiary's wallet))
    C -->|"Beneficiary signs,<br>after <code>MIN_DISTANCE</code> blocks"| B

    classDef wallet fill:#ff910033,stroke:#ff9100,stroke-width:2px
    class F,B wallet
```

