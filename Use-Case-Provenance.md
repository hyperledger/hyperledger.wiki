# Use Case Provenance

## Section 1 - Intro

### Overview of the Business Problem or Opportunity

* Demand for transparency to prevent environmental, social and health and safety problems
* Control quality of a finished product as sum of qualities of components
* Certifications: quality standard, fair trade, organic, ethical

### Current Solution

Certifiers assign labels such as _organic_ or _fair trade_ to a finished product. The consumers are asked to trust the label and have no means to verify the provenance of materials in the finished product. NGOs as centralized certifiers create an inherent bias and weakness in the system.

### Why Distributed Ledger technology?

Permissioned blockchain can provide a mechanism to mimic the real world in assigning the materials for a given product under the ownership of the final customer.

* assign certifications of certain properties of physical products
* keep an immutable record
* easily verify entire chain of supply materials of an end product
* allow users of different roles to 
  * create certification templates
  * assign properties
  * assign roles

## Section 1 - Requirements

### General Requirements

**Role based participation** - allow users of different roles to update different attributes of a record.

* Producers (e.g., a cotton grower);
* Manufacturers (e.g., a maker of fabric or jeans);
* Registrars, which are organizations that provide credentials and a unique identity to actors (e.g., an accreditation service);
* Standards organizations, which define the rules of a certain scheme (e.g., Fairtrade);
* Certifiers and auditors, which are agents — usually separate agents, to maximize security — that inspect producers and manufacturers and verify certain standards, like annual production capacity; and
* Customers, the buyers of products all along a supply chains, including the end consumer.

**Auditability** - allow public to audit records and transactions that changed it

**Immutability** - prevent any party from modifying a record or its attribute

### Privacy Requirements

**Selective visibility** - prevent any party from querying all records trying to deduce market share or market size
