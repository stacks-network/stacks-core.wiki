Because blockstack is a wide-area distributed system, there can be many sources of problems.  The common ones are documented here.  If you are encountering a problem with blockstack that is not listed here, please join our [Slack](https://blockstack.slack.com) and let us know, or email us directly.

# Network-level Errors

Network-level errors are usually transient, and should not affect the correctness of the system beyond preventing blockstack from learning the latest name updates.

## Symptoms and Diagnosis

* **Symptom:** You see error messages in the log in the form of `gaierror: <something something something>`
  * **Diagnosis:** There is probably something wrong with your network.  Make sure you can use DNS, and make sure you have network connectivity.  Use `ping` and `dig` to see that you can resolve hostnames and reach hosts.
* **Symptom:** You see error messages in the log in the form of `SSLError: <something something something>`
  * **Diagnosis:** Your network is working, but blockstack is having trouble communicating with the `bitcoind` node.  If you have `bitcoin-cli` installed, try using it to ping the node.  If you are using Onename's bitcoind fleet, the exact command is:
  ```
  $ bitcoin-cli -rpcconnect=btcd.onename.com -rpcusername=openname -rpcpassword=opennamesystem -rpcssl ping
  ```

# Database errors

* **Symptom:** You see different consensus hashes and even different names than your peers.
  * **Diagnosis:** It is possible that you are on a fork of the blockchain.  First, compare your `~/.blockstack/blockstack.snapshots` file to that of someone you trust.  Do they match up until a particular block number (beyond 373601), and then diverge?  If so, then this means one of two things:
      * If you recently upgraded your blockstack, you might still have an old one running.  If so, then the old one could have overwritten the `blockstack.db` and `blockstack.snapshots` files with its own copies, which may not store the same information as you expect
      * The blockchain itself forked, and both you and your friend were on separate forks.  If this is the case, then please see the [[Blockchain Fork Recovery]] page for how to proceed.

# Python-level errors

The Python runtime environment is extremely well-tested, but some of us have encountered problems with it in the past.

* **Symptom:** blockstack causes a segmentation fault, and you see some instances of `error: [Errno 32] Broken pipe` that follow.
  * **Diagnosis:** This is probably a bug in Python's `multiprocess` module or some library on which it depends.  The best advice we can give is to make sure you are running the latest version of Python 2 branch, and your OS is up-to-date.  The only solution here is to run `blockstackd stop` to clean up, and then restart blockstack.
* **Symptom:** blockstack throws an exception that is not described in this document
  * **Diagnosis:** There's a bug in blockstack.  Please post a copy of the exception [here](https://github.com/blockstack/blockstack/issues), so we can get back to you and fix it.


