When building a name-value store on a blockchain, an extremely important design choice is which blockchain to use. To better understand the tradeoffs, we should first define the requirements. 

### Security  

The security of name ownership is tied to the security of the underlying blockchain. By security we mean:

1. **Hashing Power:** How much capital investment is required to gain 51% majority mining power. The harder it is to get to 51%, the more secure the blockchain.  This is not only to guarantee the absence of devastating double-spending and history-rewriting attacks, but also the absence of more mundane attacks like selective transaction or address censorship, or the imposition of unfair mining fees.

2. **Software Vulnerabilities:** Raw hashing power is not the only metric for the security of a blockchain. Software issues/bugs are also very important.  For example, a recent [Namecoin bug](https://bitcointalk.org/index.php?topic=310954) was discovered that allowed people to steal names from anyone. In general, the more actively developed a codebase and more security reviews done on a codebase, the lower the chances of critical software vulnerabilities. 

3. **Networking Attacks:** One of the less explored security issue with cryptocurrency blockchains is network attacks, such as DDoS attack on core discovery nodes and/or the entire network. In general, the larger the network (more peers) the more resilient the network is to such attacks.  Smaller networks are not only more vulnerable to network-level interference, but also are more sensitive to the effects of network-level churn (such as BGP instability).

If you measure security on these three metrics, the Bitcoin blockchain is currently by far the most secure blockchain. 

### Throughput 

When building a name-value store on a blockchain, the throughput of the system is directly dependent on the throughput of the underlying blockchain.  That is, the number of operations that can be performed per hour are limited by the number of transactions that can be sent/confirmed by the underlying blockchain per hour. 

### Reliability 

Similar to throughput is the notion of reliability. It's not only important to know approximately how many operations per hour can be performed by the system but it's very important to quantify how reliably can the system perform these operations.