# Equifax 2017 Data Breach: Incident Analysis and NIST CSF 2.0 Mapping

**Project type:** Historical cybersecurity incident case study | **Focus:** Vulnerability management, incident response, security governance | **Framework:** NIST Cybersecurity Framework (CSF) 2.0

## Project overview

I developed this case study to examine the 2017 Equifax data breach and identify practical lessons for organizations responsible for protecting sensitive information. My starting point was an incident briefing covering the Apache Struts vulnerability, the scale of the exposure, the response stakeholders, and recommended security improvements. I then organized those observations into a risk-focused analysis and mapped the lessons to NIST CSF 2.0.

This is a **desk-based review of a publicly reported incident**, not an investigation conducted for Equifax. The controls below are recommendations and analytical mappings, **not controls I deployed or verified at Equifax**.

## Purpose and objectives

- Explain the role of a known, exploitable software vulnerability in a major data breach.
- Identify control gaps involving patching, monitoring, and sensitive-data protection.
- Translate lessons into practical risk treatment actions and NIST CSF 2.0 outcomes.
- Demonstrate how to communicate technical risks to security and business stakeholders.

## Incident summary

Equifax disclosed a major data breach in 2017 that exposed sensitive personal information affecting approximately **147 million consumers**, including names, Social Security numbers, dates of birth, and addresses; some individuals' driver's license information was also affected. The uploaded briefing identifies exploitation of **Apache Struts CVE-2017-5638** as a key entry point. It also highlights encrypted data movement and a certificate-monitoring issue that reduced visibility into malicious activity.

**Source note:** The original briefing describes the attackers' identities as undisclosed and mentions a theory of Chinese state sponsorship. That reflects the briefing's framing at the time; attribution should not be treated as an independently verified finding of this project. Later public developments should be evaluated against current authoritative sources if the attribution is discussed.

## My approach

1. **Review the incident briefing:** Extract the reported entry point, affected information, threat activity, and proposed actions.
2. **Identify risks:** Group the issues into vulnerability management, monitoring, access control, segmentation, and governance.
3. **Prioritize corrective actions:** Focus first on fixing known exploited vulnerabilities and improving visibility into suspicious activity.
4. **Map to NIST CSF 2.0:** Connect each recommendation to relevant framework outcomes.
5. **Document limitations:** Separate the historical facts summarized in the briefing from my own proposed controls and analysis.

## Findings and security lessons

| Area | Observation from briefing | Risk or lesson | Recommended action |
|---|---|---|---|
| Vulnerability management | Attackers exploited Apache Struts CVE-2017-5638 | Known vulnerabilities can provide an initial foothold when remediation is delayed | Inventory affected applications, apply the appropriate **Apache Struts vendor fix**, and validate remediation |
| Detection and monitoring | Briefing describes encrypted data movement and a certificate-monitoring gap | Weak inspection and monitoring can delay discovery | Monitor certificate health, inspect permitted traffic appropriately, and alert on unusual data transfers |
| Sensitive data | Personal information was exposed at large scale | Data concentration increases potential impact | Minimize retained sensitive data, apply access restrictions, and monitor access to sensitive stores |
| Access and lateral movement | Briefing recommends least privilege and network segmentation | Excessive access can increase the scope of a compromise | Restrict privileges and segment critical applications and data |
| Security governance | Briefing recommends patching protocols, training, and supply-chain risk management | Security depends on repeatable ownership and escalation | Assign control owners, set remediation deadlines, track exceptions, and review vendor risk |

**Technical correction:** The original slide recommends a “Windows security update” for CVE-2017-5638. That CVE concerns **Apache Struts**, not a Windows-specific update. The correct remediation is to identify affected Struts deployments and apply the appropriate vendor-supported fixes, then verify the result.

## NIST Cybersecurity Framework 2.0 alignment

The mappings below represent **recommended security outcomes**, not evidence of completed implementation.

| CSF 2.0 function | Relevant category / outcome | Application to the case |
|---|---|---|
| **GOVERN (GV)** | GV.RR — Roles, Responsibilities, and Authorities; GV.RM — Risk Management Strategy; GV.SC — Cybersecurity Supply Chain Risk Management | Define accountability for vulnerability remediation, escalation, and third-party security risk |
| **IDENTIFY (ID)** | ID.AM — Asset Management; ID.RA — Risk Assessment | Maintain an inventory of internet-facing applications and assess known exploited vulnerabilities |
| **PROTECT (PR)** | PR.PS — Platform Security; PR.AA — Identity Management, Authentication, and Access Control; PR.DS — Data Security | Patch vulnerable applications, enforce least privilege, and protect sensitive records |
| **DETECT (DE)** | DE.CM — Continuous Monitoring; DE.AE — Adverse Event Analysis | Monitor application and network activity, certificate status, and unusual outbound transfers |
| **RESPOND (RS)** | RS.MA — Incident Management; RS.AN — Incident Analysis; RS.MI — Incident Mitigation; RS.CO — Incident Response Reporting and Communication | Triage alerts, investigate suspected compromise, contain affected systems, and communicate findings |
| **RECOVER (RC)** | RC.RP — Incident Recovery Plan Execution; RC.CO — Incident Recovery Communication | Restore trusted operations, validate recovery, and communicate status to stakeholders |

**Framework note:** NIST CSF 2.0 describes desired cybersecurity outcomes, not a prescriptive checklist of technical controls. These category mappings are an analytical interpretation of the case study.

## Risk-based remediation roadmap (proposed)

| Priority | Recommended step | Evidence an organization should retain |
|---|---|---|
| Immediate | Identify and remediate vulnerable Apache Struts installations; assess exposure | Asset list, patch/change tickets, version verification, rescans |
| High | Review monitoring coverage, certificate management, and suspicious data transfers | Monitoring rules, certificate inventory, alert test records |
| High | Restrict sensitive-data access and segment high-value systems | Access review, network diagram, firewall change records |
| Medium | Formalize vulnerability SLAs and exception handling | Vulnerability policy, risk register, owner assignments |
| Medium | Test incident response and recovery processes | Tabletop notes, incident playbooks, recovery test results |

## Deliverables

- [Incident analysis and NIST CSF mapping](docs/incident-analysis.md)
- [Proposed risk register](docs/risk-register.md)
- [Original incident briefing (PDF)](evidence/Original_Equifax_Incident_Briefing.pdf)

## Skills demonstrated

Security incident analysis · Vulnerability management concepts · Risk assessment · NIST CSF 2.0 mapping · Remediation planning · Security documentation · Executive communication

## Evidence and limitations

The included PDF is the source briefing for this case study. It is **research evidence**, not a scan result, access log, or proof of remediation. I did not conduct an authorized penetration test, perform live scanning of Equifax systems, or participate in Equifax's incident response. No security improvements are claimed as implemented or measured by this project.

## References

- [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29)
- [NIST National Vulnerability Database — CVE-2017-5638](https://nvd.nist.gov/vuln/detail/CVE-2017-5638)
- [U.S. Government Accountability Office — Equifax cybersecurity breach reports](https://www.gao.gov/search?search_api_fulltext=Equifax%20breach)
- Original uploaded *Equifax Breach Incident Briefing (2017)*, included in `evidence/`

---
*Portfolio case study for educational and professional demonstration purposes. Not affiliated with Equifax.*
