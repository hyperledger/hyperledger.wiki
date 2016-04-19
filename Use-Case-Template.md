# The title of your use case

**Sections in** *italics* **are optional.**

# Use Cases


## User Stories

This section is mandatory.

You may submit multiple user stories in a single submission as long as they are inter-related and can be associated with a single epic and/or function.  If the user stories are explaining goals that fall under different epics/themes then please complete a separate submission for each group of user stories.  

A good user story will start with an explanation of why the particular use case is applicable.  Assumptions about the use case and things necessary for it to be interesting and useful should be included in this portion of the story.  Additionally, a good user story will also include relevant alternatives (or the lack thereof) and why the user story in question is preferable to those.  Finally, the user story should include what happens as the result of successful development.  How has the world been improved for at least the people involved in the story?

## Usage Scenario Examples

This section is mandatory.

In order to explain your user stories, provide an example in the form of a scenario to show how the specified user type might interact with the user story and what they might expect.  An example of a usage scenario can be found at http://agilemodeling.com/artifacts/usageScenario.htm of a currently implemented or documented planned solution.  

If you have multiple usage scenarios/examples (the more the merrier) you may want to use a numbered list with a title for each one, like the following:

````
1. Usage Scenario Title 
  a. 1st Step
  b. 2nd Step 
2. Usage Scenario Title
  a. 1st
  b. 2nd Step
  c. [...]
````

## Problem Definition

*This section is optional.*

Please use it to provide additional details (if available) about your user story (if warranted) for further expansion for clarity.  For instance, if your use case(s) boil down to a core technical problem, a detailed description of the problem at hand would be useful here. How would the use case use the features of a blockchain?


## Related User Stories or Problems

This section is mandatory, but may be "NONE".

If there are related user stories that have some overlap in the problem domain or that you perceive may partially share requirements or a solution, reference them here.

## Opportunity/Justification

This section is mandatory.

Use this section to give opportunity details that support why pursuing these user stories would help address key barriers to adoption or operation.

Some examples of information that might be included here are applicable market segments, workloads, user bases, etc. and any associated data.


## Requirements

[COMMENT: This version is probably only 40% of the potential requirements that we need to cover. Mostly here are cryptographic security and privacy requirements, and it is missing a number of fintech, legal and policy requirements. {CA}]

This section is mandatory, but only top level sections need to be answered.

It is useful to specify requirements that should be considered but may not be apparent through the user story and usage examples.  This information will help the developers be aware of any additional known constraints that need to be met for adoption of the newly implemented features/functionality.  Precise specifications of the requirements make a developer's job much easier, so when in doubt, consult a technical expert.
 
Use this section to define the functions that must be available or any specific technical requirements that exist in order to successfully support your use case. If there are requirements that are external to this group, note them as such.
Please always add a comprehensible description to ensure that people understand your need.  If technical requirements go beyond the scope of a user story (i.e. cryptographic signatures with very unique requirements), feel free to add references or supplemental technical material.

Explain why these requirements are needed for your user story:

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

  * Consensus protocol: Proof of Work, Proof of Stake, Open Federation, provable BCP, Stellar Consensus, RAFT/PAXOS.

  * Proof of Publication/Existence Timestamps: (how precise? to multiple blockchains?). [COMMENT:  This could end-up with requirements on time synchronization for the validating/non-validating peers. {OVD}]

  * Timing requirements for transactions to become irreversible or to be included in the ledger. This could have both time and probability of irreversibility constraints.

* Privacy requirements:

  * Consensus Makers - permission-less, censorship resistant, permissioned, open federation, closed federation.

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


## External References

This section is mandatory, but may be NONE.

Please use this section to add references for standards or well-defined mechanisms.   In particular, if any of your requirements specifically call for the implementation of a standard or protocol or other well-defined mechanism, use this section to list them. 

Additionally, if your use case needs non-standard consensus mechanisms or cryptographic tools, please include technical material here, or references to technical material (i.e. a link to an eprint paper with security proofs).  Remember, the burden of proof for security or consensus of non-standard mechanisms will be placed upon the proposer rather than the evaluator of the proposal, so be verbose here if necessary.

## Rejected User Stories / Usage Scenarios

This is optional.

Please fill out this section after a User Story has been submitted as a
cross project spec to highlight any user stories deemed out of scope of the
relevant cross project spec.

## Glossary/Appendices

This section is optional.

It is highly suggested that you define any terms,
abbreviations that are not   commonly used in order to ensure
that your user story is understood properly.

Provide a list of acronyms, their expansions, and what they actually mean in
general language here. Define any terms that are specific to your problem
domain. If there are devices, appliances, or software stacks that you expect to
interact with Hyperledger, list them here.

Remember: The better
you communicate your user story, the more likely it is to be considered by the
project teams and the product working group.

Examples:
````
**reST** reStructuredText is a simple markup language
**TLA** Three-Letter Abbreviation is an abbreviation consisting of three letters
**xyz** Another example abbreviation
````

Acknowledgement: This is very loosely based on the OpenStack [use case template](https://github.com/openstack/openstack-user-stories/blob/master/user-story-template.rst)