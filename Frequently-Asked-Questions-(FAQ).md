# Frequently Asked Questions (FAQ)

These are derived in part from conversations on the slack channels.

### 0. The search boxes do not seem to look at Wiki page contents. How do I find something?

* The github repository search functions (at the top of this page as well as the advanced search) do not appear to search the content of the Wiki pages. Neither does find-a-page search function on the Wiki itself, which appears to only search page titles.

* Easiest alternative is a [site-specific external web search of the wiki](https://www.google.com/#q=site:https:%2F%2Fgithub.com%2Fhyperledger%2Fhyperledger%2Fwiki)

* Easiest way to search across wiki, code, issues is a [site-specific external web search of the entire Hyperledger github-hosted site](https://www.google.com/#q=site:https:%2F%2Fgithub.com%2Fhyperledger)

### 1. What is the Hyperledger project? Why was it created?

* See the hyperledger.org homepage <https://www.hyperledger.org/>

### 2. How do I connect with the technical community?

* <https://www.hyperledger.org/community>
* <http://hyperledgerproject.slack.com> - Channel based instant messaging system 
* <http://stackoverflow.com/questions/tagged/hyperledger> - Technical questions

### 3. What are the projects and where do I learn more? How do I get started as a contributor?

* See the github-hosted README.md <https://github.com/hyperledger/hyperledger>

### 4. Is there a review group for use cases?

  * Yes. Take a look at the Requirements Working Group's page <https://github.com/hyperledger/hyperledger/wiki/Requirements-WG>
<https://hyperledgerproject.slack.com/messages/requirements/> Slack discussion channel for requirements

### 5. Where is the document of APIs with definitions of methods and their descriptions, which is generated from source code?

* For <b>Fabric</b>, please see <https://godoc.org/github.com/openblockchain/obc-peer>

### 6. Where can I get more general background?

* General Audience - IBM on [What is Blockchain?](http://www.ibm.com/blockchain/what_is_blockchain.html)
* Capital Markets Audience - [Bloomberg TV interviews Blythe Masters of DAH](http://www.bloomberg.com/news/videos/2016-01-21/blythe-masters-raises-cash-to-reshape-finance-industry)
* Identity management perspective - Chris Allen on [Identity and Blockchain](http://www.slideshare.net/ChristopherA/identity-of-the-blockchain-perils-and-promise)
* While not the same as blockchain / distributed ledger, Bitcoin is a useful point of comparison - Scott Driscoll on [How Bitcoin Works Under the Hood](http://www.imponderablethings.com/2013/07/how-bitcoin-works-under-hood.html)

### 7. How do I provide feedback? How do I make suggestions? How do I log bugs?

* Please do share feedback… if there are specific things you would like to see addressed, please open an issue in the appropriate/relevant repository. There is an issue list for each repository. For example:
     * fabric's is <https://jira.hyperledger.org/projects/FAB/issues/FAB-192?filter=allopenissues>
     * sawtooth-core's is <https://github.com/hyperledger/sawtooth-core/issues>
     * hyperledger's is <https://github.com/hyperledger/hyperledger>

### 8. "There are currently two incubator projects under the Hyperledger umbrella: Fabric and Sawtooth Lake. They seem to be independent to each other and functionally somewhat overlapping.  Can they be integrated together? Apologize if this is a silly question." 

* Not a silly question. Your observation of overlapping functionality is correct.
* As for integrating the two, there are some folks looking and interested in seeing what that would entail - for example, could we get POET running on the Fabric, or the PBFT running on STL?. Nothing formal has been proposed as of 2016-06-13.
* In addition, the business logic layers are also complementary... Fabric uses Chaincode in Dockers and Sawtooth uses Transaction Families deployed to the validators.  Cross-pollinating those layers could also be interesting.

### 9. What different purposes do Sawtooth and Fabric serve?

* Sawtooth is a modular blockchain built for scalability and to support pluggable components at each layer, e.g. consensus.  It has a few novel aspects including the default consensus (PoET) and the transaction family concept in the business logic layer (smart contracts if you like that term).
* Fabric is also modular and includes an experimental consensus (sieve) and transaction logic deployed on chain executed in dockers (chaincode).

### 10. Can you point me to some relevant industry whitepapers and blogs?

* Vitalik Buterin's [Ethereum White Paper - A NEXT GENERATION SMART CONTRACT & DECENTRALIZED APPLICATION PLATFORM](https://www.weusecoins.com/assets/pdf/library/Ethereum_white_paper-a_next_generation_smart_contract_and_decentralized_application_platform-vitalik-buterin.pdf).
* SWIFT [Position Paper on distributed ledger technologies](https://www.swift.com/file/25491/download?token=jO0oQXc5)
* SWIFT Institute working paper on [The Impact and Potential of Blockchain
on the Securities Transaction Lifecycle](http://www.swiftinstitute.org/wp-content/uploads/2016/05/The-Impact-and-Potential-of-Blockchain-on-the-Securities-Transaction-Lifecycle_Mainelli-and-Milne-FINAL.pdf)
* DTCC whitepaper on [Embracing Disruption](http://www.dtcc.com/news/2016/january/25/blockchain-white-paper). Will need to provide contact information in order to download.
* United States Postal Service Office of Inspector General whitepaper on [Blockchain Technology: Possibilities for the U.S. Postal Service](https://www.uspsoig.gov/sites/default/files/document-library-files/2016/RARC-WP-16-001.pdf)
* Richard Glendal Brown of R3's [blog on "Thoughts on the future of finance"](https://gendal.me/)
* Marley Grey of Microsoft on ["Introducing Project Bletchley"](https://github.com/Azure/azure-blockchain-projects/blob/master/bletchley/bletchley-whitepaper.md)
* Marco A. Santori of Pillsbury Winthrop on ["Governor Jack Markell announces Delaware Blockchain Initiative"](http://global.blogs.delaware.gov/2016/06/10/delaware-to-create-distributed-ledger-based-share-ownership-structure-as-part-of-blockchain-initiative/)

### 11. Are there other repository-specific FAQs?

* Fabric - https://github.com/hyperledger/fabric/tree/master/docs/FAQ
* Sawtooth Lake - http://intelledger.github.io/faq.html


### 12. Where can I learn more about membership services?

* [Membership services presentation by Jonathan Levi to the Identity Working Group on 2016-06-23](https://github.com/hyperledger/hyperledger/blob/master/2016-06-23_Hyperledger%20Membership%20Services%20Presentation.pdf)

* Design doc, changes often - https://docs.google.com/document/d/1TRYHcaT8yMn8MZlDtreqzkDcXx0WI50AV2JpAcvAM5w/edit