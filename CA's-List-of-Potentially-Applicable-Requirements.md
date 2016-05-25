_Page is an extract from a set of comments embedded in multiple use cases. It is factored out and migrated here to facilitate re-use. It could be considered a set of detailed solution considerations for potential use case/user stories.  It is instructive to compare this page to the solution section of the [template used for proposing improvements to the Hyperledger project itself](https://github.com/hyperledger/hyperledger/wiki/Proposal-Template-for-a-Hyperledger-Improvement-Project-(HIP)) {JCMS} Extract begins here:_

> [COMMENT: This version is probably only 40% of the potential requirements that we need to cover. Mostly here are cryptographic security and privacy requirements, and it is missing a number of fintech, legal and policy requirements. {CA}]

> It is useful to specify requirements that should be considered but may not be apparent through the user story and usage examples.  This information will help the developers be aware of any additional known constraints that need to be met for adoption of the newly implemented features/functionality.  Precise specifications of the requirements make a developer's job much easier, so when in doubt, consult a technical expert.
 
> Use this section to define the functions that must be available or any specific technical requirements that exist in order to successfully support your use case. If there are requirements that are external to this group, note them as such.
Please always add a comprehensible description to ensure that people understand your need.  If technical requirements go beyond the scope of a user story (i.e. cryptographic signatures with very unique requirements), feel free to add references or supplemental technical material.

> Explain why these requirements are needed for your user story

````
* General Requirements
* Correctness Requirements
* Privacy Requirements
* Hardware Requirements
* Others Use Cases with Similar Requirements
````

* General Requirements:

 * Blockchain Specifics - Amount/type of block chains needed, or interaction with legacy block chains.

 * Federation Size - Number of parties involved in a single blockchain federation. [COMMENT: Is this a requirement about the number/ratio of independent validating/non-validating peers? {OVD}]

 * Legal Association — legal and structural requirements of federation members, and how the join/leave a federation (for instance entrance bonds or exit costs may be required to avoid sybil attacks).

 * Transaction Group Size - Number of parties involved in a blockchain transaction.

 * Connectivity / transaction frequency (bandwidth / latency). [COMMENT: Is this a requirement for validating, non-validating peers and clients? {OVD}]

 * Transaction ordering - UTXO / transaction stream. [COMMENT: Is this a requirement about the strict and best effort ordering of transactions? This could end-up with requirements on time synchronization for the validating/non-validating peers. {OVD}]
 
 * Public / Private blockchain access [COMMENT: This is connected to "Privacy requirements -> Blockchain publication (public, only auditors, blinded, private)" {OVD}]

 * On-chain and/or off-chain data 

 * Expected lifetime of the blockchain [COMMENT: related also to audit requirements {OVD}]
 
 * Storage and back-up of the blockchain [COMMENT: related to the Public vs Private blockchain {OVD}]

 * Transaction aggregation (Information retrieval including export of aggregated transactinos) requirements from the blockchain 

* Correctness Requirements: 

  * Dispute resolution (internal to federation, say by vote or penalty, or external, say by association, mediation, arbitration or law).

  * Bad Actor / Sybil Attack Resistance level? Mitigation approaches? Policy embodied in code or by contract law?

  * Audit requirements - (for instance, with HD keys you need the private deterministic chain code in order to successfully audit a public key account). Audit: mechanisms to allow continuous / per-request verification of the content by external or trusted third-party? [COMMENT: Is it the main purpose the third party to perform audit on the correctness? {OVD}]

  * Consensus protocol: Proof of Work, Proof of Stake, Open Federation, provable BCP, PBFT, Stellar Consensus, RAFT/PAXOS.[COMMENT: these are not requirements, requirement should focus on "what" not "how" {FL}]

  * Proof of Publication/Existence Timestamps: (how precise? to multiple blockchains?). [COMMENT:  This could end-up with requirements on time synchronization for the validating/non-validating peers. {OVD}]

  * Timing requirements for transactions to become irreversible or to be included in the ledger. This could have both time and probability of irreversibility constraints.

* Privacy requirements:

  * Consensus Makers - permission-less, censorship resistant, permissioned, open federation, closed federation.[COMMENT: To my understanding HPL will focus on Permissioned blockchain first, and potentially support Permissionless later. So there should be two separate requirements on Consensus maker - 1) requirements for "Permissioned" blockchain, 2) requirements for "Permissionless" blockchain {FL}]

  * Delegation - Do participants need to delegate permissions/secrets, and if so, how?

  * Identification - Permissioned to Pseudo-anonymous, non-correctable (selective disclosure?), groups.

  * Signatures: simple signatures, single signature multiple authentication, multi-signatures, threshold signatures, smart signatures (signatures with various functional signing properties ranging from basic to extremely complex), accountability (know who voted, or to not know who voted for a threshold).

  * Revocation or Short-term authentication?

  * Separate signature vs. encryption keys?

  * Wallet requirements? Hardware only, etc.

  * Hierarchical Deterministic Keys?

  * Blockchain publication (public, only auditors, blinded, private).

  * Separate signatures and transactions?

  * Privacy domains (aka who needs to see or not see signatures, contracts, transactions, consensus).

  * Biometric Privacy - Are there extra security requirements for particularly sensitive information?

  * Level of cryptographic computation (from low to high) to support the above correctness and privacy requirements: basic cca encryption, blinded, multi-party computation, homomorphic encryption/signatures, functional encryption/signatures with desired level of functionality and other properties.

  * Level of general "smart contract" computation requirements to support the above correctness and privacy requirements: none, signature verification only, smart signatures (and/or), bitcoin script level, intermediary level, Turing complete language.

* Hardware Requirements

  * Biometric Authentication
  
  * Embedded Execution / Trusted Hardware? Ring 0, 1, 2?

* Others Use Cases with Similar Requirements