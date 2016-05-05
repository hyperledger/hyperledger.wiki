The following are the raw notes from the Identity Management Working Group meeting at DTCC on May 5, 2016 on potential sub-streams within the working group.

			§ Commons
				□ Ostrom's work
					® Where tragedy of the commons didn't happen
				□ Principles
				□ Taxonomy
				□ Boaty mcboatface
				□ Subject / issuer
				□ Non-repudiation of transaction / event
				□ Entitlements
				□ Process
				□ HLTP
				□ What's most useful leanest
			§ Federation - permission-less, permissioned or mix
				□ Layerings
				□ Permissioned networks
				□ Peer question
				□ Additive homomorphic
				□ Boot strapping
				□ Liquid - bitcoin exchanges - very fast transfers among exchanges
					® Permissioned blockchain
					® Create keys together for exchanges
					® No one can cheat for keys in trust zone
					® Shared key generation
				□ Zcash
					® Selective encryption
					® Parameter for a curve
				□ Snhore
				□ Maxwell's tree of ?
				□ Multi-sigs
				□ Voting
				□ Multi-sig versus threshold sigs
				□ Design constraints on federation participant
				□ Abstractions
				□ Paxos
					® When add or change members 
					® Nature of the consensus mechanism may change
					® Bootstrapping a permissioned network
				□ Consensus federation changes
			§ Fiduciary code and signing
				□ Permissions
				□ Approved by
				□ Successful
				□ How express them
				□ How prove fiduciary met
				□ How prove transparency met
				□ Implementation code failures
				□ How to attest to the hardware
				□ Consensus for integrity of the ledger
				□ VM
				□ Multi-factor authentication
				□ Software-defined networking example vs. juniper networks
				□ Delegation
			§ Failure
				□ Individual key loss
				□ China shuts down great firewall for 3 days
				□ Hierarchical Deterministic Keys
					® Bitcoin uses 3 of 6 variants
					® Powerful/mature technology
					® Audit every child of that key
					® Master key offline and can be revoked
				□ Hyperledger currently
					® CA authority generates
						◊ To handle auditability for b2b case
					® Every transaction has unique public key
				□ Social network reboot
					® Proof of existence
					® Reboot of identity
				□ Multi-sig network recovery
					® Consumer with list of friends - backup buddies if I lose my phone
						◊ If I lose my Yubi key, 2 people from IT can recovery
						◊ Smart contracts level of indirection from crypto identifier and private keys that control the system
						◊ Replace/rotate keys without changing identifier
						◊ Pluggable element for control of identity
					® Three days of inactivity then go to recovery procedure
					® Trusted computational fabric enabled by 
				□ Nonrepudiation if can't recreate keys
					® New key versus re-generating old key
				□ Core ideas for how identities interact then works for both cases
			§ Confidentiality, privacy, 
				□ Selective disclosure, blinding, uprove, identity mixer, zero-knowledge proofs / homomorphic proofs
				□ Confidential transactions
				□ Front running
			§ Legacy
				□ Existing identity systems
			§ Visioning the future