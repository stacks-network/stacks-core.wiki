### Blockchain

Cryptocurrency developers highly value the ability to build on the strongest and best-supported blockchains, and because of this we decided to take a crack at releasing an experimental key-value store on Bitcoin.

There are many different ways of storing data using a blockchain e.g.,  alt-coins (Namecoin, Datacoin), sidechains, and protocols like Counterparty that build embedded chains of consensus on top of the Bitcoin blockchain (let’s call them topchains). The security and reliability of the key-value store directly depends on the reliability and security of the underlying blockchain. Sidechains and topchains have the ability to utilize Bitcoin Core. Building on top of the most secure blockchain is important and currently that happens to be the Bitcoin blockchain.

### Virtual Blockchain

We introduce the notion of a virtual blockchain as operations defined by a higher-layer protocol that are stored in transactions in a standard blockchain. If you throw away all other data (transactions that have no operations for the higher-layer protocol) and extract the operations, they form a logical chain in a linear fashion just like the underlying blockchain. From this, nodes read the sequence and interpret them with a set of defined rules, building a view of the system that should be in sync.

### Data Storage

Storing large amounts of data in the blockchain can lead to blockchain bloat, so we decided to use a DHT for data storage while storing only hashes of the data in the blockchain, yielding virtually unlimited storage. The DHT is seamlessly integrated with blockstored.

To associate data with the name, one issues an "update" operation by including a hash of the data and storing the data itself in the DHT.

#### Data storage comparison

|Method|Bytes|
|---|---|
|nulldata in OP_RETURN output|40|
|nulldata in multi-sig output|66|
|namecoin operation|520|
|hash in nulldata, full data in DHT|unlimited|

### Cryptographic Commitment Scheme

One can register names by being the first to include the name in a "registration" operation.

However, if this "registration" operation was the first and only operation required to register a name, then an attacker could the operation as it is being broadcasted and disseminated, then copy the registration and race the registrant to being included in a block.

In order to prevent this form of name stealing, we incorporate a form of a cryptographic commitment scheme.

To register a name, two operations are required. The first is a secret "preorder" of the name, which includes a hash of data about the registration, including the name to be registered and the public key identity (scriptPubKey) of the registrant. Everyone else on the network knows that someone preordered a name, but they do not know what name was preordered or who intends to register it.

Then, once the secret "preorder" operation has been accepted by the network and included in a block, the registrant issues a name "registration" operation and reveals the name that was previously preordered. The nodes on the network check to make sure that the registrant previously preordered the name by computing the hash of the name and the public key identity and seeing if that hash was previously included as a preorder. If it was, the name is awarded to the registrant.

### Name Lookups

To lookup the data associated with a name, issue a request to an blockstored node, which will lookup the name’s entry in the nameset, find the hash associated with the name, then go into the DHT with the hash and get the data associated with it

### Many Namespaces

There are many, many possible namespaces and each namespace has it's own custom pricing scheme for name registrations.

### Registration Fees

Miners provide critical infrastructure for the Bitcoin eco-system, and the more incentives are provided to miners, the more incentive there is to mine, the more distributed mining power is, and the more secure the blockchain is.

With name registrations, registration fees must be paid in order to provide checks against spam registrations and name squatting. These fees can be paid in one of several ways:

1. the destruction of bitcoins (also known as "burning")
1. the destruction of a colored coin
1. the release of higher-than-normal mining fees to miners

We went with the last choice because it contributes to mining incentives and allows users to pay for names in bitcoins, rather than having to acquire and use a colored coin.

### End-to-end Design Principle

The [end-to-end design principle](http://en.wikipedia.org/wiki/End-to-end_principle) of keeping the core of the network simple proved to be very successful for the Internet, and we believe this is a good decision for blockchain applications as well. Thus, we use the blockchain for a few basic operations and keeping most of the intelligence client-side.

### Distributed Hash Table

The research literature in Distributed Hash Tables (DHTs) is extremeley rich and there are a number of excellent choices available for DHTs. Some of the more popular DHTs include [Chord](http://en.wikipedia.org/wiki/Chord_%28peer-to-peer%29), [Kademlia](http://en.wikipedia.org/wiki/Kademlia), [Pastry](http://en.wikipedia.org/wiki/Pastry_(DHT)) etc. We decided to use Kademlia because of a) relative simplicity of the XOR based routing algorithm and the respective analysis, b) accelerated lookups and c) availability of implementations that can be easily integrated with blockstored.