# Use Case KYC

## Section 1 - Intro

> Know your customer (KYC) is the process of a business verifying the identity of its clients. The term is also used to refer to the bank regulation which governs these activities. Know your customer processes are also employed by companies of all sizes for the purpose of ensuring their proposed agents, consultants, or distributors are anti-bribery compliant. Banks, insurers and export creditors are increasingly demanding that customers provide detailed anti-corruption due diligence information, to verify their probity and integrity.

[Wikipedia](https://en.wikipedia.org/wiki/Know_your_customer)

### Overview of the Business Problem or Opportunity

* Demand for transparency to prevent environmental, social and health and safety problems
* Control quality of a finished product as sum of qualities of components
* Certifications: quality standard, fair trade, organic, ethical

### Current Solution

Certifiers assign labels such as _organic_ or _fair trade_ to a finished product. The consumers are asked to trust the label and have no means to verify the KYC of materials in the finished product. NGOs as centralized certifiers create an inherent bias and weakness in the system.

### Why Distributed Ledger technology?

Blockchain removes the need to trust a third party by trusting the network-agreed data set.

* Articulated Concepts:
   - Cetas - Decentralised KYC and AML framework
   - A concept to KYC on Blockchain\Ledger is articulated by Flagtheory and seems to be compliant with regulations. Reference http://flagtheory.com/kyc-chain/
   - tlsnotary.org can support a Global KYC solution as an addition that complements a holistic solution
* Goal - Articulate a reference model, design and propose solutions for a Global KYC Database

## Section 1 - Requirements

### General Requirements

**Role based participation** - allow users of different roles to query or update different attributes of a record.

Roles:

* Consumers
* Bankers
* Regulators
* Government Authorities

*User Story* Consumer wants to open a bank account and brings the documents needed for KYC procedure to the branch. The documents are verified, originals sighted and scanned. As there is no record for the consumer in the global KYC database the data and images are uploaded, the record is created and the consumer is given a key to his record. Retail bank now has read only access to the identity record and write access to update consumer's risk profile.

*User Story* Consumer wants to apply for a mortgage and the mortgage bank requires a subset of identity data the consumer already has in the global KYC database. Consumer fills out an application on the mortgage bank's website and invokes a procedure similar to third pary _login with_ which opens a window hosted by the KYC server prompting consumer which attributes of his record to share with the mortgage bank. Consumer inputs his key and selects only the ones needed for his mortgage application and allows to share the data. Mortgage bank now has read only access to the record.

*User Story* Retail bank sees unusual activity in consumer's account and updates consumer's record in the KYC database with a risk flag.

*User Story* Consumer refinances his mortgage: he applies on another mortgage bank's website, allows to share his identity data and at the same time revokes the access by the original mortgage bank.

*User Story* Consumer asks a Government Authority to verify and _stamp_ an individual document uploaded to the KYC database as valid. Authority has write access to add an attribute marking this particular document as valid. Authority verifies the document against their own database.

*User Story* Regulator creates requirements for an identity record to bear a stamp of approval: a certain number of documents need to be stamped by Authorities. Consumers can build up reputation by having their KYC record endorsed by trusted parties.

**Auditability**

**Immutability**

### Privacy Requirements

**Selective visibility**

