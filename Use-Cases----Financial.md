F# inancial use cases here:

* Credit Default Swaps (CDS) - Like an insurance contract where the seller of the CDS will compensate the buyer in the event of a loan default or other credit event. CDSs are not traded on an exchange and there is no required reporting of transactions to a government agency.  In addition to the basic, single-name swaps, there are basket default swaps (BDSs), index CDSs, funded CDSs (also called credit-linked notes), as well as loan-only credit default swaps (LCDS). Participants in this market currently face expensive and time consuming workflow involving replicated business logic and reconciliation among parties to the CDS transaction(s).
* Syndicated Loan - Parties include: Borrower | Loan Admin | Investor.  Actions: Initial creation of the deal with the borrower, KYC check that the borrower is available, syndication of cash from investors in order to fulfill the loan tranche,  borrower consent check that the investor is allowed to purchase, OFAC blacklists check to make sure investor is allowed, payment of coupons by % down to each investor, voting rights on amendments of loans. Process flow: a borrower asks an agent to broker an agreement under given terms. after drafting terms, agent reaches out to investors to syndicate (fulfill liquidity of cash to front the loan), once the loan is created, it can be traded in the OTC market.
* OTC Bond Options
* OTC MBS Options
* Equity Contracts
* FX
* Custody: The holding of securities and other assets on behalf of a customer. This is done to maintain the security and ownership of these assets, and can be maintained in either physical or digital copies. Additional services may be applied in the custodial agreement, such as administration, dividend collection and interest payment, tax support, etc. Fees are charged based upon services rendered and the size of the custodial holdings.
* Interest Rate Swaps (IRS)
* Payments (interbank) - Financial institutions process hundreds of thousands of interbank payments per day on behalf of their clients. These payment transactions occur over multiple networks such as the Fed Wire, CHIPS, ACH. 
* Money Markets
* Commodities
* Fixed Income
* Trade Finance
* Micro Lending : Microlending - Small loans issued by individuals rather than banks. There is long tail adoption potential for onboarding the unbanked via cryptocurrencies. Generally the credit worthiness of borrowers is low and the risk of default is higher. Microloans can command higher interest rates as a result. The credit rating of borrowers is often implied (web of trust) and traditional FICO Credit Scores may have little relevance. Microloans are not typically backed by any collateral; if a borrower default there can be little expectation of recovery of funds.

Examples of Microlending platforms include: https://www.kiva.org/ btcjam.com https://loanbase.com/
* Micro Payment : Any monitory transaction has a transaction fee associated with it. In case of micropayment, the amount of fee become especially important as any fixed amount would not leave any money to the final beneficiary. - so for micro payments : the transaction fee should be ideally 0.


*** Private/public company equity issuance/trading/tracking/servicing *** 
* User #1 - operator of the ledger - governments and States who perform incorporation, governance and servicing of Corps, LLCs, Partnerships
* User #2 - the consumer of the information on ledger - issuing agency (ex. State of New York); exchanges; founders of companies, investors into companies, shareholders, employees with stock options; banks providing services and and that must perform KYC
* Assets:
a) stock certificates (various classes of such stock), membership interests, partnership interests
b) metadata to be attached on top could include all sorts of compliance - registered agents, annual reports, tax filings, certificates of good standing etc

Trade Capturing - From the time that a trade is captured by the front office until the trade is finally settled, only one contract that specifies the trade will be created and used by all participants. The middle office will enrich the same electronic contract submitted by the front office, and that same contract will then be used by counter parties to confirm and affirm the trade. Finally, securities depository will settle the trade by executing the trading instructions specified on the contract. When dealing with bulk trades, the original contract can be broken down into sub-contracts that are always linked to the original parent contract.

Post Trade - Settlement - Delivery vs Payment: Delivery versus payment or DVP is a common form of settlement for securities. The process involves the simultaneous delivery of all documents necessary to give effect to a transfer of securities in exchange for the receipt of the stipulated payment amount. Alternatively, it may involve transfers of two securities in such a way as to ensure that delivery of one security occurs if and only if the corresponding delivery of the other security occurs.This is done to avoid settlement risk such as where one party fails to deliver the security when the other party has already delivered the cash when settling a securities trade.

* Private/public company debt (Convertible Notes)
* Mortgages

* Securities Lending - Alice needs to borrow 10,000 ABC shares in order to short sell them immediately, so Alice entered into a security lending contract with Bob. Bob agreed to lend Alice 10,000 ABC ($1 million market value) contracts for 5 days. Since Alice does not have cash available, she will use her 10 year A rated XYZ bond as her collateral ($1.1 million market value), and pay Bob a fee of $2000 USD. Since these shares are borrowed, Alice must give 10,000 ABC shares back to Bob at the maturity date, and Bob must return her the collateral. If ABC paid any dividend during the contract period, Alice will be obligated to route the payment back to Bob
* Repo - Johnny sells 500 ABC share (usually fixed-income securities) to David at $100/share at the start of the transaction and commits to repurchase the shares back from David at $101 2 days later or (in the case of an open repo) on demand. If the Johnny defaults during the life of the repo, David (now the new owner) can sell the asset to others to offset his loss.


Corporate Action - Company A announces its intention to raise 2 Billion USD by way of rights issue. Because this is a voluntary action, Company A needs to ensure that complete details of the offer are sent to shareholders in real time, regardless of how many intermediaries are involved in the process (such as receiving/paying agents, CSD, ICSD, local/global custodian banks, asset management firms, etc). Once a shareholder has made a decision, that decision will also be processed and settled (including the new issuance of shares) in real time. If a shareholder sold its rights to a third party, the securities depository must be able to record the new shares under the name of their new rightful owner.

Asset Financing - Assets should always be owned by their actual owners, and asset owners must be able to allow third-party professionals to manage their assets without having to pass legal ownership of assets to third parties (such as nominee or street name entities). If issuers need to send messages or payments to asset owners (for example, listed share holders), issuers send them directly to asset owners. Third-party asset managers and/or custodians can always buy, sell, and lend assets on behalf of their owners. Under this arrangement, asset custodians can focus on providing value-add services to shareowners, without worrying about asset ownership duties such as managing and redirecting payments from issuers to shareowners.

* Trade Finance
Letter of Credit: A letter of credit is a document, typically from a bank (Issuing Bank), assuring that a seller (Beneficiary) will receive payment up to the amount of the letter of credit, as long as certain documentary delivery conditions have been met. In the event that the buyer (Applicant) is unable to make payment on the purchase, the Beneficiary may make a demand for payment on the bank. The bank will examine the Beneficiary's demand and if it complies with the terms of the letter of credit, will honor the demand.
The letter of credit states what documents the Beneficiary must present, what information they must contain, and the place and date it expires. Beneficiaries who sell goods and utilize a letter of credit as the method of payment have the assurance of the issuing bank that if they present the documents stated in the letter of credit, the issuing bank will honor their demand for payment.
Bill of Lading: A bill of lading is a document generated by a shipping line or its agent, giving details of a shipment of merchandise. Alongside this principal purpose, the bill of lading also certifies that the goods have been shipped aboard a vessel (and in some cases certifies the condition of the goods at the point of loading), assigns title to the goods, and requires the carrier to release the merchandise to the holder of the title or a named party at the destination port.

*  Auctions:
Multi-party computation. If you didn’t win - than you don’t get the asset. You need to bid the most to win. 

* Reputation (ratings, credit, past performance)
All sorts of ratings, from credit ratings to history of performance (for example trading models for hedge funds, signal providers). Various parties can pull the public data.

# Requirements
* Permissioned network - All network participants are linked to a validated identity. 
* Auditability - Ledger activity needs to be auditab
