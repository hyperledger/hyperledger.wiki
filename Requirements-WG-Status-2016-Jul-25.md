Attendees:

* Oleg Abdrashitov - Altoros

* Clive Boulton - Independent

* Anirudha Joshi - INVeSHARE

* Jeremy Sevareid - Independent

* Mohan - IT people Corp

Agenda

* [Use Case ](https://github.com/hyperledger/hyperledger/wiki/Use-Case-Certification)Certification

* Gauge interest Risk Assessment Worksheet approach for next time

Items covered:

* Segmentation of supply-chain-related use cases

    * Certification

        * Materials that went into product bear certain quality

    * Provenance

        * Track individual good as title/ownership to it changes from one owner to another

    * Supply chain

        * Each individual item that went into composite / aggregate item

        * Scalability issues raised by Airbus engineer in prior call could be confined to this use case

* Two-phase Commit / ACID Transactionality / Consensus Algorithm

    * Where is separation between business layer and consensus layer per Architecture WG?

    * [Use Case Post Trade](https://github.com/hyperledger/hyperledger/wiki/Use-Case-Post-Trade)

        * Capital markets trade settlement example of Delivery versus Payment (DvP)

        * Requires 

            * ACID handling of two legged transfers

            * Linkages to transactions in off-chain systems

* Requirements use cases and events

    * Timing and errors on-prem vs on-chain. 

    * Oleg quoting Frank Lu on oracles as peers on blockchain network to validating nodes

    * Use Case Template

        * Oleg Abdrashitov edited this page on Jun 13 · 44 revisions

        * [https://github.com/hyperledger/hyperledger/wiki/Use-Case-Template](https://github.com/hyperledger/hyperledger/wiki/Use-Case-Template)

    * Requirement Document

        * Patrick Holmes edited this page on Apr 13 · 7 revisions

        * [https://github.com/hyperledger/hyperledger/wiki/Requirement-Document](https://github.com/hyperledger/hyperledger/wiki/Requirement-Document)

* Images, binaries of complex documents

    * May need to reside in code repositories to allow for version-controlled, version-specific production documentation tagged release tie outs

    * Alternative may to release documents from within included database similar to Camlistore ([http://camlistore.org](http://camlistore.org))

    * Suggestion made in TSC call last Thursday for repository for binary documents (e.g., PDFs) that may be separate from code repositories for specific projects (e.g., fabric, sawtooth lake)