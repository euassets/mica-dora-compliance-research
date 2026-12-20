# EU Institutional Crypto Staking Compliance & Vendor Due Diligence Framework (MiCA & DORA)

- **Applicable Regulations:** MiCA (Art. 70, Art. 75), DORA (Art. 28, Art. 30), Regulation (EU) 2023/1113 / TFR (Art. 14), and MiFID II (applicable in certain EU Member States for specific staking structures).
- **Covered Service Line(s):** Staking, Custody
- **Full Legal & Market Analysis:** [Read the complete guide on EUAsset →](https://euassets.net/posts/institutional-crypto-staking-in-the-eu-under-mica-dora-legal-risks-and-vendor-checklist/)

---

## 1. Vendor Due Diligence & RFP Questionnaire

| Domain / Risk Area | Mandatory Question for Vendor | Regulatory Anchor | Required Evidence (Proof) |
| :--- | :--- | :--- | :--- |
| **Licensing & Operating Model** | Do you control withdrawal credentials—requiring CASP authorization in the EU—or do you operate strictly as a non-custodial Validator-as-a-Service over our primary custodian? | MiCA Art. 75 (following the end of the transitional period on 1 July 2026) | ESMA Register extract confirming active CASP authorization, or legal opinion and non-custodial integration architecture |
| **Legal & On-Chain Segregation** | How is insolvency protection ensured for staked client assets, and do you deploy dedicated validators rather than commingled retail pools? | MiCA Art. 70 | Asset segregation accounting documentation, list of dedicated validator addresses, and excerpt from the asset protection policy |
| **Rewards, KYT & Travel Rule** | How are consensus and MEV rewards distributed, screened via KYT tools, and handled under Travel Rule obligations? | Regulation (EU) 2023/1113 (TFR) Art. 14 | Reward distribution procedure, KYT/AML policy, and TFR data-transmission workflow |
| **DORA Contractual Clauses** | Does your standard agreement for node operators (ICT third-party service providers) include mandatory SLAs, audit rights, data residency, incident reporting, and an exit plan? | DORA Art. 28, Art. 30 | Draft agreement / DPA / SLA highlighting DORA Art. 30 clauses and a formal exit strategy |
| **Validator Architecture & Key Security** | How do you implement multi-cloud/bare-metal distribution, consensus/execution client diversity (to mitigate correlated slashing), and signing-key protection? | DORA Art. 28 (ICT operational resilience) | Infrastructure architecture diagram, client diversity matrix, and HSM certification (FIPS 140-2/140-3) or DVT specification |
| **Sub-Contractors & Fourth-Party Risk** | Do you disclose the complete list of cloud hosts, RPC node providers, and MEV relays in your supply chain? | DORA (supply-chain transparency / fourth-party risk) | Current register of sub-contractors and critical ICT suppliers, including jurisdictions |
| **Independent Security Audits** | Do you hold current security audit reports specifically covering validator operations and key management? | DORA Art. 28 / industry standards | Current SOC 2 Type II report (explicitly covering validator operations and key management) and ISO/IEC 27001 certification |
| **Slashing Financial Liability** | Do you provide explicit SLA indemnification for operator-caused penalties (double-signing, misconfiguration, downtime), and how is it financially backed? | DORA Art. 30 (SLAs and liability) | Slashing indemnification clause in the SLA, plus proof of balance-sheet reserves or insurance policy certificate |
| **Activation, Unbonding & Exit Timelines** | How do you distinguish protocol-level validator queues from your internal operational processing SLAs (with zero artificial lock-ups)? | MiCA Art. 70, DORA Art. 30 | Timeline matrix (protocol queue vs. operator SLA) and policy confirming zero artificial lock-up periods |
| **MEV Policy & Sanctions Filtering** | How is MEV-Boost configured, and do you support OFAC/EU sanctions-compliant relays required by institutional risk committees? | Internal risk committee / sanctions compliance | MEV-Boost configuration details and list of approved sanctions-compliant relays |
| **Fee Transparency & Audit Reporting** | Do you charge a flat commission on rewards (5–15% with zero principal fees) and provide granular reporting for accounting and tax audits? | Operational and tax compliance | Fee schedule and sample API/CSV validator performance and reward reports |
| **Testnet Validation Before Launch** | Is testnet deployment available on Holesky/Hoodi prior to mainnet launch? | Operational readiness / DORA | Testnet/staging validation procedure and access to Holesky/Hoodi environments |

---

## 2. Contractual & SLA Compliance Checklist

- [ ] **Operating Model Definition:** The contract unambiguously states who controls the `withdrawal credentials` and which party holds the regulatory obligation for CASP authorization (MiCA Art. 75).
- [ ] **Asset Segregation:** Legal and operational segregation of staked client assets from the provider's own balance sheet is explicitly established, ensuring insolvency protection (MiCA Art. 70) via dedicated validators.
- [ ] **Mandatory DORA Art. 30 Clauses:** The agreement sets forth measurable SLAs, client and regulatory audit/inspection rights, data residency requirements, and ICT incident reporting timelines.
- [ ] **Exit Plan:** A structured, seamless validator exit and operator-switching procedure is defined, with zero artificial lock-ups and a clear separation between protocol-level queues and operational SLAs.
- [ ] **Slashing Indemnification:** Explicit financial liability for operator-caused slashing penalties (double-signing, misconfiguration, downtime) is established and backed by balance-sheet reserves or insurance.
- [ ] **Sub-Contractor Transparency:** The vendor is contractually obligated to disclose and notify the client of changes to critical third- and fourth-party ICT providers (cloud hosts, RPC nodes, MEV relays).
- [ ] **Key Security & Audit Standards:** Obligations are locked in to protect signing keys via FIPS 140-2/140-3 HSMs or DVT, and to deliver annual SOC 2 Type II and ISO/IEC 27001 audit reports.
- [ ] **MEV & Sanctions Policy:** MEV-Boost configurations and mandatory use of OFAC/EU sanctions-compliant relays approved by the risk committee are documented.
- [ ] **Fee Transparency & API Reporting:** Flat reward-only commission rates (with zero principal fees) and SLA timelines for granular API/CSV accounting and tax reporting are confirmed.
- [ ] **Testnet Acceptance Criteria:** Mainnet deployment is strictly contingent upon successful validation in the Holesky/Hoodi testnet environment.

---

## 3. Shared Responsibility Matrix (Institution vs. Vendor)

| Responsibility Domain | Institutional Buyer | Infrastructure Vendor / CASP | Shared |
| :--- | :--- | :--- | :--- |
| **Target Operating Model** (custodial vs. non-custodial staking) | Approval of the operating model by the risk committee and legal counsel | Provision of infrastructure aligned with the selected model | Alignment on the custodian–node operator coordination workflow |
| **CASP Authorization (MiCA Art. 75)** | Verification of active CASP status in the ESMA Register (for custodial models) | Obtaining and maintaining EU CASP authorization (where controlling withdrawal credentials) | — |
| **Control of Withdrawal Credentials** | Direct control or via a primary licensed custodian (non-custodial model) | Full control and protection under MiCA Art. 70 (custodial model) | Coordination of key rotation and validator exit procedures |
| **Asset Segregation (MiCA Art. 70)** | Verification of dedicated validators and insolvency-remote legal structure | Legal and operational segregation of client assets from the provider's balance sheet | — |
| **Node Operations, HSM/DVT & Client Diversity** | Review of SOC 2 Type II, ISO/IEC 27001 reports, and technical architecture | Operating multi-cloud/bare-metal setups, FIPS 140-2/140-3 HSMs / DVT, and preventing correlated slashing | Executing pre-launch testing on Holesky/Hoodi testnets |
| **Slashing Risk Coverage** | Verification of vendor reserves/insurance and internal risk limits | Indemnifying operator-caused slashing penalties (double-signing, misconfiguration, downtime) | Defining slashing triggers and loss-calculation methodology in the SLA |
| **ICT Risk Management (DORA Art. 28 & 30)** | Monitoring SLA compliance, exercising audit rights, and maintaining exit-plan readiness | Meeting SLAs, reporting ICT incidents, and disclosing sub-contractors and MEV relays | Testing exit plans and incident-response playbooks |
| **KYT, Travel Rule (TFR Art. 14) & Sanctions** | Approving sanctions compliance policies and relay eligibility criteria | Configuring MEV-Boost with OFAC/EU-compliant relays and technical data transmission | Screening consensus/MEV rewards and reconciling transaction records |

---

## Next Steps & Further Resources

- **Full Legal & Market Analysis:** [Read the complete guide on EUAsset →](https://euassets.net/posts/institutional-crypto-staking-in-the-eu-under-mica-dora-legal-risks-and-vendor-checklist/) (also available in DE, FR, ES, PT, PL, and IT).
- **Compare Verified Providers:** To filter and compare institutional staking infrastructure providers by jurisdiction, SLAs, audits, and verification tier (`Vendor-Declared`, `Platform-Sourced`, `Verified`), explore the B2B directory on [VendorTech](https://vendor.tech).