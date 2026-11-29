# Incident Analysis: Equifax Data Breach (2017)

## Scope

This document expands the uploaded five-page briefing into a structured cybersecurity case study. The briefing supplies the incident narrative and recommendations; the NIST CSF 2.0 mappings and risk treatment plan are my analysis. No primary forensic artifacts were provided.

## Reported incident

The briefing describes exploitation of Apache Struts CVE-2017-5638 and exposure of personal information relating to approximately 147 million consumers. The reported information included names, Social Security numbers, birth dates, addresses, and some driver's license numbers. It also discusses encrypted data movement and a certificate issue that reduced monitoring effectiveness.

## Threat actors and response stakeholders

The source briefing describes uncertainty around attribution and names Mandiant and several U.S. agencies in its stakeholder overview. The briefing does not provide detailed evidence of the roles performed by each named organization. This case study does not independently establish attacker identity or individual agency responsibilities.

## Analysis by security lifecycle

### 1. Governance and asset awareness

An organization cannot reliably remediate exposed software without knowing which systems run it, who owns those systems, and what data they process. I would prioritize an accurate application inventory, clear patch ownership, and risk-based escalation for overdue fixes. **NIST CSF:** GV.RR, GV.RM, ID.AM, ID.RA.

### 2. Protection and prevention

The exploited software vulnerability illustrates why patch verification is as important as patch planning. Least privilege, segmentation, and sensitive-data controls reduce the potential impact of an initial compromise. **NIST CSF:** PR.PS, PR.AA, PR.DS.

### 3. Detection and analysis

The briefing highlights encrypted data movement and a certificate-monitoring issue. I would review whether monitoring provides useful coverage for application activity, outbound transfers, certificate status, and suspicious access patterns while respecting legal and privacy constraints. **NIST CSF:** DE.CM, DE.AE.

### 4. Response and recovery

A mature response process should define who investigates, who can isolate affected systems, how evidence is preserved, and how stakeholders are informed. Recovery should include verification that vulnerabilities have been addressed before normal operations resume. **NIST CSF:** RS.MA, RS.AN, RS.MI, RS.CO, RC.RP, RC.CO.

## Recommendations

1. Maintain an authoritative inventory of externally reachable applications and software components.
2. Establish a time-bound remediation process for actively exploited and high-risk vulnerabilities.
3. Verify fixes through version checks and appropriate reassessment rather than assuming closure.
4. Monitor certificates, security telemetry, and unusual data access or transfer patterns.
5. Apply least privilege and segmentation to protect sensitive data stores.
6. Practice incident response and recovery procedures, documenting decisions and lessons learned.

## Important distinctions

- **Source-based:** Incident summary, reported Apache Struts exploitation, types of data exposed, certificate issue, and broad recommendations.
- **Analytical additions:** NIST CSF 2.0 mapping, risk prioritization, evidence expectations, and proposed control roadmap.
- **Not claimed:** Direct investigation, forensic access, confirmed implementation, or measured security improvement at Equifax.

The briefing's reference to a “Windows security update” for CVE-2017-5638 is a technical mismatch. CVE-2017-5638 relates to Apache Struts, so remediation should target affected Apache Struts installations.
