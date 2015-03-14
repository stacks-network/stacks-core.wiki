### Blockchain

Cryptocurrency developers highly value the ability to build on the strongest and best-supported blockchains, and because of this we decided to take a crack at releasing an experimental key-value store on Bitcoin.

There are many different ways of storing data using a blockchain e.g.,  alt-coins (Namecoin, Datacoin), sidechains, and protocols like Counterparty that build embedded chains of consensus on top of the Bitcoin blockchain (let’s call them topchains). The security and reliability of the key-value store directly depends on the reliability and security of the underlying blockchain. Sidechains and topchains have the ability to utilize Bitcoin Core. Building on top of the most secure blockchain is important and currently that happens to be the Bitcoin blockchain.

### Virtual Blockchain

We introduce the notion of a virtual blockchain, as operations defined by a higher-layer protocol that are broadcasted in Bitcoin transactions. If you throw away all other data (blocks that have no operations for the higher-layer protocol) and extract the operations, they form a logical chain in a linear fashion just like the underlying blockchain (see figure above). From this, nodes read the sequence and interpret them with a set of defined rules. From this, each node. The blockstore protocol is implemented as a virtual blockchain on top of Bitcoin.  

Data is simply stored in the blockchain in a defined sequence, and nodes read the blockchain and interpret the sequence of events with a set of defined rules. From this, they build a view of the system that should be in sync.

### Data Storage

Storing large amounts of data in the blockchain can lead to blockchain bloat, so we decided to use a DHT for data storage while storing only hashes of the data in the blockchain, yielding virtually unlimited storage. The DHT is seamlessly integrated with blockstored.

#### Data storage comparison

|Method|Bytes|
|---|---|
|nulldata in OP_RETURN output|40|
|nulldata in multi-sig output|66|
|namecoin operation|520|
|hash in nulldata, full data in DHT|unlimited|

### Registration Fees

Miners provide critical infrastructure for the Bitcoin eco-system and it is beneficial to the security of the blockchain when services built on top of Bitcoin contribute to mining incentives. Therefore, we decided to pay registration fees to miners in Bitcoins instead of employing other methods like burning money or requiring usage of an altcoin/colored coin.

### End-to-end Design Principle

The [end-to-end design principle](http://en.wikipedia.org/wiki/End-to-end_principle) of keeping the core of the network simple proved to be very successful for the Internet, and we believe this is a good decision for blockchain applications as well. Thus, we use the blockchain for a few basic operations and keeping most of the intelligence client-side.

### Distributed Hash Table

The research literature in Distributed Hash Tables (DHTs) is extremeley rich and there are a number of excellent choices available for DHTs. Some of the more popular DHTs include [Chord](http://en.wikipedia.org/wiki/Chord_%28peer-to-peer%29), [Kademlia](http://en.wikipedia.org/wiki/Kademlia), [Pastry](http://en.wikipedia.org/wiki/Pastry_(DHT)) etc. We decided to use Kademlia because of a) relative simplicity of the XOR based routing algorithm and the respective analysis, b) accelerated lookups and c) availability of implementations that can be easily integrated with blockstored.

### Design overview

+ validated sequence of operations + rules to interpret them = global consensus / agreed upon view of the system
+ 
register names by being the first to include the name in a “registration” operation
+ to prevent people from stealing your name, first secretly “preorder” the name, but include a hash of the name in the blockchain
+ to associate data with the name, issue an “update” operation by including a hash of the data and storing the data itself in the DHT
+ to lookup the data associated with a name, issue a request to an blockstored node, which will lookup the name’s entry in the nameset, find the hash associated with the name, then go into the DHT with the hash and get the data associated with it
+ there are many, many possible namespaces
+ each namespace can have a custom pricing scheme
