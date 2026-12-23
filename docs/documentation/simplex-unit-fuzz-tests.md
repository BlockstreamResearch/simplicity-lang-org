# Simplex unit and fuzz tests

[Simplex](simplex.md) runs two kinds of tests that execute [SimplicityHL](../glossary.md#simplicityhl) [programs](../glossary.md#program) locally, without starting or contacting a [node](../glossary.md#node). Unit tests check whether one program accepts [witness](../glossary.md#witness) values that you choose. Fuzz tests check a [contract](../glossary.md#contract) against many randomly generated inputs. Neither kind broadcasts any [transactions](../glossary.md#transaction) on [Liquid](../glossary.md#liquid) testnet or any other network.

The examples extend the `my_contract` project from [Creating a project](simplex.md#creating-a-project). [Integration tests](simplex.md#creating-tests), which confirm real transactions on a local network, are described on the main Simplex page. The [`smplx-test` API reference](https://docs.rs/smplx-test/latest/smplx_test/) documents all of the test framework's types and methods, including those this page doesn't cover.

## Unit tests

Unit tests (0.3.1+) run one SimplicityHL program with witness values that you choose and check whether the program accepts them.

To test a function from a module, which doesn't produce [artifacts](simplex.md#building-artifacts) by itself, write a *mock*: a small program whose `main` calls the function. In this example (0.4.0+), save this module as `simf/math.simf` in the `my_contract` project from [Creating a project](simplex.md#creating-a-project):

```simplicityhl
pub fn safe_add(a: u32, b: u32) -> u32 {
    let (carry, sum): (bool, u32) = jet::add_32(a, b);
    assert!(jet::eq_1(<bool>::into(carry), 0));

    sum
}
```

The mock imports the function with `use`, which requires the SimplicityHL `imports` feature (0.4.0+). Uncomment the `[build]` header in `Simplex.toml` and set `unstable_features`:

```toml
[build]
unstable_features = ["imports"]
```

Without it, `simplex build` fails with this error:

```text
Failed to dry run the program: The 'imports' feature is not enabled.
Enable it with: -Z imports
```

The `-Z imports` hint is for the `simc` compiler. In a Simplex project, set `unstable_features` as shown.

Save this mock, which checks the function's result against the witness value `SUM`, as `simf/mocks/safe_add.simf`:

```simplicityhl
use crate::math::safe_add;

fn main() {
    let sum: u32 = safe_add(witness::A, witness::B);
    assert!(jet::eq_32(sum, witness::SUM));
}
```

Run `simplex build`, which generates the mock's artifacts in the `mocks` module, then save this test as `tests/safe_add_unit.rs`:

=== "Elements"

    ```rust
    use simplex::Rejection;
    use simplex::elements::{TestContext, UnitMode};

    use simplex_my_contract::artifacts::mocks::safe_add::SafeAddProgram;
    use simplex_my_contract::artifacts::mocks::safe_add::derived_safe_add::{SafeAddArguments, SafeAddWitness};

    #[simplex::unit]
    fn safe_add_test(context: TestContext<UnitMode>) {
        let program = SafeAddProgram::new(SafeAddArguments::default());

        context.accepts(&program, SafeAddWitness { a: 1, b: 2, sum: 3 });
        context.rejects_with(&program, SafeAddWitness { a: 1, b: 2, sum: 4 }, Rejection::Assertion);

        // The addition overflows, so `safe_add` fails before `main` checks the sum.
        context.rejects_with(&program, SafeAddWitness { a: u32::MAX, b: 1, sum: 0 }, Rejection::Assertion);
    }
    ```

=== "Bitcoin"

    ```rust
    use simplex::Rejection;
    use simplex::bitcoin::{TestContext, UnitMode};

    use simplex_my_contract::artifacts::mocks::safe_add::SafeAddProgram;
    use simplex_my_contract::artifacts::mocks::safe_add::derived_safe_add::{SafeAddArguments, SafeAddWitness};

    #[simplex::unit]
    fn safe_add_test(context: TestContext<UnitMode>) {
        let program = SafeAddProgram::new(SafeAddArguments::default());

        context.accepts(&program, SafeAddWitness { a: 1, b: 2, sum: 3 });
        context.rejects_with(&program, SafeAddWitness { a: 1, b: 2, sum: 4 }, Rejection::Assertion);

        // The addition overflows, so `safe_add` fails before `main` checks the sum.
        context.rejects_with(&program, SafeAddWitness { a: u32::MAX, b: 1, sum: 0 }, Rejection::Assertion);
    }
    ```

A unit test is marked `#[simplex::unit]` and receives a `TestContext<UnitMode>`. `context.run(program, witness)` executes the program on a transaction that spends one [UTXO](../glossary.md#utxo) locked by the program, with no other [inputs](../glossary.md#input) or [outputs](../glossary.md#output). It returns `Outcome::Accepted`, or `Outcome::Rejected` with one of these reasons:

| `Rejection` | Printed as | Cause |
| --- | --- | --- |
| `Assertion` | `assertion` | A [jet](../glossary.md#jet) failed, for example in `assert!`. |
| `Panic` | `panic` | The program reached `panic!`. |
| `Unwrap` | `unwrap` | The program reached a [pruned](../glossary.md#pruning) branch, for example by calling `unwrap` on `None`. |
| `Resource` | `resource limit` | The program exceeded a [Bit Machine](../glossary.md#bit-machine) limit. |
| `Budget` | `witness budget` | The program costs more than its witness pays for, or more than the consensus maximum. |

These methods call `run` and make the test fail unless the outcome matches:

| Method | Passes when the program | Failure message |
| --- | --- | --- |
| `accepts` | accepts | `expected accepted, got rejected (<reason>)` |
| `rejects` | rejects for any reason | `expected rejected, got accepted` |
| `rejects_with` | rejects for the given reason | ``assertion `left == right` failed: expected rejected (<reason>), got <outcome>``, followed by the `left:` and `right:` values |

To test a program that inspects the spending transaction, such as one that verifies a signature, build a `DraftTransaction` (named `FinalTransaction` in 0.4.0) and call `context.run_in(&transaction, index)`. The input at `index` must run a program, or `run_in` panics. It must also spend a UTXO locked by that program, such as this one, where `network` is `context.get_network()`:

=== "Elements"

    ```rust
    let utxo = Utxo::explicit(
        OutPoint::default(),
        program.get_script_pubkey(network),
        0,
        network.policy_asset(),
    );
    ```

=== "Bitcoin"

    ```rust
    let utxo = Utxo::new(OutPoint::null(), program.get_script_pubkey(network), 0);
    ```

Add it to the transaction with `transaction.add_program_input(PartialInput::new(utxo), ...)`, which takes the same arguments as in the [fuzz test example](#fuzz-tests). `run_in` signs the transaction with the default wallet. It replaces each `ProgramSignature` witness value with a valid signature, then returns the outcome of the program that spends input `index`. `run_in_signed_by` signs with a wallet you choose, such as one from `context.random_wallet()` (0.4.0+). [`examples/elements/tests/basic_unit.rs`](https://github.com/BlockstreamResearch/smplx/blob/master/examples/elements/tests/basic_unit.rs) and [`examples/bitcoin/tests/basic_unit.rs`](https://github.com/BlockstreamResearch/smplx/blob/master/examples/bitcoin/tests/basic_unit.rs) test a signature check this way.

Some failures are in the test rather than in the program, such as a witness that doesn't match the program's witness types, or an input that doesn't spend the program's UTXO. Then `run` and `run_in` return an error instead of an outcome, and `accepts`, `rejects` and `rejects_with` fail the test with that error. Its message starts with `The test setup is broken:`, followed by the cause, such as `witness does not fit the program: <error>` or `transaction does not fit the program: <error>`. Fix the test's arguments, witness or transaction.

Run `simplex test --unit` to execute only the unit tests. The example passes when the output lists `safe_add_test__smplx_unit` as `PASS` and the summary reports no failures. Plain `simplex test` also runs the starter `tests/p2pk_test.rs`, whose template test fails with `not yet implemented` until you fill it in. `--unit` can't be combined with `--fuzz` or `--no-simplex`.

## Fuzz tests

Fuzz tests (0.2.0+) check a contract's logic and invariants against many randomly generated inputs instead of one hand-built transaction. Like unit tests, they run the contract locally in the [Simplicity](../glossary.md#simplicity) Bit Machine.

A fuzz test is marked `#[simplex::fuzz]`, receives a `TestContext<FuzzMode>`, and runs a fuzz engine on a *scenario*: a template transaction together with the contracts that spend its inputs or lock its outputs. This test (0.4.1+) fuzzes the starter project's pay-to-public-key contract, which spends input 0. Build the [starter project's artifacts](simplex.md#building-artifacts), then save this test as `tests/p2pk_fuzz.rs`:

=== "Elements"

    ```rust
    use simplex::elements::{DraftTransaction, FuzzMode, PartialInput, ProgramInput, Scenario, TestContext};
    use simplex::transaction::ProgramSignature;

    use simplex_my_contract::artifacts::p2pk::P2pkProgram;
    use simplex_my_contract::artifacts::p2pk::derived_p2pk::{P2pkArguments, P2pkWitness};

    #[simplex::fuzz]
    fn p2pk_fuzz_test(context: TestContext<FuzzMode>) {
        let wallet = context.get_default_wallet();

        let public_key = wallet.get_schnorr_public_key().serialize();
        let program = P2pkProgram::new(P2pkArguments { public_key }).as_ref().clone();

        // Ask the wallet to replace each fuzzed `SIGNATURE` with a valid signature.
        let mut transaction = DraftTransaction::new();
        transaction.add_program_input(
            PartialInput::default(),
            ProgramInput::new(Box::new(program), P2pkWitness::default()),
            Some(ProgramSignature::new("SIGNATURE")),
        );

        let mut scenario = Scenario::new(transaction);
        // Keep the wallet's public key fixed while fuzzing the witness.
        scenario
            .add::<P2pkProgram>("p2pk")
            .spends(0)
            .bind_arguments(move |arguments, _| arguments.public_key = public_key);

        context.engine(scenario).run();
    }
    ```

=== "Bitcoin"

    ```rust
    use simplex::bitcoin::{DraftTransaction, FuzzMode, PartialInput, ProgramInput, Scenario, TestContext};
    use simplex::transaction::ProgramSignature;

    use simplex_my_contract::artifacts::p2pk::P2pkProgram;
    use simplex_my_contract::artifacts::p2pk::derived_p2pk::{P2pkArguments, P2pkWitness};

    #[simplex::fuzz]
    fn p2pk_fuzz_test(context: TestContext<FuzzMode>) {
        let wallet = context.get_default_wallet();

        let public_key = wallet.get_schnorr_public_key().serialize();
        let program = P2pkProgram::new(P2pkArguments { public_key }).as_ref().clone();

        // Ask the wallet to replace each fuzzed `SIGNATURE` with a valid signature.
        let mut transaction = DraftTransaction::new();
        transaction.add_program_input(
            PartialInput::default(),
            ProgramInput::new(Box::new(program), P2pkWitness::default()),
            Some(ProgramSignature::new("SIGNATURE")),
        );

        let mut scenario = Scenario::new(transaction);
        // Keep the wallet's public key fixed while fuzzing the witness.
        scenario
            .add::<P2pkProgram>("p2pk")
            .spends(0)
            .bind_arguments(move |arguments, _| arguments.public_key = public_key);

        context.engine(scenario).run();
    }
    ```

`Scenario::add::<P>(name)` adds a contract to the scenario, and `spends(index)` and `locks(index)` name the transaction input it spends and the output it locks. For each case, the engine generates values for each contract's arguments and witness, builds the transaction, and executes it. `bind_arguments` and `bind_witness` set values from the case instead of generating them, as for the [public key](../glossary.md#public-key) in the example.

Randomly generated values are almost never valid signatures, so a contract that checks a signature would reject nearly every case. Passing a `ProgramSignature` to `add_program_input` makes the wallet replace the named witness value with a valid signature in each case.

By default, the engine expects every spend to be accepted, and a case fails if execution fails. For each accepted spend, it also checks that the outputs the contract locks can't be redirected and that the spend depends on its signatures. These methods on the engine change that behavior:

| Method | Effect |
| --- | --- |
| `spec` | Takes a closure that returns `Expect::Accept`, `Expect::Reject` or `Expect::Any` for each case, to test that a contract rejects invalid spends. |
| `mutations` | Takes a `Mutations` value and changes the transaction in half of the cases that meet the witness requirements. The spec applies to the mutated transaction. |
| `allow_unspendable` | Lets the run pass when no case is accepted, for a contract that's meant to reject every spend. |
| `without_lock_check` | Turns off the check that locked outputs can't be redirected. |
| `without_auth_check` | Turns off the check that the spend depends on its signatures. |

`Mutations::default()` changes amounts, [assets](../glossary.md#asset) ([Elements](../glossary.md#elements) only) and [timelocks](../glossary.md#timelock). Its `layout` method also changes the transaction's layout, and `everywhere` also mutates UTXOs that no contract in the scenario spends or locks.

A fuzz run fails if no case is accepted, with `No case was accepted in <count> run(s), so either the spec is faulty or the covenant is unspendable.` Fix the spec, or call `allow_unspendable` if the contract is meant to reject every spend. A run also fails if the spec returns `Expect::Any` for every case, with ``The spec made no prediction in <n> case(s), it returned `Expect::Any` for every run``. Return `Expect::Accept` or `Expect::Reject` for at least some cases. If the scenario doesn't match the contracts, the test fails with `The fuzz setup is broken, the contract was not tested:` followed by the cause. Fix the scenario's indices, arguments or witness bindings.

The default strategy favors boundary values, such as 0 and the type's maximum, and integer literals from the contract's source code and the scenario's transaction, alongside uniformly random values. Call `random_strategy` on a contract in the scenario to draw its values uniformly at random instead, or `custom_strategy` to supply your own.

Run `simplex test --fuzz` to execute fuzz tests. Plain `simplex test` doesn't run them. The `[test.fuzz]` section of `Simplex.toml` sets the number of cases (`cases`), a fixed random seed (`seed`), and the network whose parameters the test transactions use (`network`). At the end of a run, Simplex prints a summary of the cases' verdicts, rejections, mutations, and checks. When a fuzz test finds a failing case, Simplex saves its seed and generated values in a `fuzz-failures/` directory, and later runs replay saved cases before generating new ones.
