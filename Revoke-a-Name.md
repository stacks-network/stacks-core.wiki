This page shows how to revoke a name.  You'll need to have installed the [blockstore-client](https://github.com/blockstack/blockstore) package, and will need access to a full Blockstore node.

**WARNING**:  This cannot be undone.
**WARNING**:  After the name expires, someone else will be able to claim it.  It is also possible that they can impersonate you with it, by using an old copy of your public profile.  Be sure to tell all relevant parties when you do this, so they will not be fooled.

# When should you Revoke?

**You should only revoke a name if you believe your private key is compromised.**  In this case, you are racing an attacker to use your stolen key to transfer the name away from you.  If you know your key was stolen, you must revoke *as soon as possible.*

# Revoking

The command to revoke a name is formatted as follows:

```
$ blockstore-cli revoke <name.namespace> <privatekey>
```

On successful execution, the command will print out a JSON object with at least the following fields present:

```
{
   "transaction_hash": <the transaction ID on the blockchain that contains this update>
   "data": <the OP_RETURN data>
}
```

On error, it will print out a JSON object with an `error` field, as well as any relevant diagnostic information.

**Example**

Supposed the owner of `swiftonsecurity.id` wanted to revoke her name.  Suppose her private key was `5JZAZzZo5JvCEc4x9pkNAdkLf468H4KVMMhrwcv6WKFJ9x3ZC7m`.  To revoke, she would run:

```
$ blockstore-cli revoke swiftonsecurity.id 5JZAZzZo5JvCEc4x9pkNAdkLf468H4KVMMhrwcv6WKFJ9x3ZC7m
```

If successful, the command would print out something like this:

```
{
    "transaction_hash": "73519e6bc850c8a6403a171a70e5c47003a307a824858d4247c8387bb5ad5853", 
    "data": "69642173776966746f6e73656375726974792e6964"
}
```

**Interpreting the OP_RETURN data**

The bytes in the `data` field decode to `id!swiftonsecurity.id`.  The `id!` indicates that this is a Blockstore "revoke" operation.

# Troubleshooting

This command can fail if the transaction was rejected, or if Blockstore did not accept the data.  In either case, follow the guide in [[Commands don't Work]].