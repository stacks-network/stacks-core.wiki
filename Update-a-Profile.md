This page shows how to update a profile.  You will need to have installed [blockstore-client](https://github.com/blockstack/blockstore-client) first, and you'll need access to a running Blockstore node that you trust.

# Requirements

To update your profile with `blockstore-cli`, you will need:

* your private key
* your new profile information, as a JSON document

# Updating

The command format is:

```
$ blockstore-cli update <name.namespace> <JSON string> <privatekey> [txid]
```

The command returns a JSON object on success, where the following keys are guaranteed to be present:

```
{
   "transaction_hash": <the transaction ID on the blockchain that contains this update>
   "data": <the OP_RETURN data>
}
```

On error, the command returns a JSON object with an `error` field, which maps to a string with an error message.

**Example**

Suppose `swiftonsecurity.id` stored her new profile information to `~/swiftonsecurity.json`.  Suppose her private key is `5JZAZzZo5JvCEc4x9pkNAdkLf468H4KVMMhrwcv6WKFJ9x3ZC7m`.  Then, the command to update the profile data is:

```
$ blockstore-cli update swiftonsecurity.id "$(cat ~/swiftonsecurity.json)" 5JZAZzZo5JvCEc4x9pkNAdkLf468H4KVMMhrwcv6WKFJ9x3ZC7m
```

Suppose the hash of `~/swiftonsecurity.json` was `1111111111111111111111111111111111111111`. Upon success, the command would print some JSON with these fields (and possibly others):

```
{
    "transaction_hash": "269874f5a3847e0e869c982b5edfcb3a77b26f04dcfcfc0bdf1c75cf8fbacf35", 
    "data": "69642bf50e0772f0fe75587a362451742a7cf01111111111111111111111111111111111111111"
}
```

Note that `1111111111111111111111111111111111111111` is the hash of the profile data, and is embedded in the OP_RETURN.

# Troubleshooting

When you update your profile, what happens behind the scenes is that `blockstore-cli` first sends a transaction to the blockchain, and then it tries to replicate the JSON to the Blockstore DHT (as well as any other storage providers `blockstore-cli` is configured to use).

## The transaction did not go through

If `blockstore-cli` fails in any way, you will get an `error` message.  If it failed to send the transaction, then no money will be spent from your wallet, you will not get a `transaction_hash` back, and your profile will not be replicated (it will be as if nothing happened at all).  The steps to fix this are:

* **Make sure you have enough BTC in your wallet.**  Updating your name only costs enough to pay the miner fees and dust fee.
* **Make sure you have no unconfirmed transactions.**  A lot of miners won't accept transactions that have unconfirmed unspent outputs.  Try waiting about an hour and try again.
* If all else fails, **try configuring Blockstore to use a different UTXO provider.**  Sometimes, a UTXO provider won't see your unspent outputs for some time.

## The JSON did not get replicated

If you do get back a `transaction_hash`, then it means that the update went through.  However, `blockstore-cli` can still fail to replicate your JSON, which means that no one will be able to see your profile data.  You will receive an `error` message if this is the case.

The solution is to keep trying to replicate your JSON, but without issuing a new transaction each time.  To do so, simply include the `transaction_hash` in the command.  For example:

```
$ blockstore-cli update swiftonsecurity.id "$(cat ~/swiftonsecurity.json)" 5JZAZzZo5JvCEc4x9pkNAdkLf468H4KVMMhrwcv6WKFJ9x3ZC7m 269874f5a3847e0e869c982b5edfcb3a77b26f04dcfcfc0bdf1c75cf8fbacf35
```

This command will replicate the JSON without sending another transaction.

# The Update was not Accepted by Blockstore

An update transaction must be accepted into the blockchain within a reasonable amount of time of being generated.  Otherwise, Blockstore will reject it because it is too out-of-date.  Today, this is on the order of four hours--the transaction must be accepted within the next 24 Bitcoin blocks.  In the unlikely event that your update gets incorporated into the main blockchain fork after more than 24 blocks have been added since you sent it, then you will need to re-issue the transaction.