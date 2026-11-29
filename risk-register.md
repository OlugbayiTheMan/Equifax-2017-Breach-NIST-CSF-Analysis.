# Proposed Risk Register — Equifax Breach Lessons

This is an **illustrative risk register** derived from a historical case study, not an actual Equifax risk register. Ratings are qualitative judgments for learning purposes, not measured organizational risk scores.

| ID | Risk scenario | Illustrative priority | NIST CSF 2.0 | Proposed mitigation | Validation evidence |
|---|---|---|---|---|---|
| R-01 | Unpatched internet-facing application exploited | Critical | ID.RA, PR.PS | Prioritized patching and verification | Inventory, change record, fixed version, reassessment |
| R-02 | Weak monitoring of suspicious data transfers | High | DE.CM, DE.AE | Improve logging, alerting, certificate oversight | Alert tests, coverage review, certificate inventory |
| R-03 | Excessive access to sensitive records | High | PR.AA, PR.DS | Least privilege, access reviews, data controls | Access approvals, review sign-offs |
| R-04 | Flat network increases potential movement | High | PR.PS, PR.AA | Segment high-value services and restrict paths | Network diagram, firewall test results |
| R-05 | Unclear vulnerability remediation ownership | High | GV.RR, GV.RM | Define owners, SLAs, exceptions, escalation | Policy, ticket ownership, exception records |
| R-06 | Response and recovery plans not validated | Medium | RS.MA, RC.RP | Conduct tabletop and recovery tests | Exercise report, recovery test results |
