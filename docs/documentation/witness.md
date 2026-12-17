# Witnesses in SimplicityHL development

When you spend from a Simplicity [contract](../glossary.md#contract) on the blockchain, you'll need to build and attach [witness](../glossary.md#witness) data for each input that spends an output locked by a Simplicity contract.

One can think of a Simplicity [program](../glossary.md#program) as a function that deterministically answers "yes" or "no" to each proposed spend of an output it locks. The input data for this function is the specific [transaction](../glossary.md#transaction) details, together with data supplied by whoever proposes the transaction, which is collectively known as a *witness*. Under the [execution model](execution-model.md), anyone can propose a transaction to spend [assets](../glossary.md#asset) at any time, so the witness gives the contract the evidence, such as signatures, that it checks to decide whether this spend is authorized. The form of the expected witness is determined in advance by the Simplicity program, just as any function definition determines what kind of input that function expects.

The term "witness" here is adopted from its existing use in other kinds of Bitcoin transactions, and originally from a related meaning in computer science.

Among other things, a witness will usually contain digital signatures from some party or parties approving the proposed transaction. It might also include things like:

* amounts (for example, how much of an asset is requested to be spent or transferred)
* [oracle](../glossary.md#oracle) statements (confirming some fact about the outside world)
* [state](state.md) carried over from earlier transactions
* values representing *choices* among several actions that can be taken at a certain moment (for example, whether a payment should proceed or be canceled and refunded)

The witness is directly attached to the transaction and forms a part of it; if the transaction is confirmed, the witness data will be publicly visible on the blockchain as part of the confirmed transaction.

In an end-user application, witness data will typically be built by wallet or app software that understands how to spend from a specific contract on the user's behalf. During the contract development process, developers might build it manually.

This document uses "inputs" informally in the typical software development sense of [data provided to a function or program](https://en.wikipedia.org/wiki/Parameter_(computer_programming)), not the blockchain-specific sense of [inputs](../glossary.md#input): the specific [UTXOs](../glossary.md#utxo) consumed by a transaction (which will also be details relevant to many contracts' logic).

For the practical mechanics of building `.wit` files, compiling them with `simc`, and formatting every SimplicityHL type as a witness value, see the [`.wit` file reference](witness-format.md).
