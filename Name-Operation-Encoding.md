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