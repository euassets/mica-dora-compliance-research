# EU Crypto Custodian Selection & Compliance Framework (MiCA & DORA, 2026)

- **Applicable Regulations:** MiCA (Regulation (EU) 2023/1114) — Art. 59, Art. 70, Art. 75; DORA (Regulation (EU) 2022/2554) — Art. 11, Art. 26, Art. 28, Art. 30; Transfer of Funds Regulation / Travel Rule (Regulation (EU) 2023/1113) — Art. 14.
- **Covered Service Line(s):** Custody
- **Full Legal & Market Analysis:** [Read the complete guide on EUAsset →](https://euassets.net/posts/how-to-choose-a-crypto-custodian-in-the-eu-2026-avoiding-mica-dora-traps/)

---

## 1. Vendor Due Diligence & RFP Questionnaire

| Domain / Risk Area | Mandatory Question for Vendor | Regulatory Anchor | Required Evidence (Proof) |
| :--- | :--- | :--- | :--- |
| **CASP Licensing Status** | Does the provider hold an active CASP authorisation for the custody and administration of crypto-assets on behalf of clients following the end of the MiCA transitional period (1 July 2026)? | MiCA Art. 59, Art. 75 | Extract from the official ESMA register showing active status and the scope of authorised services |
| **Asset Segregation** | How is the legal and technical separation of client crypto-assets from the custodian's own assets enforced? | MiCA Art. 70 | Asset segregation policy, on-chain address architecture diagram, and external auditor's attestation |
| **Bankruptcy Remoteness** | What legal and operational mechanisms protect institutional client assets in the event of the custodian's or sub-custodian's insolvency? | MiCA Art. 70 | Legal Opinion under the jurisdiction of incorporation and standard custody agreement terms |
| **ICT Third-Party Risk Management** | Has the custodian (as well as its cloud hosting, node, and RPC providers) been assessed as a critical or important ICT third-party service provider? | DORA Art. 28 | Chain of ICT third-party providers register and third-party risk assessment report |
| **Contractual Guarantees & Audit Rights** | Does the master agreement include mandatory provisions on audit rights, EU/EEA data residency, and incident notification timelines? | DORA Art. 30 | Draft agreement / SLA incorporating a dedicated DORA Addendum |
| **Exit & Transition Strategy** | Is there a documented exit plan covering key/asset migration and full transaction history export upon contract termination or licence withdrawal? | DORA Art. 30 | Exit & Transition Plan specifying migration timelines and standardised data export formats |
| **Business Continuity (BCP/DRP)** | What are the target infrastructure availability metrics (SLA uptime), RTO/RPO, and how is node failover redundancy structured? | DORA Art. 11 | Latest Disaster Recovery Plan (DRP) test report and SLA parameters (≥ 99.95%) |
| **Threat-Led Penetration Testing (TLPT)** | Does the provider perform regular operational resilience testing based on threat-intelligence modelling? | DORA Art. 26 | Certificate or executive summary report covering penetration testing and TLPT results |
| **Travel Rule & Wallet Verification** | Does the custodian support automated collection and transmission of originator/beneficiary data, as well as cryptographic ownership verification for self-hosted wallets? | Regulation (EU) 2023/1113 Art. 14 | Travel Rule integration specification (protocol/API) and workflow for transfers of EUR 1,000 and above |
| **Transaction Screening & Sanctions Compliance (KYT/AML)** | Is pre-transaction (real-time) KYT screening performed against EU sanctions lists, mixers, and high-risk exposures prior to crediting funds? | EU AML / Sanctions & MiCA Custodial Governance | KYT monitoring policy, list of analytics engines used, and escalation matrix |

---

## 2. Contractual & SLA Compliance Checklist

- [ ] The agreement explicitly states the custodian's active CASP authorisation number under MiCA Art. 75 and obliges the provider to immediately notify the client of any change in regulatory status.
- [ ] Strict legal and technical segregation of client assets (MiCA Art. 70) is mandated, with an explicit prohibition on rehypothecation without the client's prior written consent.
- [ ] A mandatory DORA Art. 30 Addendum is attached, granting unrestricted audit and inspection rights to the client and its competent supervisory authorities.
- [ ] EU/EEA data residency guarantees and a complete register of sub-processors / ICT subcontractors (DORA Art. 28) are contractually documented.
- [ ] Strict notification windows for cyber incidents and operational disruptions are defined in alignment with DORA reporting standards.
- [ ] Business continuity targets (DORA Art. 11) are agreed upon: minimum 99.95% uptime, multi-provider node failover redundancy, and defined RTO/RPO thresholds.
- [ ] An executable Exit Plan (DORA Art. 30) preventing vendor lock-in is approved, guaranteeing the orderly transfer of assets and full export of transaction ledgers.
- [ ] Travel Rule compliance procedures (Regulation (EU) 2023/1113 Art. 14) are defined, covering self-hosted wallet verification for transfers ≥ EUR 1,000 and handling of incomplete incoming transfers.
- [ ] The custodian is contractually required to deliver periodic reports on DRP testing and security/TLPT assessments (DORA Art. 26).

---

## 3. Shared Responsibility Matrix (Institution vs. Vendor)

| Control Area | Institutional Buyer (Bank / Fund / Treasury) | Infrastructure Vendor / CASP (Custodian) | Shared |
| :--- | :---: | :---: | :---: |
| ESMA Register Authorisation Check (MiCA Art. 59 / 75) | Pre-onboarding verification and ongoing monitoring | Maintaining active authorisation and notifying of changes | — |
| Segregation & Safekeeping of Keys/Assets (MiCA Art. 70) | — | Technical and legal asset segregation | — |
| ICT Subcontractor Risk Management (DORA Art. 28) | Assesses custodian as a critical ICT third-party provider | Manages risks of cloud, RPC, and sub-custodian providers | Exchange of risk reports and registers |
| Business Continuity & SLA (DORA Art. 11) | Integrates custodian SLA into internal BCP/DRP | Ensures uptime, failover, and DRP testing | Joint recovery exercises |
| Threat-Led Penetration Testing / TLPT (DORA Art. 26) | — | Conducts TLPT on infrastructure and shares executive summary | — |
| Exit Plan Execution (DORA Art. 30) | Prepares alternative provider and fallback accounts | Executes asset migration and ledger data export | Alignment of migration schedule |
| Travel Rule Compliance (Reg. (EU) 2023/1113 Art. 14) | Supplies accurate originator/beneficiary and trade data | Validates self-hosted wallets and transmits/receives payloads | Exception and hold resolution |
| KYT/AML & Sanctions Screening | Defines internal risk appetite policy and thresholds | Runs real-time pre-transaction address screening | Escalation of flagged transactions |

---

## Next Steps & Further Resources

- **Full Guide on EUAsset:** [How to Choose a Crypto Custodian in the EU (2026): Avoiding MiCA & DORA Traps](https://euassets.net/posts/how-to-choose-a-crypto-custodian-in-the-eu-2026-avoiding-mica-dora-traps/) *(also available in DE, FR, ES, PT, PL, and IT)*.
- **Compare Verified Providers:** Rather than cross-checking ESMA registers and DORA requirements manually across dozens of vendors, use the [VendorTech](https://vendor.tech) digital asset infrastructure directory to filter verified EU custodians by jurisdiction, licensing status, and architectural parameters.