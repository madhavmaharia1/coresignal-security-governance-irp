# CoreSignal Pty Ltd — Security Master Plan (SMP) & Incident Response Plan (IRP)

Enterprise information security governance, quantitative risk assessment, and incident response framework developed for **CoreSignal Pty Ltd**, an Australian oil and gas monitoring software provider (`SensorDrill`, `MeasureMe`) and seismic data processor (`Shake & Quake`) safeguarding **$130M+ in projected R&D intellectual property**[cite: 94].

---

## Repository Contents

* **`coresignal_security_master_plan_irp_v3.docx`** — Complete Security Master Plan (v1.0) and operational Incident Response Plan (Appendix A)[cite: 94].

---

## Key Contributions & Role (CIO / Chief Security Officer)

Acting as **Chief Information Officer (CIO) / Chief Security Officer (CSO)**, I led the technical architecture, risk quantification, and incident response design across the following areas:

* **Logical & Technical Threat Analysis:** Evaluated attack surfaces across Sales/Legal, IT Infrastructure, and R&D (unpatched OS/Linux systems, flat network topology, unencrypted data at rest/in transit, and double-extortion ransomware)[cite: 94].
* **Threat–Vulnerability–Asset (TVA) Risk Assessment:**
  * Prioritized critical IT assets using weighted business criteria (Market Share, Revenue Impact, Replacement Cost, Client Trust)[cite: 94].
  * Ranked threat agents via quantitative risk scoring ($\text{Impact} \times \text{Likelihood} \times \text{Probability of Loss}$)[cite: 94].
  * Built **Current-State vs. Proposed-State TVA Matrices** mapping existing controls (`S1–S6`) to upgraded safeguards (`S1–S9`: EDR, IDS/IPS, MFA, AES-256/TLS 1.3, DLP, network segmentation, and air-gapped 3-2-1 backups)[cite: 94].
* **Quantitative Cost–Benefit Analysis (CBA):** Calculated Single Loss Expectancy (SLE), Annualised Rate of Occurrence (ARO), Annualised Loss Expectancy (ALE), and net control ROI ($\text{CBA} = \text{ALE}_{\text{prior}} - \text{ALE}_{\text{post}} - \text{ACS}$) across seven high-priority threat scenarios[cite: 94].
* **Risk Treatment & Phased Roadmap:** Mapped controls across Avoidance, Transference, Mitigation, and Acceptance into a 4-phase implementation roadmap (0–3 months through ongoing governance)[cite: 94].
* **Incident Response Plan (IRP) & Ransomware Playbook:** Authored technical containment, eradication, and recovery workflows for a simulated **LockBit ransomware attack exploiting `CVE-2025-21298` (Windows OLE)**, including forensic preservation, Kerberos/credential resets, and regulatory escalation[cite: 94].

---

## Frameworks & Regulatory Alignment

* **CIA Triad** (Confidentiality, Integrity, Availability)[cite: 94]
* **ACSC Essential Eight** & Essential Eight Maturity Model[cite: 94]
* **Australian Privacy Act 1988** & **Notifiable Data Breaches (NDB) Scheme** (OAIC 30-day reporting workflow)[cite: 94]
* **Corporations Act 2001 (Cth)** & **Surveillance Devices Act 1998 (WA)**[cite: 94]

---

## Tools & Methodologies

`TVA Risk Methodology` · `Quantitative CBA (SLE / ARO / ALE)` · `ACSC Essential Eight` · `Incident Response Lifecycle` · `Network Segmentation & DLP Design`
