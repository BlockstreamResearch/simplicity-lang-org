# Simplex

Simplex is a development framework and orchestration tool for [SimplicityHL](../glossary.md#simplicityhl) [smart contracts](../glossary.md#smart-contract). It assumes a Rust development environment, and helps you create applications and tools in Rust to interact with the underlying [contract](../glossary.md#contract).

Simplex defines and runs realistic smart contract integration tests in Rust. It runs the tests against a local instance of [`elementsd`](../glossary.md#elementsd), which provides a customizable [Liquid Network](../glossary.md#liquid)-like environment for test [transactions](../glossary.md#transaction), so the tests don't broadcast any transactions on Liquid testnet.

A Simplex project's `Simplex.toml` file (automatically created by `simplex init`, as described below) configures the details of this test environment.

## Installing Simplex

The installer requires git and curl. `simplexup` also requires jq to read the release attestation, and Cargo from a Rust installation. Install any missing tools with your platform's package manager before continuing.

You can get Simplex from the [smplx repository](https://github.com/BlockstreamResearch/smplx), or use the auto-install script:

```bash
curl -L https://smplx.simplicity-lang.org | bash
simplexup
```

If you installed Simplex with `simplexup`, you can rerun `simplexup` at any time to upgrade to the most recent release.

## Rust SDK

Simplex includes a Rust SDK with modules that compile SimplicityHL [programs](../glossary.md#program), build [witnesses](../glossary.md#witness) and transactions, and execute programs locally or in on-chain transactions. Applications and integration tests can use it to construct and spend contract transactions.

Simplex projects depend on [`smplx-std`](https://docs.rs/smplx-std/latest/simplex/), which Rust code imports as `simplex`. It includes the SDK, the test framework and the `#[simplex::test]` attribute. Applications that don't use the test framework can depend on [`smplx-sdk`](https://docs.rs/smplx-sdk) alone. With its default `provider` feature turned off, `smplx-sdk` also builds for WebAssembly.

## Using Simplex

The `simplex` command-line tool creates projects, builds contracts, and runs tests, as described below.

### Creating a project

Create a project in a new directory, then enter it:

```bash
simplex init my_contract
cd my_contract
```

Simplex prints `Config written to:` followed by the new `Simplex.toml` path. If the directory already exists, `simplex init` fails with `entity already exists`; choose another name.

The new directory contains `Cargo.toml` (already depending on `smplx-std`), `Simplex.toml`, `src/lib.rs` to let Rust code reference generated [artifacts](../glossary.md#artifacts), `.gitignore`, a starter contract at `simf/p2pk.simf`, and a test template at `tests/p2pk_test.rs`.

!!! warning "Initializing in place overwrites starter files"
    Running `simplex init` without a name writes these files into the current directory and overwrites existing files at those paths. Use it only in an empty directory. To add Simplex to an existing Rust project, create the starter project separately and merge the required files and dependency into your project.

Add or replace SimplicityHL source files in `simf/` as you go so Simplex can find them.

### Building artifacts

Run `simplex build` at the top-level directory of the project.

This process analyzes the SimplicityHL source code in `simf/` and creates corresponding Rust library files in `src/artifacts`, suitable for including from other Rust code. These library files define functions to build witnesses and blockchain transactions that spend from the individual SimplicityHL contract(s) within the Simplex project.

Whenever the SimplicityHL source code changes, rerun `simplex build` to regenerate the artifacts and keep them consistent with the contract.

`simplex build` parses every `.simf` file that the `[build]` section of `Simplex.toml` selects, including files without a `main` function, such as modules. Only files with a `main` function produce artifacts. If any selected file doesn't parse, the build stops with `Failed to parse source '<path>': <error>` (0.3.0+). Fix the syntax error that `<error>` describes in the file at `<path>`, then run `simplex build` again. Simplex 0.2.0 instead prints `warning: skipping '<path>' as it doesn't parse: <error>`, continues the build without that file, and doesn't generate its artifacts.

???+ "SimplicityHL package dependencies"
    If your contract's `.simf` files import a separate SimplicityHL package (via `use` of an external crate, not just a local module), list it under `[dependencies]` in `Simplex.toml` and run `simplex install` to fetch it before building.

### Creating tests

Create `.rs` files in `tests/` containing your integration tests. Each such file defines a series of named integration tests as Rust functions, each with a prototype like this:

```rust
#[simplex::test]
fn test_name(context: simplex::TestContext) {
    // Test code goes here.
}
```

### Running tests

Run `simplex test` to execute your complete integration test suite against a local `elementsd`, along with any [unit tests](#writing-and-running-unit-tests) (0.3.1+). Add `-v` to also display the values from `dbg!` calls in your SimplicityHL programs, along with warnings. Add `-vv` to display those plus a trace of each [jet](../glossary.md#jet) call that your programs make, with its arguments and result (or `[failed]`), and each program's [cost](../glossary.md#cost) and size.

Pass one or more names to run only tests whose names match. Use `--target <name>` to run the tests in one file, where `<name>` is the file name in `tests/` without `.rs`.

### Using a persistent regtest instance

`simplex test` normally starts and stops its own `elementsd`/Electrs pair for each test. Run `simplex regtest` in a separate terminal to instead start a standalone, long-lived [node](../glossary.md#node) pair, then configure `simplex test` to use it with the `[test.rpc]` and `[test.esplora]` entries in `Simplex.toml`. This is useful when you want to inspect chain state between test runs instead of starting from scratch every time.

By default, `simplex regtest` picks free ports and authenticates with the node's cookie, so the URLs and credentials change each time it starts. It prints the current values and then waits for Ctrl-C:

```text
======================================
Waiting for Ctrl-C...

RPC: http://127.0.0.1:<rpc port>
Esplora: http://127.0.0.1:<esplora port>
User: "<rpc user>", Password: "<rpc password>"

Signer: <signer address>
======================================
```

Copy the URLs, user, and password into `Simplex.toml`. The user and password are printed as quoted strings that you can paste as they are:

```toml
[test.esplora]
url = "http://127.0.0.1:<esplora port>"
network = "ElementsRegtest"

[test.rpc]
url = "http://127.0.0.1:<rpc port>"
username = "<rpc user>"
password = "<rpc password>"
```

When `[test.rpc]` is present, `network` must be `ElementsRegtest`. Any other value fails with ``Network name should be `ElementsRegtest` when RPC is specified, got: <network>``.

To keep the same values across restarts, set them under `[regtest]` instead. `rpc_port` and `esplora_port` each fix one port, and `rpc_user` and `rpc_password` replace cookie authentication when you set both:

```toml
[regtest]
rpc_port = 18443
esplora_port = 3000
rpc_user = "user"
rpc_password = "password"
```

By default, the node mines a block only when Simplex sends it a transaction, so a transaction that another tool submits stays in the node's mempool. To mine those too (0.3.1+), turn on one or both of these settings under `[regtest]`:

* `auto_mine = true` mines a block as soon as a transaction arrives in the mempool.
* `block_time` mines a block whenever that many seconds pass without one. It must be a whole number of seconds, 1 or more.

The `--auto-mine` and `--block-time <SECONDS>` flags of `simplex regtest` turn these on for one run. `--block-time` overrides a `block_time` set in `Simplex.toml`. A `--block-time` of 0 fails with `error: invalid value '0' for '--block-time <SECONDS>': number would be zero for non-zero type`.

```toml
[regtest]
auto_mine = true
block_time = 60
```

With mining turned on, `simplex regtest` adds `Mining: as soon as transactions arrive`, `Mining: every <seconds> seconds without a block`, or both, to the values it prints at startup. It then prints `Mined block <height> (<count> transaction(s))` for each block it mines. If a mining attempt fails, for example while the node is busy, it prints `Mining failed: <error>` and tries again a second later.

At startup, `simplex regtest` sends [regtest](../glossary.md#regtest) coins to the wallet derived from the `mnemonic` under `[regtest]`. The tests sign with the wallet derived from the `mnemonic` under `[test]`. Both settings default to the same phrase, so if you change one, change the other to match.

### Writing and running unit tests

Simplex (0.3.1+) can also run *unit tests*, which run one SimplicityHL program with witness values that you choose and check whether the program accepts them. Unit tests run entirely locally and don't start or contact `elementsd`.

To test a function from a module, which doesn't produce [artifacts](#building-artifacts) by itself, write a *mock*: a small program whose `main` calls the function. In the `my_contract` project created above, save this module as `simf/math.simf`:

```simplicityhl
pub fn safe_add(a: u32, b: u32) -> u32 {
    let (carry, sum): (bool, u32) = jet::add_32(a, b);
    assert!(jet::eq_1(<bool>::into(carry), 0));

    sum
}
```

Save this mock, which checks the function's result against the witness value `SUM`, as `simf/mocks/safe_add.simf`:

```simplicityhl
use crate::math::safe_add;

fn main() {
    let sum: u32 = safe_add(witness::A, witness::B);
    assert!(jet::eq_32(sum, witness::SUM));
}
```

Run `simplex build`, which generates the mock's artifacts in the `mocks` module, then save this test as `tests/safe_add_unit.rs`:

```rust
use simplex::{Rejection, TestContext, UnitMode};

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
| `Assertion` | `assertion` | A jet failed, for example in `assert!`. |
| `Panic` | `panic` | The program reached `panic!`. |
| `Unwrap` | `unwrap` | The program reached a [pruned](../glossary.md#pruning) branch, for example by calling `unwrap` on `None`. |
| `Resource` | `resource limit` | The program exceeded a Bit Machine limit. |
| `Budget` | `witness budget` | The program costs more than its witness pays for. |

These methods call `run` and make the test fail unless the outcome matches:

| Method | Passes when the program | Failure message |
| --- | --- | --- |
| `accepts` | accepts | `expected accepted, got rejected (<reason>)` |
| `rejects` | rejects for any reason | `expected rejected, got accepted` |
| `rejects_with` | rejects for the given reason | `expected rejected (<reason>), got <outcome>` |

To test a program that inspects the spending transaction, such as one that verifies a signature, build a `FinalTransaction` and call `context.run_in(&transaction, index)`. The input at `index` must spend a UTXO locked by the program, such as `UTXO::explicit(OutPoint::default(), program.get_script_pubkey(network), 0, network.policy_asset())`, where `network` is `context.get_network()`. `run_in` signs the transaction with the default signer, replacing each `ProgramSignature` witness value with a valid signature. It then returns the outcome of the program that spends input `index`. `run_in_signed_by` signs with a signer you choose, such as one from `context.random_signer()`. [`examples/basic/tests/basic_unit.rs`](https://github.com/BlockstreamResearch/smplx/blob/master/examples/basic/tests/basic_unit.rs) tests a signature check this way.

Some failures are in the test rather than in the program, such as a witness that doesn't match the program's witness types, or an input that doesn't spend the program's UTXO. Then `run` and `run_in` return an error instead of an outcome, and `accepts`, `rejects` and `rejects_with` fail the test with that error. Its message starts with `The test setup is broken:`, followed by the cause, such as `witness does not fit the program: <error>` or `transaction does not fit the program: <error>`. Fix the test's arguments, witness or transaction.

Run `simplex test --unit` to execute only the unit tests. The example passes when the output lists `safe_add_test__smplx_unit` as `PASS` and the summary reports no failures. Plain `simplex test` runs the unit tests along with the integration tests, including the starter `tests/p2pk_test.rs`, whose template test fails with `not yet implemented` until you fill it in. `--unit` can't be combined with `--fuzz` or `--no-simplex`.

### Writing and running fuzz tests

Simplex (0.1.0+) can also run *fuzz tests*, which check a contract's logic and invariants against many randomly generated inputs instead of one hand-built transaction. Fuzz tests run entirely locally and don't start or contact `elementsd`. Simplex itself runs the contract internally in a [Simplicity](../glossary.md#simplicity) Bit Machine environment.

A fuzz test is marked `#[simplex::fuzz]`, receives a `TestContext<FuzzMode>`, and runs a fuzz engine on a *scenario*: a template transaction together with the contracts that spend its inputs or lock its outputs. This test fuzzes the starter project's pay-to-public-key contract, which spends input 0 (0.2.0+). Build the [starter project's artifacts](#building-artifacts), then save this test as `tests/p2pk_fuzz.rs` in the `my_contract` project created above:

```rust
use simplex::{FuzzMode, TestContext};

use simplex::fuzz::Scenario;
use simplex::transaction::{FinalTransaction, PartialInput, ProgramInput, ProgramSignature};

use simplex_my_contract::artifacts::p2pk::P2pkProgram;
use simplex_my_contract::artifacts::p2pk::derived_p2pk::{P2pkArguments, P2pkWitness};

#[simplex::fuzz]
fn p2pk_fuzz_test(context: TestContext<FuzzMode>) {
    let signer = context.get_default_signer();

    let public_key = signer.get_schnorr_public_key().serialize();
    let program = P2pkProgram::new(P2pkArguments { public_key }).as_ref().clone();

    // Ask the signer to replace each fuzzed `SIGNATURE` with a valid signature.
    let mut transaction = FinalTransaction::new();
    transaction.add_program_input(
        PartialInput::default(),
        ProgramInput::new(Box::new(program), P2pkWitness::default()),
        Some(ProgramSignature::new("SIGNATURE")),
    );

    let mut scenario = Scenario::new(transaction);
    // Keep the signer's public key fixed while fuzzing the witness.
    scenario
        .add::<P2pkProgram>("p2pk")
        .spends(0)
        .bind_arguments(move |arguments, _| arguments.public_key = public_key);

    context.engine(scenario).run();
}
```

`Scenario::add::<P>(name)` adds a contract to the scenario, and `spends(index)` and `locks(index)` name the transaction input it spends and the output it locks. For each case, the engine generates values for each contract's arguments and witness, builds the transaction, and executes it. `bind_arguments` and `bind_witness` set values from the case instead of generating them. In the example, `bind_arguments` keeps the public key equal to the test signer's.

Randomly generated values are almost never valid signatures, so a contract that checks a signature would reject nearly every case. `ProgramSignature::new("SIGNATURE")` asks the test signer to replace the witness value named `SIGNATURE` with a valid signature over each generated transaction.

By default, the engine expects every spend to be accepted, and a case fails if execution fails. To test that a contract rejects invalid spends, call `spec` on the engine with a closure that returns `Expect::Accept`, `Expect::Reject`, or `Expect::Any` for each case. `mutations` changes the transaction's amounts, [assets](../glossary.md#asset), [timelocks](../glossary.md#timelock), or layout in half the cases, and the spec applies to the mutated transaction. For each accepted spend, the engine also checks that the outputs the contract locks can't be redirected and that the spend depends on its signatures. `without_lock_check` and `without_auth_check` turn these checks off.

The default strategy draws integer values from a mix of uniformly random values, boundary values (such as 0, 1, powers of two and one less than them, and the type's maximum), integer literals that appear in the contract's source code or in the scenario's transaction (such as its amounts), plus or minus 1, and indices up to the transaction's input or output count, whichever is larger. It also sometimes copies one generated value into another field of the same case, so the engine exercises comparisons between fields. These choices make the fuzzer more likely to find the specific values at which a contract's behavior changes. Call `random_strategy` on a contract in the scenario to draw its values uniformly at random instead, or `custom_strategy` to supply your own.

Run `simplex test --fuzz` to execute fuzz tests. Plain `simplex test` doesn't run them. The `[test.fuzz]` section of `Simplex.toml` sets the number of cases (`cases`), a fixed random seed (`seed`), and the network whose parameters the test transactions use (`network`). At the end of a run, Simplex prints a summary of the cases' verdicts, rejections, mutations, and checks. When a fuzz test finds a failing case, Simplex saves its seed and generated values in a `fuzz-failures/` directory, and later runs replay saved cases before generating new ones.

### Formatting SimplicityHL sources

Run `simplex fmt` (0.2.0+) to format the project's `.simf` files with `simfmt`, which `simplexup` installs alongside Simplex. With no file arguments, it formats the files that the `[build]` section of `Simplex.toml` selects. Pass one or more paths to format only those files.

Add `--check` to report files that need formatting without changing them, as in a CI job, and `--short` to list those files instead of showing the full diff. `simplex fmt` follows the `simfmt.toml` in the project, or the [default `simfmt` configuration](https://github.com/BlockstreamResearch/simfmt/blob/master/simfmt.toml) if there isn't one. `simplex fmt` passes arguments after `--` to `simfmt` unchanged.

If `simfmt` isn't installed next to `simplex`, the command fails with `could not run simfmt at '<path>': <error>`. Rerun `simplexup` to install it.

## Examples

[`BlockstreamResearch/smplx/examples`](https://github.com/BlockstreamResearch/smplx/tree/master/examples) contains sample Simplex projects demonstrating how to create integration, unit and fuzz tests.

The current examples are:

* `examples/basic` (demonstrates a pay-to-public-key contract, called `p2pk.simf`, with integration, unit and fuzz tests; its unit tests cover a library function that verifies a signature)
<!-- * `examples/last_will` (demonstrates a recursive covenant with a timeout-based inheritance mechanism, called `last_will.simf`) -->

Each has a `README.md` file describing the project and how to invoke its Simplex test suite.

You can also experiment with Simplex online in your browser using the [Simplicity Codespace](https://github.com/codespaces/new/blockstream/simplicity-codespace).
