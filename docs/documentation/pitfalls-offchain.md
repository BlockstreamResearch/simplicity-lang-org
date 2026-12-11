# Pitfalls: Off-chain software

Indexers, wallets, block explorers, and applications read a [contract](../glossary.md#contract)'s [transactions](../glossary.md#transaction) from the chain. This page covers what that software can and can't rely on.

## Fields the contract doesn't constrain

Apart from the consensus rules and the spending conditions of the transaction's other inputs, a contract's assertions are the only constraints on a transaction that spends it. Whoever builds the transaction chooses everything else, including the parts an indexer, wallet, block explorer, or application reads. A check on `jet::output_script_hash(0)` doesn't say anything about what appears at other indices, and the spender chooses the order of [outputs](../glossary.md#output).

An indexer that classifies a spend by the transaction's shape, such as how many outputs it has, which of them are null-data outputs, or what sits at index 2, lets the spender choose the classification. Where the contract pins those positions, the classification is reliable. Where it doesn't, a spender can shape a transaction so that indexers and block explorers report an outcome that didn't happen. This misleads users without taking anyone's funds, so a review that only asks whether funds can be stolen tends to miss it.

Classify spends by something the contract constrains: the branch taken, the state transition, or the scriptPubKey hash recomputed from the contract and its expected next state. Derive the parser from the contract's own layout rather than from observed transactions, so that after a change to the contract, the parser rejects transactions it doesn't recognize instead of misclassifying them. Treat an unrecognized spend as an error, rather than letting it fall through to a default case.

## Witness data the contract doesn't require

A signature over the transaction's [sighash](../glossary.md#sighash), such as one checked against `jet::sig_all_hash`, commits to the transaction but not to its [witness](../glossary.md#witness). Any witness the program accepts for that transaction is valid. Whoever builds the transaction chooses which one to publish. Until the transaction confirms, anyone who relays it can also change the witness, for example by removing a signature the program doesn't need, as long as the program still accepts the result. This is witness malleability. The txid stays the same, but the wtxid changes.

Software that reads the witness of a confirmed spend can rely only on what the program requires in every valid witness.

### Data another party extracts

Some protocols depend on a party learning a secret from the witness of a spend. In a hash-locked swap, Bob claims the [Liquid](../glossary.md#liquid) side by revealing a preimage, and Alice reads the preimage from his witness to claim the other side. The swap is atomic only if Bob can't claim without publishing the preimage.

This claim path, adapted from [`htlc.simf`](https://github.com/BlockstreamResearch/SimplicityHL/blob/master/examples/htlc.simf), lets a cosigner's signature stand in for the preimage. The cosigner might sign only after Bob shows it the preimage, but that check happens off-chain. Once Bob has the cosigner's signature, he can claim without publishing the preimage, and Alice can't claim her side:

```simplicityhl
// Don't use: Bob can claim without revealing the preimage.
fn complete_spend(proof: Either<u256, Signature>, recipient_sig: Signature) {
    let recipient_pk: Pubkey = 0x79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798; // 1 * G
    checksig(recipient_pk, recipient_sig);
    match proof {
        Left(preimage: u256) => {
            let expected_hash: u256 = 0x66687aadf862bd776c8fc18b8e9f8e20089714856ee233b3902a591d0d5f2925;
            assert!(jet::eq_256(sha2(preimage), expected_hash));
        },
        Right(cosigner_sig: Signature) => {
            let cosigner_pk: Pubkey = 0xf9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9; // 3 * G
            checksig(cosigner_pk, cosigner_sig);
        },
    }
}
```

Require the preimage on every path that pays Bob, as `htlc.simf` does. If the cosigner has a role, such as resolving disputes, give it a separate branch whose transaction can't pay Bob the swap amount.

An adaptor-signature swap has the same requirement, but for a completed signature, not a preimage. Alice gives Bob a pre-signature that he can complete only by using the secret, and Alice computes the secret from the completed signature once it's on chain. The contract is often an ordinary [multisig](../glossary.md#multisig) that doesn't mention the secret, so nothing in it shows which signature the swap depends on.

!!! warning "Check every spending path against what other parties extract"
    A threshold that lets other keys stand in for the signature that reveals the secret breaks the swap. For example, if the contract accepts any 2 of Alice, Bob, and a cosigner, Bob can claim with his own and the cosigner's signatures, and the secret never appears on chain. With all three signatures in a published witness, anyone who relays the transaction can remove Alice's. Review the contract's spending conditions against every piece of data that another party has to extract, even when the contract doesn't mention that data.

### Which signers appear on chain

The witness is also the public record of who approved a spend. A k-of-n contract that accepts at least k signatures lets whoever relays a spend with more than k signatures remove the extras, so the record shows whichever k signers that party chooses. That matters when anyone relies on the record, for example to pay an arbiter that took part, or to check that each party played its agreed role.

Require exactly k signatures, as [`p2ms.simf`](https://github.com/BlockstreamResearch/SimplicityHL/blob/master/examples/p2ms.simf) does:

```simplicityhl
assert!(jet::eq_8(counter3, threshold)); // not jet::le_8(threshold, counter3)
```

With exactly k, an outsider can't remove a signature or add one. Signers who hold more than k signatures on the same transaction can still choose which k to publish.

### Recognizing a transaction after it confirms

Because the witness can change before the transaction confirms, the version that confirms can have a different wtxid and different bytes from the one a wallet built. A wallet that looks for its transaction by wtxid or by its raw bytes may decide that the transaction failed, or that its inputs were double-spent, even though the payment went through. If it then pays again, the payment is made twice. Track transactions by txid and by the outpoints they spend.

## Unsolicited outputs at a contract's address

Anyone can create outputs at a contract's [address](../glossary.md#address) at any time, in any amount. On Liquid, they can hold any [asset](../glossary.md#asset), and with an asset the sender issued for the purpose, each one costs only an ordinary transaction [fee](../glossary.md#fee). Software that finds a contract's [UTXOs](../glossary.md#utxo) by address alone sees whatever a stranger chooses to put there.

An indexer, wallet, or application that tracks a contract needs to allow for this:

* Check the asset and amount of every UTXO at the address, and ignore UTXOs that the contract doesn't use.
* On Liquid, treat a [confidential](../glossary.md#confidential) UTXO that can't be unblinded as unknown. If the contract can't spend confidential [inputs](../glossary.md#input), ignore such a UTXO, since it can't be part of the contract's working balance.
* Follow each UTXO of a contract with [state](state.md) back through its spending transactions to a known creation, to tell which UTXOs belong to a particular instance's history (its lineage). Anyone can compute the address of any state and pay to it, which creates a separate instance that starts in that state without going through any of the contract's transitions.
* Track instances by outpoint where possible, rather than by listing the address, so that a large number of unsolicited UTXOs doesn't slow down lookups or hide the real ones.

Lineage shows whether a UTXO is part of an instance's history, not whether it's legitimate. Two kinds of legitimate payment also lack lineage: the creator topping up the contract by paying its address again, and a party paying an earlier state's address to undo a transaction. An unsolicited instance is often spendable on exactly the same terms as the original. Paying an allowance [covenant](../glossary.md#covenant)'s address creates a second allowance with its own [timelock](../glossary.md#timelock), which the beneficiary can also claim. Paying the address of a prediction market's "resolved as NO" state creates a UTXO that holders of `NO` [tokens](../glossary.md#token) can claim, whatever the [oracle](../glossary.md#oracle) reported.

Which UTXOs software should count depends on the question it answers:

* To report an instance's history, such as what the oracle reported, how much the creator deposited, or how much of an allowance remains, count only the instance's lineage.
* To show a user what they can claim, include every UTXO at the address that the user can spend, as a Bitcoin wallet shows a payment from an unknown sender. Show unsolicited instances separately from the original, since their origin is unknown.

Before offering to claim an unsolicited instance, check what the claim consumes and what it returns. A claim that burns a token gives up the same token whichever instance pays out, so an unsolicited instance that pays less per token is a worse trade than the original. An instance holding less than the fee to claim it isn't worth claiming, and anyone who wants to waste users' fees can create many of those. Claiming an unsolicited instance in the same transaction as the original links the two publicly, and runs into the double-counting described in [Shared outputs and amount constraints](pitfalls-composability.md#shared-outputs-and-amount-constraints) unless the contract handles several instances.

An application that picks a UTXO by address without these checks can build a spend against an unsolicited UTXO: one that fails because the UTXO holds the wrong asset, or one that spends something other than what the user intended. A contract that accepts another UTXO's scriptPubKey hash as evidence of that UTXO's state has the same problem on-chain. A stranger can pay the address of any state, so a matching hash shows only that a UTXO exists in that state, not that it got there through the contract's own transitions.
