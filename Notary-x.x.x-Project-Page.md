### Schedule

***
* 07/21/2015 - Code Freeze
* 08/04/2015 - Release

### Release Goals

***

#### Ship Notary Server "Alpha"
  * [X] Release an “alpha” of a local key management tool that can sign and verify binary content.

#### Accommodate signing and verification in the Docker 1.8 client
The scope of these changes will be limited to the docker push and docker pull commands as these represent publishing and acquiring data to and from the public internet where the highest probability of tampering exists. This involves:
  * Updates to the CLI client to interact with Notary Server.
  * Updates to the CLI to interact with the local key management tool.
  * Updates to the interactions between the CLI and daemon to make use of, and provide, the information necessary to Trust.
  * Minor updates to the engine to make use of the known content size the Trust system will provide (N.B. the engine is already capable of pull by digest, the Trust system will make this the default way of acquiring content).

#### Ship Notary Server "Production"
  * [ ] Ship and deploy production ready versions of Notary Server and Rufus

### Low Level Breakdown
***

### FINAL TODOs FOR RELEASE:

- [ ] Add key persistence with encryption to notary-signer.
- [ ] Add upload validation to notary server (confirm TUF data is structurally correct and signed correctly).
- [ ] Documentation (gotuf, notary-{server,signer,client}).
- [ ] Sign all official repositories

#### [gotuf](https://github.com/endophage/gotuf)
- [X] CRITICAL: Re-enable expiry check in signature verification. It was disabled to test against the PyPI sample.
- [X] rewrite repo.go 
- [X] make verifiers configurable for multiple algorithms
- [X] ~~switch out to a better sql database and remove most of the transactions~~ Users will sign targets. No need for SQL backend any more.
- [X] ~~fix up dbstore to be more dynamic~~
- [X] ~~integrate the idea of a caching location for the JSON files separate from the storage location of the unsigned targets~~ No longer required. The server will not deal in unsigned targets metadata.
- [X] BONUS: add targets delegations, currently not supported
	
#### [Notary Server](https://github.com/docker/notary)
- [X] finish up the restart stuff to clean up old connections, possibly just integrate something pre-built
- [X] garant token authentication
- [X] integration with rewritten TUF code
- [X] finish and productionize "trustmanager" (key management client library/binary)
- [X] requires timestamping 
	
#### [Notary Client](https://github.com/docker/notary)
- [X] client work (support export, etc)

#### [Notary Library](https://github.com/docker/notary/)
- [X] test Publish
- [X] add support for key export
- [X] create keymanagement abstraction around keys (NotaryKeyManager)
- [X] Add support for targets key encryption
- [X] review and document keychain validation process

#### [Notary Signer](https://github.com/docker/rufus)
- [X] get rid of "TODOALGORITHM"
- [X] sort out Diogo's "XXX Remove this before shipping" item(s)
- [X] update key ID generation to match TUF methodology.
- [ ] add persistence with encrypted storage of software private keys
- [X] move into notary repo
- [X] refactor cryptoservice to deduplicate with rufus
- [X] make rufus use data.KeyAlgorithms
	
#### [docker](https://github.com/docker/docker) (PRs are in)
- [X] Integration of TUF client
- [X] Integration of trustmanager
- [ ] ~~Updates to client <-> daemon communication to use/support TUF verification and signing~~
- [X] Updates to push and pull commands to do signing and verification of TUF data

#### Cross Repo
- [X] unify data types (especially keys) between rufus, vetinari, and go-tuf
- [ ] documentation!
- [X] unify how we log
- [X] unify how we configure - Viper
- [X] ensure all integration points use interfaces to support future flexibility and dependency injection
	
#### New Code
- [X] custom cert validation tools for QDN scheme? (Diogo)
- [X] engine refactor to isolate distribution code (Derek completing for 1.8)
- [X] ~~image signing~~ Users will sign TUF targets. Functionally replaces image signing.		

#### Acceptance Criteria
- [X] >80% test coverage

### Sprint Goals

***
#### Sprint 19 
_(29 Jun 2015 - 10 Jul 2015)_

**Goal: the implementation is fully testable with pending merges:**
  * docker UX is PR-ed
  * docker cli integration of notary library is PR-ed

#### Sprint 20 
_(13 Jul 2015 - 24 Jul 2015)_

### Tracking

***
