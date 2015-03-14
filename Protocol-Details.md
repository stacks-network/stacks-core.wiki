#### Name operations

1. name preorder
1. name register
1. name update
1. name transfer
1. name renew

#### Consensus hashes

Consensus hashes (16 bytes) are to potentially be added to name preorders and/or name transfers.

The consensus hash must be a hash of a data string generated from a snapshot of the nameset at some point in the recent past (e.g. the last 12 blocks).

#### Name ownership

Each transaction operation has a "sender". If any pre-orders or name registrations occur as a result of a given transaction, the "sender" is also considered the "owner" of those pre-orders and/or name registrations.

In a transaction, the sender is established as the funder of the first non-OP_RETURN input.

In a name transfer, name ownership is transferred to the recipient of the first non-OP\_RETURN output, while name admin rights are given to the recipient of the second non-OP_RETURN output.

#### Operation fields

All name operations start with the magic bytes and an operation code.

|Operation|Fields|Max Size|
|---|---|---|
|preorder/reserve|preorder hash, consensus hash|39|
|register/claim/reveal|nameLen, name|20|
|update|nameLen, name, update hash|40|
|transfer|nameLen, name|20|
|renew|nameLen, name|20|

#### Field lengths

|Field|Bytes|
|---|---|
|magic bytes|2|
|nameop code|1|
|name hash|20|
|name length (nameLen)|1|
|name|up to 16|
|update hash|20|
|consensus hash (truncated)|16|

#### Constraints:

- 40 bytes available in OP_RETURN
- 1 byte = 256 values
- charspace of alphanumerics and a few special chars (-._+) = 40 values
- 1.5 name characters can fit in each byte