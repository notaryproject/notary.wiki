### Schedule

***
* 07/21/2015 - Code Freeze
* 08/04/2015 - Release

### Release Goals

***

#### Ship Notary Server "Alpha"
  * [X] Release an “alpha” of a local key management tool that can sign and verify binary content.

#### Update the docker client to accommodate signing and verification. 
The scope of these changes, for the 1.8 Core Release, will be limited to the docker push and docker pull commands as these represent publishing and acquiring data to and from the public internet where the highest probability of tampering exists. This involves:
  * [ ] Updates to the CLI client to interact with Notary Server.
  * [ ] Updates to the CLI to interact with the local key management tool.
  * [ ] Updates to the interactions between the CLI and daemon to make use of, and provide, the information necessary to Trust.
  * [ ] Minor updates to the engine to make use of the known content size the Trust system will provide (N.B. the engine is already capable of pull by digest, the Trust system will make this the default way of acquiring content).

#### Ship Notary Server Production
  * [ ] Ship and deploy production ready versions of Notary Server and Rufus

### Sprint Goals

***


### Tracking

***
