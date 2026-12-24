# Institutional Crypto Yield Compliance & RFP Framework (EU 2026)

- **Applicable Regulations:** MiCA (Art. 40, 66, 70), DORA (Art. 30), AIFMD (Art. 4), MiFID II (Art. 4)
- **Covered Service Line(s):** Yield
- **Full Legal & Market Analysis:** [Read the complete guide on EUAsset →](https://euassets.net/posts/institutional-crypto-yield-eu-2026-mica-aifmd-dora/)

## 1. Vendor Due Diligence & RFP Questionnaire

| Domain / Risk Area | Mandatory Question for Vendor | Regulatory Anchor | Required Evidence (Proof) |
| :--- | :--- | :--- | :--- |
| Lending & Borrowing Segregation | Are yield and lending offerings legally and operationally segregated from licensed CASP services (custody, execution)? | MiCA Art. 66, Art. 70 | Separate contract schedules, distinct disclaimers, regulatory perimeter memo |
| APY Origin & Economic Substance | What is the transparent breakdown of yield (APY) sources, and does it avoid reliance on retrospective holding bonuses? | MiCA Art. 40 | Yield-source breakdown, substance-over-form economic review |
| ART/EMT Interest Prohibition | Are "yield wrappers," cashback, or duration-based rewards tied to asset-referenced or e-money tokens excluded? | MiCA Art. 40 | Legal opinion on interest-ban circumvention, product specification |
| ICT Subcontractor Register | Is a complete register of critical ICT subcontractors (oracles, bridges, liquidity aggregators, cloud) provided along with replacement rules? | DORA Art. 30 | Current subcontractor inventory, restriction on unilateral replacement without notice |
| Audit & Inspection Rights | Does the contract grant the buyer rights to inspect code, SLAs, and incident logs without refusal based on "proprietary secrecy"? | DORA Art. 30 | Audit clause, access protocol for logs and incident reports |
| Emergency Exit & RTO | Has the emergency withdrawal procedure been tested under protocol halt or stress scenarios with a defined RTO? | DORA Art. 30 | Minimal-tranche withdrawal test record, target RTO specification |
| Key Management & Multisig | Are segregated addresses and institutional multisig participation enforced without delegating signing rights to unaudited external contracts? | DORA Art. 30, MiCA Art. 70 | Signing governance diagram, segregated wallet addresses, smart-contract audit report |
| Reclassification Risk (Vaults/Pools) | Are client funds pooled into shared vaults with active rebalancing that could trigger fund-manager or investment-firm licensing? | AIFMD Art. 4, MiFID II Art. 4 | Vault/pool architecture, proof of AIFM/MiFID II authorization or formal exemption memo |
| No-Rehypothecation Covenant | Is rehypothecation of deposited assets for margin positions or external loans explicitly prohibited? | MiCA Art. 70 | Explicit no-rehypothecation clause in master mandate, insolvency segregation legal analysis |
| Daily Balance Attestation | Is daily proof of balances maintained across segregated on-chain addresses? | MiCA Art. 70 | Attestation exports/verifiers, custody-to-ledger reconciliation procedure |
| Counterparty Concentration Limits | Are hard exposure limits enforced per counterparty and per underlying protocol? | MiCA Art. 70 | Risk-limit policy, concentration-threshold alert rules |
| Supervisory Status Transparency | Is the "perception gap" eliminated so clients do not assume unregulated yield is covered by CASP supervision? | MiCA Art. 66 | Compliance-approved UI and contractual disclosures |

## 2. Contractual & SLA Compliance Checklist

- [ ] Explicitly separate regulated CASP services from yield/lending programs via distinct contract schedules and disclaimers (MiCA Art. 66).
- [ ] Document a legal memorandum identifying the governing regime (MiCA, national banking/credit law, or applicable exemptions).
- [ ] Include covenants prohibiting yield structures that circumvent interest or duration-based reward restrictions on ARTs and EMTs (MiCA Art. 40).
- [ ] Enforce a strict no-rehypothecation clause covering client assets across collateral and financing chains.
- [ ] Attach a DORA addendum (Art. 30) containing an up-to-date register of critical ICT subcontractors (oracles, bridges, cloud infrastructure).
- [ ] Secure contractual audit rights covering SLAs, incident logs, and critical components without arbitrary refusal.
- [ ] Align availability metrics and target Recovery Time Objectives (RTO), including protocol-halt contingencies.
- [ ] Define emergency exit mechanics and validate them via a sandbox pilot test before scaling allocations.
- [ ] Codify key management and address segregation rules with institutional multisig participation (MiCA Art. 70).
- [ ] Set counterparty and protocol concentration limits alongside notification triggers for risk-perimeter changes (AIFMD Art. 4 / MiFID II Art. 4).

## 3. Shared Responsibility Matrix (Institution vs. Vendor)

| Risk / Control Area | Institutional Buyer | Infrastructure Vendor / CASP | Shared |
| :--- | :--- | :--- | :--- |
| Mandate perimeter definition (treasury, fund, client assets) | Yes | — | — |
| Legal segregation of CASP services and yield products in contracts | — | — | Yes |
| Substance-over-form APY review and MiCA Art. 40 circumvention check | — | — | Yes |
| Maintenance of oracle, bridge, and cloud subcontractor register | — | Yes | — |
| Provision of audit rights, SLAs, and incident reports (DORA Art. 30) | — | Yes | — |
| Enforcement of concentration limits across counterparties and protocols | Yes | — | — |
| No-rehypothecation compliance and address segregation / multisig controls | — | Yes | — |
| Sandbox emergency-exit test execution and RTO sign-off | — | — | Yes |
| AIFMD / MiFID II reclassification assessment for active rebalancing | — | — | Yes |

## Next Steps & Further Resources

- For the full regulatory analysis and selection workflow, read [Institutional Crypto Yield in the EU (2026): Navigating MiCA, AIFMD & DORA Traps](https://euassets.net/posts/institutional-crypto-yield-eu-2026-mica-aifmd-dora/) on EUAsset (articles are also available in DE, FR, ES, PT, PL, and IT).
- For initial vendor screening by EU jurisdiction, supported assets, and document verification tier, explore the [VendorTech](https://vendor.tech) provider directory (including the yield vertical and open RFP/tender workflow for institutions).