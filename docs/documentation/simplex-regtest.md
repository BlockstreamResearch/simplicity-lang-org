# Simplex regtest node

`simplex test` normally starts and stops its own [regtest](../glossary.md#regtest) [node](../glossary.md#node) and Electrs pair for each test: [`elementsd`](../glossary.md#elementsd), or `bitcoind-simplicity` in a Bitcoin project. To inspect chain state between test runs instead of starting from scratch every time, run `simplex regtest` in a separate terminal. It starts a standalone, long-lived node pair that [Simplex](simplex.md) tests and other tools can share.

## Starting the node

Run `simplex regtest` at the top-level directory of the project. It starts the node for the project's target. Pass `--target elements` or `--target bitcoin` (0.4.0+) to override it.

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

## Connecting tests to the node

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

`simplex test` then runs its tests against this node instead of starting its own.

When `[test.rpc]` is present, `network` must be the regtest network shown above for the project's target. Any other value fails with ``Network name should be `<regtest network>` when RPC is specified, got: <network>``.

At startup, `simplex regtest` sends regtest coins to the wallet derived from the `mnemonic` under `[regtest]`. The tests sign with the wallet derived from the `mnemonic` under `[test]`. Both settings default to the same phrase, so if you change one, change the other to match.

## Keeping the same ports and credentials

To keep the same values across restarts, set them under `[regtest]` instead. `rpc_port` and `esplora_port` each fix one port, and `rpc_user` and `rpc_password` replace cookie authentication when you set both:

```toml
[regtest]
rpc_port = 18443
esplora_port = 3000
rpc_user = "user"
rpc_password = "password"
```

## Mining blocks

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

## Testing a wallet application

To test an application that reads the regtest chain through an [LWK](../glossary.md#lwk) wallet, such as a web page, have `simplex regtest` also start [Waterfalls](https://github.com/RCasatta/waterfalls) (0.4.1+), the indexer that LWK wallets query for their [UTXOs](../glossary.md#utxo). Set `waterfalls = true` under `[regtest]`, or pass `--waterfalls` for one run. `simplexup` installs Waterfalls along with Simplex. `simplex regtest` then prints a `Waterfalls: <url>` line after the [Esplora](../glossary.md#esplora) URL, on a free port unless you set `waterfalls_port`. Waterfalls sends CORS headers, so a page in a browser can query it. It only supports [Elements](../glossary.md#elements), so in a Bitcoin project `simplex regtest` fails with `Waterfalls doesn't support the bitcoin regtest`.
