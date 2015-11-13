Sometimes when you issue a command to Blockstore via the [blockstore-client](https://github.com/blockstack/blockstore) package, it will fail with an error.  This page describes common failures that can affect multiple commands.

# Rejected Transactions

If `blockstore-cli` fails to send the transaction, then no money will be spent from your wallet, you will not see a `transaction_hash` in the command output, and your profile will not be affected at all.  However, you will need to find out why:

* **Are you using the right private key?**  If you send a transaction with the wrong private key, it might not have any funds associated with it.
* **Make sure you have enough BTC in your wallet.** Updating, transferring, and revoking a name only costs as much as the dust fee and miners fees, but you will need the funds to be present and confirmed by the miners first.
* **Make sure you have no unconfirmed transactions.** A lot of miners won't accept transactions that have unconfirmed unspent outputs. Try waiting about an hour and try again, to make sure that all your unconfirmed transactions get accepted onto the main blockchain.
* If you are using a subsidized transaction from Blockstore, **try waiting 30 minutes and asking for a new one.**  It is possible that the Blockstore operator's node is misconfigured, or its UTXO provider did not supply the right unspent outputs for your address.  If the problem persists, you may need to contact the operator.
* If all else fails, **try configuring Blockstore to use a different UTXO provider.** Sometimes, a UTXO provider won't see your unspent outputs for some time.

# Rejected Name Operations

Sometimes a transaction will be successfully written to the blockchain, but Blockstore will reject it.  You can tell whether or not Blockstore rejected a transaction by searching for it in the logfile (by default, this is `~/.blockstore/blockstore.log.indexer`).  If this happens to you, it might be for the following reasons:

* **Did you use the right private key?**  If you send a Blockstore operation with the wrong private key, Blockstore will not accept it.  This is because only a particular principal (or set of principals) can control a name or namespace.  Refer to the documentation on the specific command to see which private key(s) are required.
* **Was there a delay in sending the transaction?** Some transactions (like name updates) must be sent and discovered by Blockstore within a limited amount of time.  In the unlikely case that this doesn't happen for you, you will need to re-send the transaction.  It is best to try to find out why your transaction took so long to get incorporated into the blockchain, because it may happen again (examples:  the miner you contacted was on a shorter fork; the blockchain is experiencing very high load, etc.).
* **Is Blockstore scanning the longest blockchain fork?**  Sometimes the blockchain can fork, and the Blockstore node that sent your transaction originally might be on a different fork than you.  This means that its view of the world will diverge from all the other Blockstore nodes.  If you are running a Blockstore node and this happens, please refer to the [[Blockchain Fork Recovery]] section.