# Use Case Asset Depository

## Section 1 - Intro

### Overview of the Business Problem or Opportunity

Assets such as financial securities represent real world assets and liabilities: they can be created, traded and destroyed. These assets are dematerialized as records in a depositary trusted by all stakeholders. The depositary manages the lifecycle of the assets and their ownership. This use case describes the basic functions of such depositary.

Transfer of fiat money in compensation for the transfer of assets lies outside of the distributed ledger's capability and is not covered by this use case. Whenever a transfer of ownership is approved by both parties to the trade it is assumed the seller has been compensated.

Payment of investor premiums such as dividends or coupons is handled differently for different asset classes and is covered by the use cases derived from this one. 

### Current Solution

* Clearing corporations such as DTCC and FICC for stocks and bonds traded on exchanges. 
They are intermediaries trusted and often owned by the parties involved in trading these assets.

* Investment banks for private issues traded over the counter. 
Trusted intermediary that helped issue the asset also manages its lifecycle.

Currently assets are tracked in many ledgers that need to constantly reconcile with each other. A stock trade is reflected in the ledgers of the investor, his broker, the exchange and the depositary. Often all of these parties need to produce reports of their trading for the regulators, multiplying the effort. 

An opportunity exists to:

* Replace the intermediaries by other mechanisms that provide trust to the parties issuing and trading the assets.
* Replace multiple ledgers by one decentralized ledger where one real world security contract is represented by one record. 
* Provide transparency to the asset ledger at the same time protecting interests of the investors. Public properties of assets will be easily accessible while private properties such as its owner and history will be visible only to the parties permitted, such as the issuer, previous and current owner, the regulator.

### Why Distributed Ledger technology?

* Trust between parties can be provided by a distributed ledger. 
* All stakeholders will have access to the ledger with different masks to the properties of the asset. 
* Access to the ledger is permissioned and provided to the issuers, investors and regulators. 


### User Stories

#### Actors

* Issuer: an entity creating and destroying assets on the ledger
* Investor: an owner of the asset other than the issuer
* Auditor: has read only access to scrutinize trading and ownership of assets
* Exchange: connects Investors who want to trade assets and hides their identities
* Public: has read only access to the basic properties of assets
* Administrator: permissions role based access to the ledger

#### Stories

Payment of premium to the investor as well as trading of the assets happen outside of this use case.

##### Asset is created

Issuer creates a records on the ledger representing assets. Common properties of the assets are grouped into another record.

Example: Bond

* A company needs to borrow money from investors. It will issue a 5 year corporate bond that can be sold to the general public and traded. 
* The company assumes the role of Issuer and creates a record on the ledger to represent the bond with its properties like principal $1000,000, rate 5% and maturity 2021-05-22. The identifier of this record will be used to refer to the bond in trading. 
* The principal is divided into smaller contracts of $10,000 which are traded on exchanges and cannot be divided. Issuer creates a record on the ledger for each contract.

Example: Equity

* A company needs to raise money by selling its stock to investors. It will issue 1000 common shares. 
* The company assumes the role of Issuer and creates a record on the ledger to represent the investment round with its properties. The identifier of this record will be used to refer to the stock in trading. 
* The issue consist of 1000 shares which are traded on exchanges and cannot be divided. Issuer creates a record on the ledger for each share. The record represents a stock certificate.

##### Asset changes ownership

Current and next owners of assets command the ledger to change their ownership.

Example: Private Sale

* 100 shares are sold privately from one Investor to another. The Investors know each other. The shares are identified by one common id like a company ticker, or each stock certificate may be identified.
* The buyer reports the trade to the ledger, supplying ids of the buyer and the seller, and approving the trade from his side with a signature proving its identity. The buyer also supplies the id of the issue and the number of assets traded.
* The seller receives compensation for the assets and approves the trade by supplying its signature.
* The ledger has the trade record approved by the buyer and the seller and changes ownership of the assets. 

Example: Trade on an Exchange

* 100 shares are sold on an Exchange. The Investors don't know each other, but Exchange does.
* Exchange reports the trade to the ledger, supplying the buyer and seller ids which will remain hidden from them. The ledger creates a record of trade and returns its id to Exchange.
* Exchange communicates the trade's id to the buyer and the seller who each have to approve it.
* The buyer approves the trade by supplying its signature to the ledger.
* The seller receives compensation for the assets and also approves the trade.
* The ledger has the trade record approved by the buyer and the seller and changes ownership of the assets.

##### Asset is destroyed

Issuer destroys assets by changing their state.

* The bond matures and its Issuer pays back the principal to the Investors holding the assets.
* Upon receiving the principal Investor initiates a transfer back to Issuer by supplying asset ids and his signature.
* Issuer takes out the contracts from circulation by changing their state so the assets can no longer change ownership.

### Opportunity/Justification

* While a long shot at replacing clearing corporations the distributed ledger can provide cost savings by taking custodian functions of investment banks in private securities issues
* Permissioned ledger allows only the participants involved in issuing and trading of assets
* The entire history of assets is available for audit
* The ledger serves as a security master database for the public

***

## Section 2 - States and Transactions

#### Entities

* Asset. A dematerialized representation of a real world asset such as a stock certificate or a bond contract.
* Issue. Attributes common to a number of Assets like bond rate or the share's company name.

#### States

* Trade. A record of a transfer of ownership.

#### Transitions

* Asset, Issue
    * Created - Destroyed

* Trade
    * Created - Buyer Approved - Seller Approved - Closed
    * Created - Buyer Approved - Seller DK (don't know) - Closed (and vice versa) 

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