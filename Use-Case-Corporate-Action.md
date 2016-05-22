> Instructions are in blockquotes like this.

# Use Case Title

## Section 1 - Intro

### Overview of the Business Problem or Opportunity

> Company A announces its intention to raise 2 Billion USD by way of rights issue. Because this is a voluntary action, Company A needs to ensure that complete details of the offer are sent to shareholders in real time, regardless of how many intermediaries are involved in the process (such as receiving/paying agents, CSD, ICSD, local/global custodian banks, asset management firms, etc). Once a shareholder has made a decision, that decision will also be processed and settled (including the new issuance of shares) in real time. If a shareholder sold its rights to a third party, the securities depository must be able to record the new shares under the name of their new rightful owner.

### Current Solution


### Why Distributed Ledger technology?

> 

### User Stories

**Straight through communication with asset owners** – ability to allow authorized parties to connect with asset owners without going through third parties.

_User Story_: E-Fun Inc, a hypothetical gaming company use blockchain to manage its common stock, should be allowed to connect with its investors without going through intermediaries. However, method used to connect with investors must be kept confidential from unauthorized entities monitoring blockchain data and traffics.

**Selective Dissemination of Information** – ability to alert asset owners of corporate action events, and provide them necessary information and mechanism for them to perform follow up action.

_User Story_: In an annual general meeting, E-Fun Inc’s board of directors come up with a list of proposals that would require voting approval from its shareholders. E-Fun can use blockchain to pass the voting method and related information to its shareholders.

**Ability to transact actions** － Be able to transact actions made by asset owners back to asset issuer promptly and securely.

_User Story_: Alice decided to vote “Yes” on all proposals made by E-Fun’s board, and her vote shall be sent back to E-Fun’s board through blockchain in near real time without the involvement of third party intermediaries.

**Confidentiality of actions** – Asset owners shall be able to take actions without fearing their identity being exposed, or fear coercion or retribution based on their actions.

_User Story_: Alice shall be able to vote anonymously in a proxy voting setting, so that she can vote based on the merit of the proposals without influence and pressure from management to her decision (e.g. confidential voting). 

### Opportunity/Justification

> 

***

## Section 2 - States and Transactions

> In this section, please describe at a high level what data would be stored on a blockchain (state), how that data would be changed (transactions), and who would be submitting those transactions. Once we have this, we can progress to the next section where we focus in more detail on the requirements of the blockchain technology to support this. 

***

## Section 3 - Requirements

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


### External References

> Please use this section to add references for standards or well-defined mechanisms.   In particular, if any of your requirements specifically call for the implementation of a standard or protocol or other well-defined mechanism, use this section to list them. 

> Additionally, if your use case needs non-standard consensus mechanisms or cryptographic tools, please include technical material here, or references to technical material (i.e. a link to an eprint paper with security proofs).  Remember, the burden of proof for security or consensus of non-standard mechanisms will be placed upon the proposer rather than the evaluator of the proposal, so be verbose here if necessary.

### Glossary/Appendices

> It is highly suggested that you define any terms,
abbreviations that are not   commonly used in order to ensure
that your user story is understood properly.

> Provide a list of acronyms, their expansions, and what they actually mean in
general language here. Define any terms that are specific to your problem
domain. If there are devices, appliances, or software stacks that you expect to
interact with Hyperledger, list them here.


***
Acknowledgement: This is very loosely based on the OpenStack [use case template](https://github.com/openstack/openstack-user-stories/blob/master/user-story-template.rst)


