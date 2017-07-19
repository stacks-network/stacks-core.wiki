# Gaia: A Global Storage System for Blockstack Applications

Contact: Jude Nelson (@jcnelson)

## Purpose 

Gaia gives Blockstack applications persistent state, without requiring the developer to host any data.  Instead, the user connects their preferred storage providers to their profile, and Gaia's JS API allows the application code to read and write user-specific state to the user's storage provider via their Blockstack Core node.

## Scope

This document describes the requirements for Gaia.  The main concerns are:

* **Multi-user storage**:  Alice should be able to read files written by Bob in a shared application, and vice versa.

* **Partial disclosure**:  Bob should be able to encrypt files to Alice, so that only Alice can read them.

* **App anonymity**:  To an outside observer, it should not be obvious that Alice and Bob are using a specific application.

Outside of the scope:

* **Network-level anonymity**:  We are not interested in preventing an attacker from inferring which applications and data Alice and Bob read and write by watching network flows.  Use Tor or I2C for that.

## Stakeholder identification

### Users

### Developers

* Targeting primarily JS developers for the moment.

## Product Requirements

### Functional Requirements

* Per-key sequential consistency with single writer.
* If at least one data replica is fresh, then reads succeed.
* Replication strategy based on durability and availability.

Partial failures:
* A write succeeds if **all** replicas are updated.
* A read succeeds if **at least one** replica is updated.
* Writes are idempotent until they succeed.

For example, if Alice replicates data to both S3 and Dropbox (on `mkdir` or `putFile`), and the replication to Dropbox fails, then her write fails.  She may retry the write until it succeeds.

In the mean time, if Bob can access S3, then Bob sees the effects of Alice's write (a new directory; a new or updated file).

### Usability Requirements

* `Promise`-oriented programming model, instead of e.g. an `errno`-oriented programming model.  Sample code snippit:
```
  function getLoginCount() {
    return new Promise((resolve, reject) => {
      blockstack.getFile('settings.json').then((data) => {
        if (data === null) { data = "{}" }
        var settings = JSON.parse(data)
        settings.count = settings.count + 1
        blockstack.putFile('settings.json', settings).then((success) => {
          resolve(settings.count)
        }).catch((error) => {
          reject('Failed to update "settings.json"')
        })
      }).catch((error) => {
        reject('Failed to get "settings.json"')
      })
    })
  }
```

In addition, 3rd party Javascript libraries sometimes expect to request raw data from URLs.  `getFile()` in particular ought to be interchangeable with an `HTTP GET` request that includes the file an application names.  To facilitate this, we'll have a `getFileURL()` method that will translate the arguments to `getFile()` into the URL that will be sent.

**An open problem here is mixed content.**

### Technical Requirements
**Open question: key/value store or hierarchical object store?  I'm in favor of the former, since the implementation is simpler and failure modes are easier to reason about.**

The API resembles a hierarchical object store (filesystem-like).

* `getFile(path, opts=null)`:  Loads the file pointed to by `path`.
* `putFile(path, opts=null)`:  Stores the file to `path`.
* `deleteFile(path, opts=null)`:  Deletes the file at `path`.
* `mkdir(path, opts=null)`:  Makes a directory at `path`.
* `listdir(path, opts=null)`:  Lists the contents of a directory at `path`.
* `rmdir(path, opts=null)`:  Removes the directory at `path`.
* `stat(path, opts=null)`:  Gets metadata about the file or directory at `path`.

`opts` is a catch-all for options pertaining to the request.  Supported values will include:

* `.blockchain_id`: the blockchain ID that owns the datastore.  For example, `getFile("/foo/bar", {"blockchain_id": "judecn.id"}` gets the file `/foo/bar` owned by `judecn.id` for this app.
* `.readers`:  The list of blockchain IDs that will be allowed to read the file or directory (pertains to `mkdir()` and `putFile()`).  The file or directory will be encrypted such that only the readers can decrypt it.

#### Datastore Resolution

Blockchain IDs are linked to a new data structure called a [token file](https://github.com/blockstack/blockstack-browser/blob/master/docs/key-delegation.md).  This file encapsulates the profile and the list of app-specific keys.

The resolution process is `blockchain_id -> zonefile -> token_file -> app_keys`.

The authentication process is `blockchain_id -> pubkey_hash -> zonefile -> delegation_file (auth'ed with pubkey_hash) -> token_file (auth'ed with signing key in delegation file) -> app_keys (auth'ed with device-specific delegated key)`.

The keys used to sign app-specific data are described [here](https://github.com/blockstack/blockstack-browser/issues/330).

Once Alice has the public keys for Bob's devices for the specific application, she can read his files.

### Support Requirements

* Need a generic explorer tool 
* Need a `fsck`-like tool to repair corruption.
* Need a `tune2fs`-like tool to migrate from legacy Gaia data storage formats to modern ones.

### Interaction Requirements

* Drivers, drivers, drivers!
    * [Skeleton driver](https://github.com/blockstack/blockstack-core/blob/rc-0.14.2/blockstack_client/backend/drivers/_skel.py)
    * [Request for drivers](https://github.com/blockstack/blockstack-core/issues/430)

* Storage classification
    * `read_private`: storage system will limit reads to the account holder (e.g. Sia, Storj)
    * `write_private`: storage system will limit writes to the account holder (e.g. private S3 bucket)
    * `read_public`: storage system allows anyone to read from account holder's data space (e.g. public Dropbox)
    * `write_public`: storage system allows anyone to write to the account holder's data space
    * `read_local`: storage system serves data to offline readers
    * `write_local`: storage system stores data to locally-available locations.

## Milestones

* Javascript interface implementation
* Single-reader/single-writer implementation
* Single-reader/single-writer with performance optimizations
* Key delegation file specification, implementation, and resolution
* Multi-reader/single-writer implementation
* Multi-reader/single-writer implementation across multiple per-user devices
* Multi-reader/single-write implementation across multiple per-user devices with performance optimizations (caching, etc.)
* Mingle-reader/single-writer implementation across multiple per-user devices with data encryption and performance optimizations
* Multi-player/single-writer implementation across multiple per-user devices with data encryption, performance optimizations, and data hiding

## Evaluation

* Reads must be "fast" (comparable to loading data from a back-end server)
* Writes must be "fast-ish" (possibly slower than uploading data, but not by more than 2-3x).
