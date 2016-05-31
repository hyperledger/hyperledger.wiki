# Use Case for Post Trade - Settlement - Delivery vs Payment

## Section 1 - Introduction

Delivery versus payment, or <b>DVP</b>, is a common form of settlement for securities. The process involves the simultaneous delivery of all documents necessary to give effect to a transfer of securities in exchange for the receipt of the stipulated payment amount. Alternatively, it may involve transfers of two securities in such a way as to ensure that delivery of one security occurs if and only if the corresponding delivery of the other security occurs. This is done to avoid settlement risk such as where one party fails to deliver the security when the other party has already delivered the cash when settling a securities trade.

## Section 2 - User Stories

| User | As a . . . | Wants to . . . | Because . . .|
|---|---|---|---|
| Alice | Seller of Securities | Sell securities for cash in a contingent all-or-nothing exchange | She wants to minimize the risk that she delivers the agreed-upon securities into Bob's account but he fails to transfer the agreed-upon cash into her account |
| Bob | Buyer of Securities | Buy securities with cash in a contingent all-or-nothing exchange | He wants to minimize the risk that he pays the agreed-upon cash into Alice's account but she fails to delivery transfer the agreed-upon securities into his account |

## Section 3 - Requirements

* Ledger
 * Book-entry ledger that records agreed-upon transfers of ownership of cash and of securities
 * Journal that records book-entry narrative of agreed-upon transfers of amounts / quantities of ownership of typed cash and securities among locations
 * Settlement is final - i.e., transfer is irrevocable - that is, cannot be unwound or revoked
 * Known as Real-Time Gross Settlement (<b>RTGS</b>) in that there is no batching, aggregation or netting taking place

* Transfers
 * Record of conveyance of ownership in an amount of a transferable item
 * Exists on and only on the ledger
 * Has a
	 * Unique reference ID
	 * Quantity
	 * Type
	 * Source location
  * Target location
  * Link to immediately prior transfer

* Transferrable Item
 * Is either a tokenized representation of an item of value for transfer or is the item of value itself
 * Has a
	 * UID
	 * Type
		 * As in type of fiat currency
			 * e.g., ISO 4217 Currency code such as USD or CHF
		 * As in type of security / financial instrument
			 * UID for this is harder, separate challenge

* Location
 * Is associated with one and only one type of transferrable item
 * Exists on and only on the ledger
 * Is owned by one and only one participant
 * Is controlled by one and only one participant
	 * Control may be delegated to another participant as an agent

* Balance
	* Typed amount of securities or cash associated with an account / location as of a certain set of point in the ledger
	* Derived values are computed not stored separately within ledger

* Participants
 * Participants agree to:
	 1. Recognize conveyance of title for securities and cash (fiat currency) among ledger locations as recorded in a series of transfers on the ledger itself, or
	 2. Recognize approvals of transactions by parties as representing conveyance of title by off-ledger mechanism, or
	 3. Combination of the two
 * Bootstrapping of the participant's balances may be required. E.g., initial population of
	 * Tokenized quantity of securities to Alice's account
	 * Fiat cash/currency amount to Bob's account

* Securities
 * Use case is concerned only with handling of transferable securities
 * Rest of their lifecycle - issuance, corporate actions, etc. - is out-of-scope but assumed to be handled separately
 * May or may not exist off-chain

* Cash/Currency
 * Including issuance, assignment of UIDs, money supply management, etc.
 * May or may not exist off-chain

* Scope Clarification
 * In scope phase of trade lifecycle is only Post Trade - Settlement - DvP. Pre-trade, trade, and other phases of post-trade (e.g., clearing) are excluded from this use case's scope. They are assumed to have already taken place and in a manner transparent to this use case.

## External References

* ["DELIVERY  VERSUS  PAYMENT IN SECURITIES  SETTLEMENT  SYSTEMS"](http://www.bis.org/cpmi/publ/d06.pdf), Bank for International Settlements (BIS), Report prepared by the Committee on Payment and Settlement Systems of the central banks of the Group of Ten countries, Basle, September 1992. * "The group has developed a broad framework for analysing the types and sources of risk in securities clearance and settlement, including the concept and implications of DVP."

* ["Geneva Securities Convention"](https://en.wikipedia.org/wiki/Geneva_Securities_Convention), Wikipedia, accessed 2016-05-30.

* ["Dematerialization (securities)"](https://en.wikipedia.org/wiki/Dematerialization_(securities)), Wikipedia, accessed 2016-05-30.

* ["A proposal to fully dematerialize physical securities"](http://www.dtcc.com/~/media/Files/Downloads/WhitePapers/Dematerialize_Securities_July_2012.pdf), DTCC, July 2012, accessed 2016-05-30.

* ["Convey"](http://thelawdictionary.org/convey/), The Law Dictionary / Black's Law Dictionary Free Online Legal Dictionary 2nd Ed., Accessed 2016-05-30.

* ["Clearing, settlement and depository issues - Impediments, hedging supervision and clearing"](https://www.bis.org/publ/bppdf/bispap30z.pdf), Francis Braeckevelt, Asian bond markets: issues and prospects, BIS Papers No 30, November 2006, https://www.bis.org/publ/bppdf/bispap30.htm.

* ["Currency codes - ISO 4217"](http://www.iso.org/iso/home/standards/currency_codes.hmt), ISO, accessed 2016-05-31.

## Glossary/Appendices

TBD

## TBD
The following write-ups were previously in the user stories section above. They are useful examples of securities transactions that are eliegible for settlement using DvP. Further enrichment of the stories from their original authors is requested to make explicit the role of DvP.

* Securities Lending
 * Alice needs to borrow 10,000 ABC shares in order to short sell them immediately, so Alice entered into a security lending contract with Bob. Bob agreed to lend Alice 10,000 ABC ( million market value) contracts for 5 days. Since Alice does not have cash available, she will use her 10 year A rated XYZ bond as her collateral (.1 million market value), and pay Bob a fee of 000 USD. Since these shares are borrowed, Alice must give 10,000 ABC shares back to Bob at the maturity date, and Bob must return her the collateral. If ABC paid any dividend during the contract period, Alice will be obligated to route the payment back to Bob
o* Repo
  * Johnny sells 500 ABC share (usually fixed-income securities) to David at 00/share at the start of the transaction and commits to repurchase the shares back from David at 01 2 days later or (in the case of an open repo) on demand. If the Johnny defaults during the life of the repo, David (now the new owner) can sell the asset to others to offset his loss.
* Private/public company debt (Convertible Notes)
* Mortgages