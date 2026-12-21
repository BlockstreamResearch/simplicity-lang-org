# Simplex

Simplex is a Rust toolkit for the off-chain side of [SimplicityHL](../glossary.md#simplicityhl) [smart contracts](../glossary.md#smart-contract). A [contract](../glossary.md#contract) only states the conditions for spending an [output](../glossary.md#output). Using it also takes code that computes the contract's [address](../glossary.md#address), funds it, and builds, signs and broadcasts the [transactions](../glossary.md#transaction) that spend from it with a suitable [witness](../glossary.md#witness).

Simplex has two parts. The [Rust SDK](#rust-sdk) is a library that compiles SimplicityHL [programs](../glossary.md#program), builds witnesses and transactions, runs programs locally, and submits transactions to [Liquid](../glossary.md#liquid), Liquid testnet, Bitcoin [Signet](../glossary.md#signet) or a local [regtest](../glossary.md#regtest) network. Generated contract code, tests and applications all use it. The `simplex` command-line tool is for development: it creates projects, generates Rust code for each contract, and runs tests. Applications don't depend on it.

A project typically goes through three stages:

1. Write the contract in `simf/` and run `simplex build`, which generates [artifacts](../glossary.md#artifacts): Rust code, specific to that contract, that uses the SDK to build its witnesses and spending transactions.
2. Write tests with the artifacts and the SDK, and run `simplex test`. Integration tests confirm real transactions on a local regtest [node](../glossary.md#node), so they don't need any testnet coins. [Unit and fuzz tests](simplex-unit-fuzz-tests.md) run programs locally without a node.
3. Use the same artifacts from your application to spend from the contract on a public network.

## Installing Simplex

The installer requires `curl`. `simplexup` requires `git`, `curl` and `jq`, which it uses to read the release attestation. Building and testing Simplex projects requires Cargo from a Rust installation. Install any missing tools with your platform's package manager before continuing.

You can get Simplex from the [smplx repository](https://github.com/BlockstreamResearch/smplx), or use the auto-install script, which installs `simplexup`:

```bash
curl -L https://smplx.simplicity-lang.org | bash
```

The script adds `simplexup` to your `PATH` in your shell profile, which only takes effect in new shells. Start a new terminal, or run the `source` command that the script prints, then run `simplexup` to install Simplex:

```bash
simplexup
```

If the script can't detect your shell, it fails with `simplexup: could not detect shell, manually add <directory> to your PATH.` Add that directory to `PATH` in your shell's startup file, start a new terminal, and run `simplexup`.

If you installed Simplex with `simplexup`, you can rerun `simplexup` at any time to upgrade to the most recent release.

## Using Simplex

The `simplex` command-line tool creates projects, builds contracts, and runs tests, as described below.

### Creating a project

Create a project in a new directory, then enter it:

=== "Elements"

    ```bash
    simplex init my_contract
    cd my_contract
    ```

=== "Bitcoin"

    ```bash
    simplex init --target bitcoin my_contract
    cd my_contract
    ```

    `--target bitcoin` (0.4.0+) sets `target = "bitcoin"` under `[project]` in `Simplex.toml`.

Simplex prints `Config written to:` followed by the new `Simplex.toml` path. If the directory already exists, `simplex init` fails with `entity already exists`; choose another name. `simplex init` looks up the latest `smplx-std` version on crates.io, so without network access it fails with `Failed to fetch crate info from crates.io:` followed by the cause. The failed command leaves an empty project directory behind, so remove it before you retry, or the retry fails with `entity already exists`.

The new directory contains `Cargo.toml` (already depending on `smplx-std`), `Simplex.toml`, `src/lib.rs` to let Rust code reference generated artifacts, `.gitignore`, a starter contract at `simf/p2pk.simf`, and a test template at `tests/p2pk_test.rs`.

Running `simplex init` without a name writes these files into the current directory. If any of them already exists, `simplex init` (0.4.0+) fails with `'<path>' already exists, and init doesn't overwrite existing files`. It adds any missing entries to an existing `.gitignore`. To add Simplex to an existing Rust project, create the starter project separately and merge the required files and dependency into your project.

Add or replace SimplicityHL source files in `simf/` as you go so Simplex can find them.

### Building artifacts

Run `simplex build` at the top-level directory of the project.

This process analyzes the SimplicityHL source code in `simf/` and creates corresponding Rust library files in `src/artifacts`, suitable for including from other Rust code. These library files define functions to build witnesses and blockchain transactions that spend from the individual SimplicityHL contract(s) within the Simplex project.

Whenever the SimplicityHL source code changes, rerun `simplex build` to regenerate the artifacts and keep them consistent with the contract.

Until you run `simplex build` in a new project, or after `simplex clean`, `src/artifacts` doesn't exist, so `simplex test` fails to compile with ``error[E0583]: file not found for module `artifacts` ``. Run `simplex build`, then test again.

The command parses every `.simf` file that the `[build]` section of `Simplex.toml` selects, including files without a `main` function, such as modules. Only files with a `main` function produce artifacts. If any selected file doesn't parse, the build stops with `Failed to parse source '<path>': <error>` (0.3.0+).

???+ "SimplicityHL package dependencies"
    If your contract's `.simf` files import a separate SimplicityHL package (via `use` of an external crate, not just a local module), list it under `[dependencies]` in `Simplex.toml` and run `simplex install` to fetch it before building. Importing it with `use` also requires the `imports` feature (0.4.0+), as shown in the [unit test example](simplex-unit-fuzz-tests.md#unit-tests).

### Creating tests

Create `.rs` files in `tests/` containing your integration tests. Each such file defines a series of named integration tests as Rust functions, each with a prototype like this:

=== "Elements"

    ```rust
    use simplex::elements::TestContext;

    #[simplex::test]
    fn test_name(context: TestContext) {
        // Test code goes here.
    }
    ```

=== "Bitcoin"

    ```rust
    use simplex::bitcoin::TestContext;

    #[simplex::test]
    fn test_name(context: TestContext) {
        // Test code goes here.
    }
    ```

Target-specific types, such as `TestContext`, `DraftTransaction` and `Utxo`, come from `simplex::elements` or `simplex::bitcoin` (0.4.0+). In 0.4.0, `DraftTransaction` is named `FinalTransaction` (renamed in 0.4.1).

### Running tests

Run `simplex test` to execute your complete integration test suite against a local node, along with any [unit tests](simplex-unit-fuzz-tests.md#unit-tests) (0.3.1+). Add `-v` to also display the values from `dbg!` calls in your SimplicityHL programs, along with warnings. Add `-vv` to display those plus a trace of each [jet](../glossary.md#jet) call that your programs make, with its arguments and result (or `[failed]`), and each program's [cost](../glossary.md#cost) and size. [Fuzz tests](simplex-unit-fuzz-tests.md#fuzz-tests) run only with `simplex test --fuzz`.

Pass one or more names to run only tests whose names match. Use `--target <name>` to run the tests in one file, where `<name>` is the file name in `tests/` without `.rs`. Unlike `simplex regtest --target`, this option doesn't take a network name.

The `simplex` CLI must be at least as new as the project's `smplx-std` dependency. Otherwise, every test fails with ``The simplex CLI (<version>) is older than smplx-test <version>. Update the CLI with `simplexup` `` (0.4.1+), where the CLI's version reads `before 0.4.1` for an older CLI. Run `simplexup` to upgrade the CLI, or depend on the `smplx-std` version that matches it.

### Using a persistent regtest instance

`simplex test` normally starts and stops its own node and Electrs pair for each test: [`elementsd`](../glossary.md#elementsd), or `bitcoind-simplicity` in a Bitcoin project. To inspect chain state between test runs instead of starting from scratch every time, run `simplex regtest` in a separate terminal. It starts a standalone, long-lived node pair. Then configure `simplex test` to use that pair with the `[test.rpc]` and `[test.esplora]` entries in `Simplex.toml`. `simplex regtest` starts the node for the project's target. Pass `--target elements` or `--target bitcoin` (0.4.0+) to override it.

By default, `simplex regtest` picks free ports and authenticates with the node's cookie, so the URLs and credentials change each time it starts. It prints the current values and then waits for Ctrl-C:

```text
======================================
Waiting for Ctrl-C...

Target: elements
RPC: http://127.0.0.1:<rpc port>
Esplora: http://127.0.0.1:<esplora port>
User: <rpc user>, Password: <rpc password>

Wallet: <wallet address>
======================================
```

Copy the URLs, user, and password into `Simplex.toml`, putting the user and password in quotes:

=== "Elements"

    ```toml
    [test.esplora]
    url = "http://127.0.0.1:<esplora port>"
    network = "ElementsRegtest"

    [test.rpc]
    url = "http://127.0.0.1:<rpc port>"
    username = "<rpc user>"
    password = "<rpc password>"
    ```

=== "Bitcoin"

    ```toml
    [test.esplora]
    url = "http://127.0.0.1:<esplora port>"
    network = "BitcoinRegtest"

    [test.rpc]
    url = "http://127.0.0.1:<rpc port>"
    username = "<rpc user>"
    password = "<rpc password>"
    ```

When `[test.rpc]` is present, `network` must be the regtest network shown above for the project's target. Any other value fails with ``Network name should be `<regtest network>` when RPC is specified, got: <network>``.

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
* `block_time = <seconds>` mines a block whenever that many seconds pass without one. It must be a whole number of seconds, 1 or more.

The `--auto-mine` and `--block-time <SECONDS>` flags of `simplex regtest` turn these on for one run. `--block-time` overrides a `block_time` set in `Simplex.toml`.

```toml
[regtest]
auto_mine = true
block_time = 60
```

With mining turned on, `simplex regtest` prints a line for each block it mines. If a mining attempt fails, for example while the node is busy, it prints `Mining failed: <error>` and tries again a second later.

To test an application that reads the regtest chain through an [LWK](../glossary.md#lwk) wallet, such as a web page, have `simplex regtest` also start [Waterfalls](https://github.com/RCasatta/waterfalls) (0.4.1+), the indexer that LWK wallets query for their [UTXOs](../glossary.md#utxo). Set `waterfalls = true` under `[regtest]`, or pass `--waterfalls` for one run. `simplexup` installs Waterfalls along with Simplex. `simplex regtest` then prints a `Waterfalls: <url>` line after the [Esplora](../glossary.md#esplora) URL, on a free port unless you set `waterfalls_port`. Waterfalls sends CORS headers, so a page in a browser can query it. It only supports [Elements](../glossary.md#elements), so in a Bitcoin project `simplex regtest` fails with `Waterfalls doesn't support the bitcoin regtest`.

At startup, `simplex regtest` sends regtest coins to the wallet derived from the `mnemonic` under `[regtest]`. The tests sign with the wallet derived from the `mnemonic` under `[test]`. Both settings default to the same phrase, so if you change one, change the other to match.

### Formatting SimplicityHL sources

Run `simplex fmt` (0.2.0+) to format the project's `.simf` files with `simfmt`, which `simplexup` installs alongside Simplex. With no file arguments, it formats the files that the `[build]` section of `Simplex.toml` selects. Pass one or more paths to format only those files. If the `[build]` patterns don't match any files, the command fails with `no files matched the configured simf_files patterns under '<directory>'`.

Add `--check` to report files that need formatting without changing them, as in a CI job, and `--short` to list those files instead of showing the full diff. `simplex fmt` follows the `simfmt.toml` in the project, or the [default `simfmt` configuration](https://github.com/BlockstreamResearch/simfmt/blob/master/simfmt.toml) if there isn't one. `simplex fmt` passes arguments after `--` to `simfmt` unchanged.

If `simfmt` isn't installed next to `simplex`, the command fails with `could not run simfmt at '<path>': <error>`. Rerun `simplexup` to install it.

## Rust SDK

The SDK is published as three crates, with API references on docs.rs:

<div class="nowrap-lead-columns" markdown>

| Crate | Imported as | Contents |
| --- | --- | --- |
| [`smplx-std`](https://docs.rs/smplx-std/latest/simplex/) | `simplex` | The other two crates, plus the `#[simplex::test]`, `#[simplex::unit]` and `#[simplex::fuzz]` attributes. Simplex projects and the code that `simplex build` generates use this crate. |
| [`smplx-sdk`](https://docs.rs/smplx-sdk) | `smplx_sdk` | Programs, transactions, wallets and providers. |
| [`smplx-test`](https://docs.rs/smplx-test) | `smplx_test` | The integration, unit and fuzz test frameworks. |

</div>

A project that `simplex init` creates already depends on `smplx-std`, so you don't need to add any dependencies to use the SDK in it.

### Depending on the SDK from an application

An application that uses the [artifacts](#building-artifacts) that `simplex build` generates from your contracts depends on `smplx-std`. If the application doesn't need the test framework, you can turn off `smplx-std`'s default `test` feature. To keep Simplex tests in the same crate, also list `smplx-std` with its default features under `[dev-dependencies]`, so that only test builds include the test framework:

```toml
[dependencies]
smplx-std = { version = "0.4.1", default-features = false }

[dev-dependencies]
smplx-std = { version = "0.4.1" }
```

An application that doesn't use generated artifacts can depend on `smplx-sdk` alone. With its default `provider` feature turned off, `smplx-sdk` also builds for WebAssembly. `smplx-std` doesn't build for WebAssembly, so a WebAssembly application can't use generated artifacts.

### Setting a witness after the transaction is complete

Some witnesses can only be computed once every other part of the transaction is fixed, such as a hash-based signature over the [input](../glossary.md#input)'s `sighash_all`. To spend such an input (0.4.1+), add it with `ProgramInput::with_external_witness(max_stack_bytes)`. The wallet can't run the program before the witness exists, so [fee](../glossary.md#fee) estimates count the input's witness stack as `max_stack_bytes` bytes. The bound covers the whole serialized stack, including the program, its [CMR](../glossary.md#cmr) and the control block, and can't exceed 400,000 bytes. Then complete the transaction in three calls:

1. Call `Wallet::prepare`, `prepare_strict` or `prepare_strict_fee`, which complete the transaction as the matching `finalize` methods do, apart from the external witnesses, and return a `PreparedTransaction`. Its `external_inputs()` lists the index and `sighash_all` of each such input, the value that `jet::sig_all_hash()` returns in the input's program.
2. Call `PreparedTransaction::set_witness(input_index, witness)` to set each such input's witness.
3. Call `Wallet::finalize_prepared`, which runs each such input's program with its witness and returns the finished transaction and its fee.

The `finalize` methods and `sign_tx` fail with `WalletError::MissingExternalWitness` on such an input. The [`smplx-sdk` API reference](https://docs.rs/smplx-sdk) documents the errors of each step.

## `Simplex.toml` settings

`simplex init` writes a starter `Simplex.toml`. Every setting is optional, and the Default column shows the value used when a setting is absent.

| Section | Key | Default | Purpose |
| --- | --- | --- | --- |
| `[project]` | `target` | `"elements"` | The chain the project targets: `"elements"` or `"bitcoin"` (0.4.0+). See [Creating a project](#creating-a-project). |
| `[lib]` | `targets` | `["elements", "bitcoin"]` | For a SimplicityHL library, the targets it supports. A project whose target a dependency doesn't list fails to build with ``Dependency '<name>' doesn't support the project's target `<target>`, only: <targets>`` (0.4.0+). |
| `[build]` | `src_dir` | `"simf"` | The directory that holds the project's `.simf` files. |
| `[build]` | `simf_files` | `["**/*.simf"]` | Glob patterns, relative to `src_dir`, that select the files to build and format. |
| `[build]` | `out_dir` | `"src/artifacts"` | The directory where `simplex build` writes [artifacts](#building-artifacts). |
| `[build]` | `unstable_features` | `[]` | Unstable SimplicityHL features to turn on: `"imports"`, `"enums"` or `"raw_hash"` (0.4.0+). |
| `[dependencies]` | package name | none | SimplicityHL packages that `simplex install` fetches. See [Building artifacts](#building-artifacts). |
| `[test]` | `mnemonic` | a public test phrase | The phrase of the wallet that tests sign with. See [Using a persistent regtest instance](#using-a-persistent-regtest-instance). ⚠️ Anyone can spend coins sent to the default phrase's wallet, so replace it before testing against a public network. |
| `[test]` | `bitcoins` | `5000` | The number of regtest coins that the test node sends to the test wallet, at most `7400` on Bitcoin. |
| `[test.esplora]` | `url`, `network` | none | An Esplora to test against instead of a node that `simplex test` starts. See [Using a persistent regtest instance](#using-a-persistent-regtest-instance). |
| `[test.rpc]` | `url`, `username`, `password` | none | The RPC of the node behind `[test.esplora]`. |
| `[test.fuzz]` | `cases`, `seed`, `network` | see [Fuzz tests](simplex-unit-fuzz-tests.md#fuzz-tests) | The number of cases, a fixed seed and the network of fuzz test transactions. |
| `[regtest]` | `mnemonic` | a public test phrase | The phrase of the wallet that `simplex regtest` funds at startup. |
| `[regtest]` | `bitcoins` | `5000` | The number of regtest coins that `simplex regtest` sends to that wallet, at most `7400` on Bitcoin. |
| `[regtest]` | `rpc_port`, `esplora_port` | a free port | Fixed ports for `simplex regtest`. |
| `[regtest]` | `rpc_user`, `rpc_password` | cookie authentication | Fixed RPC credentials, used when both are set. |
| `[regtest]` | `auto_mine` | `false` | Whether to mine a block as soon as a transaction arrives (0.3.1+). |
| `[regtest]` | `block_time` | none | The number of seconds without a block after which one is mined (0.3.1+). |
| `[regtest]` | `waterfalls` | `false` | Whether to also start Waterfalls. Elements only (0.4.1+). See [Using a persistent regtest instance](#using-a-persistent-regtest-instance). |
| `[regtest]` | `waterfalls_port` | a free port | A fixed port for Waterfalls (0.4.1+). |

## Examples

[`BlockstreamResearch/smplx/examples`](https://github.com/BlockstreamResearch/smplx/tree/master/examples) contains sample Simplex projects demonstrating how to create integration, unit and fuzz tests.

The current examples are:

* `examples/elements` (demonstrates a pay-to-public-key contract, called `p2pk.simf`, with integration, unit and fuzz tests; its unit tests cover a library function that verifies a signature)
* `examples/bitcoin` (the same project on Bitcoin, without the [confidential](../glossary.md#confidential) transaction test)

Each has a `README.md` file describing the project and how to invoke its Simplex test suite.

You can also experiment with Simplex online in your browser using the [Simplicity Codespace](https://github.com/codespaces/new/blockstream/simplicity-codespace).
