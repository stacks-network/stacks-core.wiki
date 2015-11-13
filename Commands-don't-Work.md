Sometimes when you issue a command to Blockstore via the [blockstore-client](https://github.com/blockstack/blockstore) package, it will fail with an error.  This page describes common failures that can affect multiple commands.

# Rejected Transactions

If blockstore-cli fails to send the transaction, then no money will be spent from your wallet, you will not see a `transaction_hash` in the command output, and your profile will not be affected at all.  However, you will need to find out why:

* **Make sure you have enough BTC in your wallet.** Updating, transferring, and revoking a name only costs as much as the dust fee and miners fees, but you will need the funds to be present and confirmed by the miners first.
* **Make sure you have no unconfirmed transactions.** A lot of miners won't accept transactions that have unconfirmed unspent outputs. Try waiting about an hour and try again, to make sure that all your unconfirmed transactions get accepted onto the main blockchain.
* If you are using a subsidized transaction from Blockstore, **try waiting 30 minutes and asking for a new one.**  It is possible that the Blockstore host's UTXO provider did not supply the right unspent outputs for your address.  If the problem persists, you may need to contact the Blockstore operator.
* If all else fails, **try configuring Blockstore to use a different UTXO provider.** Sometimes, a UTXO provider won't see your unspent outputs for some time.