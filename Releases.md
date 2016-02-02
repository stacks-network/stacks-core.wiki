We follow the [git flow model](https://github.com/nvie/gitflow)
for managing development. This means that the [develop branch](https://github.com/blockstack/blockstore/tree/develop)
has the most recent version under development and master has the last stable release.

**Release Number Conventions:**

The first production-ready stable release of blockstore will be 0.1.0. We can increase numbers beyond 9 as well  e.g., 0.0.12 is a valid release number.

**Stability Tests:**

Any new release **must** satisfy the following stability tests:

- [ ] Boot from blockstore's genesis block and match the consensus_hash of the current release for the latest block.
- [ ] Pass all unit tests on new virtual environments.
- [ ] Ensure the consensus hashes from the new version's unit test outputs match all consensus hashes from the old version's outputs.
- [ ] Successfully builds the .deb package, released on packages.blockstack.org

