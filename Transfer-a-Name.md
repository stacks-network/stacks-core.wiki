This page shows how to transfer a name to a new owner.  You will need to have installed the [blockstore-client](https://github.com/blockstack/blockstore) package, and will need access to a full Blockstore node.

**WARNING:** Transferring a name cannot be undone.  Once transferred, only the new owner will be able to transfer it.

# Requirements

To transfer a name to a new owner, you will need:

* your private key
* the recipient's address

# Transferring

The command format to transfer a name is as follows:

```
$ blockstore-cli transfer <name.namespace> <recipient address> <keep data?> <privatekey>
```

You have the option to transfer your profile data to the new owner, as well as the name.  This is controlled by typing `True` or `False` into the `<keep data?>` field.  If you are unsure, you should pass `False`.  This is because it is **not** recommended that you transfer your profile, since the new name owner could use it to impersonate you.

When the command runs successfully, it will return a JSON object with at least the following fields given:

```
{
   "transaction_hash": <the transaction ID on the blockchain that contains this transfer>
   "data": <the OP_RETURN data>
}
```

On error, an `error` field will be present, and it will contain a descriptive error message.

**Example**

Suppose the owner of `swiftonsecurity.id` wanted to transfer her name (but **not** her profile data) to the address `1NMkY7MThPGWgrHZWfp6uwP5PqyfF8i86R`.  Suppose that her private key is `5JZAZzZo5JvCEc4x9pkNAdkLf468H4KVMMhrwcv6WKFJ9x3ZC7m`.  Then, to do so, she would run:

```
$ blockstore-cli transfer swiftonsecurity.id 1NMkY7MThPGWgrHZWfp6uwP5PqyfF8i86R False 5JZAZzZo5JvCEc4x9pkNAdkLf468H4KVMMhrwcv6WKFJ9x3ZC7m
```

If the command succeeds, it might print something like this:

```
{
    "transaction_hash": "269874f5a3847e0e869c982b5edfcb3a77b26f04dcfcfc0bdf1c75cf8fbacf35", 
    "data": "69643e7e7727f568dd9d36d5c777c024da599473a94e23658c0ee8424b78034cc72ebbb7"
}
```

**Interpreting the OP_RETURN data**

If you look closely at `data`, you'll see that the first four bytes (`69643e7e`) decode to the ASCII string `id>~`.  This specifically indicates a `NAME_TRANSFER` operation (represented by `id>`), where the profile data was *not* preserved (represented by `~`).  Had the user passed `True`, then the first four bytes would be `69643e3d`, or `id>>` in ASCII (where the second `>`) indicates that the profile record should be preserved

# Troubleshooting

The only way this command can fail is if there was a blockchain-level problem.  If the transaction did not go through to the underlying blockchain, follow the advice in the "Rejected Transactions" section of [[Commands don't Work]].

## Name was sent to the wrong address

Unfortunately, there is nothing to do but wait for the name to expire.  The fact that Blockstore prevents other users from taking your name by force also means that it prevents everyone except for the private key owner from issuing transfers.  **You should be absolutely certain that you have the right recipient address**.

## My name was transferred, but I did not do it.

This usually means someone has stolen your private key.  You will need to reset the name's owner, but you will be locked out of the name for several days.  See the [[Resetting a Name]] guide.