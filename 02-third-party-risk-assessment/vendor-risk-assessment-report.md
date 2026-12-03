# VENDOR RISK ASSESSMENT REPORT

**Organization:** ABC Commercial Bank  
**Vendor:** CloudServe Solutions  
**Document Reference:** TPRM-VRA-001  
**Version:** 1.0  
**Assessment Date:** December 3, 2026  
**Assessment Stage:** Pre-Contract Due Diligence  
**Vendor Criticality:** High  
**Document Classification:** Internal – Confidential  
**Prepared By:** Third-Party Risk Assessment Team  
**Document Status:** Draft – Management Decision Required  

---

## MANAGEMENT DECISION BRIEF

### Decision Requested

Management is requested to defer final approval of CloudServe Solutions until the mandatory pre-contract remediation requirements identified in this assessment have been completed and independently reviewed by ABC Commercial Bank.

The vendor should remain under consideration, but the proposed relationship should not proceed to final contract approval while the identified approval conditions remain outstanding.

### Assessment at a Glance

| Assessment Indicator | Result |
|---|---|
| Vendor | CloudServe Solutions |
| Proposed Service | Cloud Hosting and Data Processing |
| Vendor Criticality | High |
| Total Risks Identified | 12 |
| Critical Inherent Risks | 4 |
| High Inherent Risks | 7 |
| Medium Inherent Risks | 1 |
| Mitigation Actions | 11 |
| Avoidance Decisions | 1 |
| Remediation Actions Not Started | 12 |
| Independent Assurance | Not Provided |
| Overall Risk Position | Elevated – Remediation Required |
| Recommended Decision | Defer Final Approval |

### Principal Management Concerns

1. Four Critical inherent risks have been identified, including privileged access monitoring, periodic access reviews, vulnerability remediation, and subcontractor transparency.
2. The vendor has not provided a subcontractor inventory, preventing the bank from establishing the full extent of fourth-party exposure.
3. Independent security assurance has not been provided to support validation of the vendor's security control environment.
4. Several important security controls have been described by the vendor, but supporting evidence is incomplete or has not been independently verified.
5. All 12 remediation actions remain Not Started.

### Management Recommendation

ABC Commercial Bank should defer final approval until five pre-contract remediation actions have been completed and accepted.

Seven additional actions must be completed before production access or the transfer of sensitive banking information is permitted.

No residual risk should be accepted solely on the basis of planned remediation or vendor assurances.

---

## 1. EXECUTIVE SUMMARY

ABC Commercial Bank conducted a simulated third-party cybersecurity risk assessment of CloudServe Solutions, a prospective cloud hosting and data-processing provider.

The proposed relationship involves the storage and processing of sensitive banking information, including customer Personally Identifiable Information (PII) and financial account data. The vendor may also require authorized connectivity to bank systems to support the delivery of its services.

Given the sensitivity of the information involved, the vendor's anticipated system connectivity, and the potential operational consequences of a security incident, CloudServe Solutions has been classified as a High-Criticality Vendor.

The assessment evaluated the vendor's cybersecurity governance, identity and access management, data protection, vulnerability management, security monitoring, incident response, business continuity, subcontractor management, and independent security assurance.

A total of 12 cybersecurity risks and 12 corresponding control gaps were identified and documented.

The assessment produced the following inherent risk distribution:

- 4 Critical risks.
- 7 High risks.
- 1 Medium risk.

The risk register records estimated residual scores ranging from 3 to 10. These scores represent projected outcomes following the proposed treatment activities and have not yet been validated through completed remediation.

The assessment also identified two particularly important limitations:

- No subcontractor inventory was provided.
- No independent security assurance report was provided.

The completed risk treatment plan assigned 11 risks to Mitigate and one risk, RISK-006, to Avoid Until Resolved. All 12 corresponding remediation actions are currently recorded as Not Started.

The five actions required before contract approval are:

- ACT-004: Incident response exercise.
- ACT-006: Subcontractor inventory and approval.
- ACT-008: Independent security assurance.
- ACT-009: Data retention and secure disposal.
- ACT-010: Security policy governance validation.

The remaining seven actions must be completed before production access.

**Overall conclusion:** CloudServe Solutions has not yet demonstrated sufficient evidence of control effectiveness to support unconditional vendor approval. ABC Commercial Bank should defer final approval until the mandatory pre-contract requirements have been satisfied, documented, and reviewed.

## 2. ASSESSMENT BACKGROUND AND BUSINESS CONTEXT

### 2.1 Business Context

ABC Commercial Bank is evaluating CloudServe Solutions as a potential provider of cloud hosting and data-processing services.

The proposed arrangement is intended to support the bank's technology and information-processing requirements.

Although cloud outsourcing may offer scalability, flexibility, and operational efficiencies, it introduces additional cybersecurity and third-party dependency risks.

The bank must ensure that external service providers protect its information to an acceptable standard and operate within the security requirements established by the bank.

The potential exposure includes:

- Unauthorized access to customer information.
- Compromise of vendor or bank-connected systems.
- Exposure of sensitive financial records.
- Data loss or unauthorized modification.
- Disruption of services supporting banking operations.
- Security weaknesses introduced through subcontractors.
- Failure to meet contractual, privacy, or applicable regulatory obligations.

### 2.2 Purpose of the Assessment

The assessment was undertaken to determine whether CloudServe Solutions demonstrates an acceptable cybersecurity risk position for the proposed relationship.

The assessment aims to:

1. Identify and evaluate relevant third-party cybersecurity risks.
2. Examine the vendor's documented security practices and available supporting evidence.
3. Identify control deficiencies and potential business consequences.
4. Evaluate inherent and estimated residual risk.
5. Establish risk treatment actions and accountability.
6. Define conditions for vendor approval and production access.
7. Provide management with a documented risk-based recommendation.

## 3. ASSESSMENT SCOPE AND METHODOLOGY

### 3.1 Scope

The assessment covered the cybersecurity risks associated with the proposed cloud hosting and data-processing relationship.

Areas examined included:

| Assessment Area | Focus |
|---|---|
| Identity and Access Management | User access, privileged access, and periodic reviews |
| Security Monitoring | Logging, monitoring, alerting, and investigation |
| Vulnerability Management | Vulnerability identification and remediation |
| Incident Response | Incident coordination, notification, and testing |
| Business Continuity | Backup, recovery, and restoration testing |
| Third-Party Management | Subcontractor identification and oversight |
| Independent Assurance | External validation of security controls |
| Data Governance | Retention, deletion, and secure disposal |
| Security Governance | Policy ownership, approval, and review |
| Data Protection | Encryption at rest and in transit |

### 3.2 Out of Scope

The assessment did not include:

- Physical penetration testing of vendor infrastructure.
- Direct technical exploitation of CloudServe systems.
- An independent certification or audit of the vendor.
- A full assessment of ABC Commercial Bank's internal infrastructure outside the proposed vendor relationship.

### 3.3 Assessment Methodology

A structured risk-based approach was applied using the following activities:

1. Vendor identification and criticality classification.
2. Security due diligence and evidence review.
3. Cybersecurity risk identification.
4. Inherent risk assessment.
5. Control gap analysis.
6. Risk treatment planning.
7. Residual risk estimation.
8. Vendor approval recommendation.

### 3.4 Risk Scoring Method

Risk was evaluated using a 5 × 5 likelihood and impact matrix.

**Risk Score = Likelihood × Impact**

| Score | Risk Classification |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

Inherent risk represents the exposure before considering the effect of existing security controls.

Residual risk represents the estimated exposure after the planned treatment activities are considered.

For management reporting purposes, the residual scores in the risk register are treated as projected outcomes, not verified post-remediation results.

A risk may only be considered remediated or closed after the relevant action has been completed, evidence has been reviewed, and the effectiveness of the control has been validated.

### 3.5 Framework Alignment

The assessment was informed by:

**NIST Cybersecurity Framework 2.0**

Used to organize cybersecurity governance, identification, protection, detection, response, and recovery considerations.

**NIST SP 800-161 Rev. 1**

Used to guide cybersecurity supply-chain risk management and third-party risk considerations.

**ISO/IEC 27001:2022**

Used as a reference for information security management, supplier relationships, access control, data protection, and relevant security controls.

Framework references provide assessment guidance and do not establish formal compliance or certification.

## 4. VENDOR PROFILE AND CRITICALITY

### 4.1 Vendor Overview

| Attribute | Assessment Detail |
|---|---|
| Vendor | CloudServe Solutions |
| Vendor Category | Cloud Service Provider |
| Service | Cloud Hosting and Data Processing |
| Industry | Financial Services – Proposed Supplier |
| Relationship Status | Proposed / Pre-Contract |
| Data Access | Customer PII and Financial Account Information |
| Vendor Criticality | High |
| Assessment Type | Third-Party Cybersecurity Risk Assessment |

### 4.2 Criticality Rationale

CloudServe Solutions is classified as High Criticality because of the sensitivity of the information involved and the potential dependency of banking operations on the proposed services.

The relationship may affect:

- Confidentiality of customer and financial information.
- Integrity of bank data and processing activities.
- Availability of services supporting banking operations.
- Security of bank-connected systems.
- The bank's ability to maintain regulatory and contractual obligations.

The proposed relationship therefore requires enhanced due diligence, documented approval conditions, and ongoing risk oversight.

## 5. OVERALL ASSESSMENT RESULTS

### 5.1 Inherent Risk Distribution

The assessment identified 12 risks.

| Inherent Risk Rating | Number of Risks |
|---|---:|
| Critical | 4 |
| High | 7 |
| Medium | 1 |
| Low | 0 |
| **Total** | **12** |

The concentration of Critical and High inherent risks indicates that the proposed relationship presents material cybersecurity exposure before the effectiveness of existing and proposed controls is established.

### 5.2 Estimated Residual Risk Distribution

The risk register records the following projected residual ratings:

| Estimated Residual Rating | Number of Risks |
|---|---:|
| Critical | 0 |
| High | 9 |
| Medium | 2 |
| Low | 1 |
| **Total** | **12** |

These figures represent estimated post-treatment outcomes. They must not be interpreted as the bank's verified current risk position because all remediation actions remain Not Started.

The continued presence of nine projected High residual risks also demonstrates that remediation alone may not eliminate the need for ongoing oversight and formal risk decisions.

### 5.3 Risk Treatment Distribution

| Treatment Decision | Number of Risks |
|---|---:|
| Mitigate | 11 |
| Avoid Until Resolved | 1 |
| **Total** | **12** |

RISK-006 is assigned Avoid Until Resolved because the absence of a subcontractor inventory prevents the bank from adequately understanding the relevant fourth-party exposure.

### 5.4 Remediation Status

All 12 treatment actions are currently recorded as Not Started.

This means the bank must treat the identified risks as open and ensure that remediation evidence is obtained and reviewed before the applicable approval gates are passed.

## 6. KEY FINDINGS AND MANAGEMENT IMPLICATIONS

### Finding 1: Privileged Access Monitoring

**Reference:** GAP-001 / RISK-001  
**Inherent Risk:** Critical – 20  
**Estimated Residual Risk:** High – 10  
**Priority:** Critical

The vendor reports privileged access monitoring practices, but supporting evidence is incomplete.

The bank cannot yet verify that privileged activities are consistently logged, monitored, reviewed, and investigated.

**Business implication:** Unauthorized privileged activity could remain undetected, potentially exposing sensitive customer information or affecting critical banking systems.

**Required action:** ACT-001 – Implement comprehensive privileged activity logging, monitoring alerts, and documented periodic reviews.

**Approval condition:** Complete before production access.

### Finding 2: Periodic Access Reviews

**Reference:** GAP-002 / RISK-002  
**Inherent Risk:** Critical – 20  
**Estimated Residual Risk:** High – 10  
**Priority:** High

Access review records are incomplete, preventing the bank from confirming that vendor user permissions are periodically reviewed and inappropriate access is removed.

**Business implication:** Excessive or outdated permissions could increase the likelihood of unauthorized access to customer PII, financial records, and banking systems.

**Required action:** ACT-002 – Establish periodic access reviews and documented approval and removal procedures.

**Approval condition:** Complete before production access.

### Finding 3: Vulnerability Remediation

**Reference:** GAP-003 / RISK-003  
**Inherent Risk:** Critical – 20  
**Estimated Residual Risk:** High – 10  
**Priority:** High

The vendor reports vulnerability management practices, but evidence of remediation timelines and closure is incomplete.

**Business implication:** Unresolved vulnerabilities could be exploited to compromise vendor systems or information processed for the bank.

**Required action:** ACT-003 – Define vulnerability severity ratings, remediation deadlines, overdue escalation, and reporting procedures.

**Approval condition:** Complete before production access.

### Finding 4: Incident Response Exercises

**Reference:** GAP-004 / RISK-004  
**Inherent Risk:** High – 15  
**Estimated Residual Risk:** High – 10  
**Priority:** High

Evidence demonstrating the effectiveness of the vendor's incident response exercises is incomplete.

**Business implication:** Poor coordination or delayed incident response could increase the duration and impact of a security incident.

**Required action:** ACT-004 – Complete a joint incident response exercise covering cloud service compromise, customer data exposure, and incident notification.

**Approval condition:** Complete before contract approval.

### Finding 5: Backup and Recovery Testing

**Reference:** GAP-005 / RISK-005  
**Inherent Risk:** High – 15  
**Estimated Residual Risk:** High – 10  
**Priority:** High

The vendor reports backup and recovery arrangements, but successful restoration testing has not been sufficiently demonstrated.

**Business implication:** Failure to restore critical services or information could result in prolonged banking service interruption, data loss, and financial consequences.

**Required action:** ACT-005 – Conduct documented backup restoration tests against agreed recovery time and recovery point objectives.

**Approval condition:** Complete before production access.

### Finding 6: Subcontractor Inventory

**Reference:** GAP-006 / RISK-006  
**Inherent Risk:** Critical – 20  
**Estimated Residual Risk:** Medium – 5  
**Priority:** Critical

No subcontractor inventory was provided.

The bank cannot identify all subcontractors involved in delivering the proposed service or determine whether they may access, store, or process bank information.

**Business implication:** Undisclosed subcontractors could introduce uncontrolled access, supply-chain compromise, privacy exposure, and contractual or regulatory concerns.

**Required action:** ACT-006 – Provide a complete subcontractor inventory and obtain bank approval for relevant subcontractors before bank information is shared.

**Treatment decision:** Avoid Until Resolved.

**Approval condition:** Must be resolved before contract approval. The bank must verify the completeness of the inventory and approve relevant subcontractors.

### Finding 7: Subcontractor Due Diligence

**Reference:** GAP-007 / RISK-007  
**Inherent Risk:** High – 15  
**Estimated Residual Risk:** High – 10  
**Priority:** High

Evidence of subcontractor due diligence and ongoing monitoring is incomplete.

**Business implication:** A subcontractor with inadequate security controls could compromise vendor services or expose sensitive bank information.

**Required action:** ACT-007 – Complete risk-based subcontractor due diligence and establish ongoing monitoring requirements.

**Approval condition:** Complete before production access, following resolution of the subcontractor inventory requirement.

### Finding 8: Independent Security Assurance

**Reference:** GAP-008 / RISK-008  
**Inherent Risk:** High – 12  
**Estimated Residual Risk:** Medium – 8  
**Priority:** High

An independent security assurance report was not provided.

The bank currently lacks independent assurance evidence to validate the design and operating effectiveness of relevant vendor controls.

**Business implication:** The bank may enter into a relationship without sufficient independent evidence of the vendor's security control environment.

**Required action:** ACT-008 – Provide a current SOC 2 Type II report or equivalent independent assurance evidence, including scope, reporting period, exceptions, and remediation plans.

**Approval condition:** Complete before contract approval.

### Finding 9: Data Retention and Secure Disposal

**Reference:** GAP-009 / RISK-009  
**Inherent Risk:** High – 15  
**Estimated Residual Risk:** High – 10  
**Priority:** High

Evidence supporting the vendor's data retention and secure disposal practices is incomplete.

**Business implication:** Bank information could be retained beyond approved periods or remain accessible after the business relationship ends.

**Required action:** ACT-009 – Document retention periods, secure deletion procedures, and contractual data return and disposal requirements.

**Approval condition:** Complete before contract approval.

### Finding 10: Security Policy Governance

**Reference:** GAP-010 / RISK-010  
**Inherent Risk:** Medium – 6  
**Estimated Residual Risk:** Low – 3  
**Priority:** Medium

A vendor security policy document was received, but approval, ownership, review dates, and communication arrangements require validation.

**Business implication:** Outdated or inadequately governed security policies could result in inconsistent security practices and unclear accountability.

**Required action:** ACT-010 – Validate information security policy approval, ownership, review dates, and communication to personnel.

**Approval condition:** Complete before contract approval.

### Finding 11: Encryption at Rest

**Reference:** GAP-011 / RISK-011  
**Inherent Risk:** High – 15  
**Estimated Residual Risk:** High – 10  
**Priority:** High

Encryption evidence was received, but the actual configuration and key management arrangements have not been verified.

**Business implication:** Inadequate encryption could increase the impact of unauthorized access to stored customer or financial information.

**Required action:** ACT-011 – Verify encryption coverage across relevant storage environments and review encryption key management arrangements.

**Approval condition:** Complete before production access.

### Finding 12: Encryption in Transit

**Reference:** GAP-012 / RISK-012  
**Inherent Risk:** High – 15  
**Estimated Residual Risk:** High – 10  
**Priority:** High

Encryption evidence was received, but the configuration across relevant transmission paths and system integrations has not been verified.

**Business implication:** Weak or inconsistent transmission protection could expose sensitive information to interception or unauthorized modification.

**Required action:** ACT-012 – Verify encryption across relevant transmission paths, including APIs, administrative connections, and system integrations.

**Approval condition:** Complete before production access.

## 7. CONSOLIDATED RISK REGISTER SUMMARY

The following table provides management with a consolidated view of the 12 identified risks.

| Risk ID | Risk Area | Inherent Score | Inherent Rating | Estimated Residual Score | Estimated Residual Rating |
|---|---|---:|---|---:|---|
| RISK-001 | Privileged access monitoring | 20 | Critical | 10 | High |
| RISK-002 | Periodic access reviews | 20 | Critical | 10 | High |
| RISK-003 | Vulnerability remediation | 20 | Critical | 10 | High |
| RISK-004 | Incident response exercises | 15 | High | 10 | High |
| RISK-005 | Backup and recovery testing | 15 | High | 10 | High |
| RISK-006 | Subcontractor inventory | 20 | Critical | 5 | Medium |
| RISK-007 | Subcontractor due diligence | 15 | High | 10 | High |
| RISK-008 | Independent security assurance | 12 | High | 8 | Medium |
| RISK-009 | Data retention and disposal | 15 | High | 10 | High |
| RISK-010 | Security policy governance | 6 | Medium | 3 | Low |
| RISK-011 | Encryption at rest | 15 | High | 10 | High |
| RISK-012 | Encryption in transit | 15 | High | 10 | High |

**Important interpretation:** The residual scores above are the estimates recorded in the risk register. They are not verified current control outcomes. Every risk remains Open pending treatment and review.

## 8. RISK TREATMENT AND REMEDIATION PLAN

### 8.1 Management Treatment Strategy

The risk treatment plan assigns 11 risks to mitigation and one risk to avoidance until the identified condition is resolved.

The treatment strategy is designed to reduce the likelihood and/or impact of identified risks through improved security controls, stronger governance, and documented evidence.

### 8.2 Remediation Actions Requiring Completion Before Contract Approval

| Action ID | Risk | Required Action | Responsible Party |
|---|---|---|---|
| ACT-004 | RISK-004 | Complete incident response exercise | CloudServe Incident Response Team |
| ACT-006 | RISK-006 | Provide subcontractor inventory and obtain bank approval | CloudServe Third-Party Risk Team |
| ACT-008 | RISK-008 | Provide independent security assurance | CloudServe Compliance Team |
| ACT-009 | RISK-009 | Document retention and secure disposal requirements | CloudServe Data Protection Team |
| ACT-010 | RISK-010 | Validate security policy governance | CloudServe Information Security Governance Team |

These five actions represent mandatory pre-contract approval conditions.

### 8.3 Remediation Actions Requiring Completion Before Production Access

| Action ID | Risk | Required Action | Responsible Party |
|---|---|---|---|
| ACT-001 | RISK-001 | Implement privileged activity monitoring | CloudServe Security Team |
| ACT-002 | RISK-002 | Establish periodic access reviews | CloudServe IAM Team |
| ACT-003 | RISK-003 | Establish vulnerability remediation procedures | CloudServe Vulnerability Management Team |
| ACT-005 | RISK-005 | Complete backup restoration testing | CloudServe Business Continuity Team |
| ACT-007 | RISK-007 | Complete subcontractor due diligence | CloudServe Third-Party Risk Team |
| ACT-011 | RISK-011 | Verify encryption at rest | CloudServe Cloud Security Team |
| ACT-012 | RISK-012 | Verify encryption in transit | CloudServe Network Security Team |

These seven actions must be completed and accepted before the vendor receives production access or sensitive bank information.

### 8.4 Evidence and Closure Requirements

The bank should require supporting evidence for every remediation action.

Evidence must be reviewed against the documented success criteria in the risk treatment plan.

Examples include:

- Privileged access logs and monitoring configurations.
- Completed access review reports and approval records.
- Vulnerability remediation reports.
- Incident response exercise results.
- Backup restoration test reports.
- Subcontractor inventories and approval records.
- Independent assurance reports.
- Data retention schedules and disposal evidence.
- Approved security policies and revision histories.
- Encryption configuration and key management evidence.

A remediation action should only be marked complete after the responsible bank reviewer has confirmed that the evidence satisfies the applicable success criteria.

## 9. MANAGEMENT DECISION AND VENDOR APPROVAL RECOMMENDATION

### 9.1 Recommended Decision

**DEFER FINAL APPROVAL – REMEDIATION REQUIRED**

Based on the assessment results, ABC Commercial Bank should not grant unconditional approval to CloudServe Solutions at this stage.

The proposed relationship may remain under consideration, subject to satisfactory completion of the mandatory remediation requirements.

### 9.2 Conditions for Contract Approval

The following requirements must be satisfied before contract approval:

1. Completion and review of the incident response exercise.
2. Receipt, validation, and approval of the complete subcontractor inventory.
3. Receipt and review of independent security assurance evidence.
4. Agreement on data retention, return, and secure disposal requirements.
5. Validation of the vendor's security policy governance arrangements.

### 9.3 Conditions for Production Access

Before production access is granted, the bank must additionally verify:

1. Privileged activity monitoring and review arrangements.
2. Periodic access review procedures.
3. Vulnerability remediation procedures and supporting evidence.
4. Successful backup restoration testing.
5. Subcontractor due diligence and ongoing oversight.
6. Encryption at rest and appropriate key management.
7. Encryption in transit across relevant data flows and integrations.

### 9.4 Approval Restrictions

Until the relevant approval gates have been satisfied:

- No production access should be granted.
- No sensitive customer or financial information should be transferred.
- No unrestricted system integrations should be authorized.
- No final vendor approval should be recorded.
- No unresolved material risk should be accepted without the appropriate documented authority.

### 9.5 Risk Acceptance Authority

Any residual risk remaining after remediation should be evaluated against ABC Commercial Bank's established risk appetite and tolerance.

The designated business risk owner should support the residual risk decision, with Information Security and Third-Party Risk Management providing their assessment and recommendations.

Risks above the bank's approved tolerance should be escalated to the appropriate senior risk authority.

Risk acceptance must be documented, justified, authorized, and subject to periodic review.

### 9.6 Management Decision Record

| Decision Element | Status |
|---|---|
| Vendor Approval | Deferred |
| Contract Approval | Pending mandatory pre-contract conditions |
| Production Access | Not Authorized |
| Sensitive Data Transfer | Not Authorized |
| RISK-006 Avoidance | Remains in Effect |
| Remediation Verification | Pending |
| Final Management Authorization | Pending |

## 10. ONGOING VENDOR RISK MONITORING

If CloudServe Solutions satisfies the approval conditions and the bank authorizes the relationship, enhanced monitoring should be established.

### 10.1 Monitoring Requirements

| Monitoring Area | Required Activity |
|---|---|
| Privileged Access | Review privileged access and monitoring evidence |
| Identity Management | Review vendor user access and removal records |
| Vulnerability Management | Review remediation performance and overdue vulnerabilities |
| Incident Management | Review security incidents, notifications, and corrective actions |
| Subcontractors | Review subcontractor changes and security assessments |
| Independent Assurance | Obtain and review updated assurance documentation |
| Data Protection | Review encryption, retention, and disposal arrangements |
| Business Continuity | Review recovery testing and corrective actions |
| Security Governance | Review policy updates and material control changes |

### 10.2 Monitoring Frequency

The following schedule is recommended:

**Quarterly**
- Review vendor risk status.
- Review access governance and privileged access evidence.
- Review outstanding remediation actions.
- Review subcontractor changes.
- Review security incidents and material exceptions.

**Annually**
- Conduct a comprehensive vendor cybersecurity reassessment.
- Review independent assurance documentation.
- Review business continuity and disaster recovery evidence.
- Reassess vendor criticality and residual risk.

**Event-Driven**
Additional reviews should be triggered by:

- Significant security incidents.
- Material changes in vendor services.
- New subcontractor arrangements.
- Changes in data processing or storage locations.
- Major control failures.
- Material changes in the vendor's ownership or operating environment.

### 10.3 Escalation and Corrective Action

Material security incidents, missed remediation deadlines, significant control failures, and unauthorized subcontractor changes should be escalated to the bank's designated Third-Party Risk Management and Information Security stakeholders.

Depending on severity, the bank should consider:

- Requiring an immediate remediation plan.
- Increasing monitoring frequency.
- Restricting affected access or services.
- Suspending new data transfers.
- Escalating the matter to senior risk management.
- Exercising contractual suspension or termination rights where appropriate.

## 11. CONCLUSION

The assessment of CloudServe Solutions identified 12 cybersecurity risks across critical areas of third-party security governance, access management, vulnerability management, incident response, business continuity, subcontractor oversight, independent assurance, and data protection.

Four risks were classified as Critical inherent risk, seven as High, and one as Medium.

The risk treatment plan provides a structured remediation approach, assigning 11 risks to mitigation and one risk to avoidance until resolution.

However, all 12 remediation actions remain Not Started. Consequently, the projected residual risk ratings cannot yet be considered verified outcomes.

The most significant approval concerns are the absence of a subcontractor inventory, the lack of independent security assurance, and incomplete evidence supporting several important security controls.

ABC Commercial Bank should therefore defer final approval of CloudServe Solutions until all five pre-contract requirements have been completed and accepted.

The remaining seven remediation actions must be completed before production access or the transfer of sensitive banking information is authorized.

**Final Management Position: CloudServe Solutions may remain under consideration, but the proposed relationship should not proceed to final contract approval until the bank's mandatory cybersecurity and third-party risk conditions have been satisfied.**

---

## 12. REFERENCES

1. National Institute of Standards and Technology (NIST). (2024). *The NIST Cybersecurity Framework (CSF) 2.0*. NIST CSWP 29. https://doi.org/10.6028/NIST.CSWP.29

2. National Institute of Standards and Technology (NIST). (2022). *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*. NIST Special Publication 800-161 Revision 1, Update 1. https://doi.org/10.6028/NIST.SP.800-161r1-upd1

3. International Organization for Standardization (ISO). (2022). *ISO/IEC 27001:2022 – Information security management systems – Requirements*. International Organization for Standardization.

## 13. RELATED ASSESSMENT DOCUMENTS

This report should be read alongside the following supporting project deliverables:

| Document | Purpose |
|---|---|
| `README.md` | Assessment background, scope, and methodology |
| `risk-register.csv` | Detailed risk identification, scoring, ownership, and status |
| `control-gap-analysis.csv` | Identified control deficiencies and validation requirements |
| `risk-treatment-plan.csv` | Remediation activities, responsibilities, evidence, and success criteria |
| `nist-csf-mapping.csv` | Mapping of identified control gaps to NIST CSF 2.0 outcomes |

These documents provide traceability between the assessment findings, risk ratings, proposed treatments, and management recommendation.

---

## DOCUMENT CONTROL AND APPROVAL

**Document Reference:** TPRM-VRA-001  
**Version:** 1.0  
**Status:** Draft – Management Decision Required  
**Review Frequency:** Upon material assessment changes and before final vendor approval.

| Approval Role | Name | Decision | Date |
|---|---|---|---|
| Third-Party Risk Manager | Pending | Pending | Pending |
| Information Security Representative | Pending | Pending | Pending |
| Business Relationship Owner | Pending | Pending | Pending |
| Enterprise Risk Approver | Pending | Pending | Pending |

### Portfolio Disclaimer

This report is a simulated third-party cybersecurity risk assessment developed for educational and professional portfolio purposes. ABC Commercial Bank and CloudServe Solutions are fictional entities. All vendor responses, assessment findings, control gaps, risk ratings, and proposed management decisions are illustrative. No actual vendor audit, independent security certification, remediation, or management approval is represented by this document.
