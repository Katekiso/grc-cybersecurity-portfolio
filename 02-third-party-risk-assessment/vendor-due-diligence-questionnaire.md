# Third-Party Vendor Security Due Diligence Questionnaire

## 1. Purpose

This questionnaire is designed to evaluate the cybersecurity practices and security controls of CloudServe Solutions, a proposed cloud service provider for ABC Commercial Bank.

The objective is to determine whether the vendor has appropriate security governance, technical safeguards, operational procedures, and risk management practices to protect the bank's sensitive customer and financial information.

The questionnaire forms part of the bank's pre-contract third-party cybersecurity due diligence process.

## 2. Assessment Instructions

CloudServe Solutions is expected to respond to each question and provide relevant supporting documentation.

The following response classifications are used:

| Response | Meaning |
|---|---|
| Yes | Vendor indicates that the control is implemented |
| Partially | Control is implemented but has limitations or incomplete coverage |
| No | Vendor indicates that the control is not implemented |
| Not Provided | Vendor has not supplied sufficient information to answer the question |

A positive response must be supported by appropriate evidence.

Evidence should be evaluated for relevance, completeness, recency, scope, and applicability to the services proposed for ABC Commercial Bank.

## 3. Security Governance and Risk Management

| ID | Assessment Question | Expected Security Requirement | Simulated Vendor Response | Evidence Required |
|---|---|---|---|---|
| GOV-01 | Does the organization maintain a formally approved information security policy? | Documented and approved information security policy | Yes | Information security policy |
| GOV-02 | Is an individual or team formally responsible for information security governance? | Defined security ownership and accountability | Yes | Organizational security structure |
| GOV-03 | Does the organization conduct periodic cybersecurity risk assessments? | Documented and recurring risk assessments | Partially | Risk assessment reports |
| GOV-04 | Are employees required to complete security awareness training? | Documented security awareness program | Yes | Training records and policy |

## 4. Identity and Access Management

| ID | Assessment Question | Expected Security Requirement | Simulated Vendor Response | Evidence Required |
|---|---|---|---|---|
| IAM-01 | Is multi-factor authentication enforced for privileged accounts? | MFA for all privileged access | Yes | IAM policy and configuration evidence |
| IAM-02 | Are user permissions assigned according to least privilege? | Role-based access and least privilege | Yes | Access control policy and role matrix |
| IAM-03 | Are access rights reviewed periodically? | Documented periodic access reviews | Partially | Recent access review records |
| IAM-04 | Is access promptly revoked when an employee leaves or changes roles? | Timely access removal and modification | Yes | Joiner-mover-leaver procedures and records |
| IAM-05 | Are administrative activities logged and monitored? | Monitoring of privileged activities | Partially | Privileged access logs and monitoring procedures |

## 5. Data Protection and Encryption

| ID | Assessment Question | Expected Security Requirement | Simulated Vendor Response | Evidence Required |
|---|---|---|---|---|
| DAT-01 | Is sensitive customer information encrypted at rest? | Approved encryption for sensitive stored data | Yes | Encryption policy and configuration evidence |
| DAT-02 | Is sensitive information encrypted during transmission? | Secure encrypted communication channels | Yes | Encryption standards and configuration evidence |
| DAT-03 | Are data retention and secure disposal procedures documented? | Defined retention and secure deletion requirements | Partially | Data retention and disposal policy |
| DAT-04 | Is access to customer information restricted to authorized personnel? | Restricted access based on business necessity | Yes | Data access control policy |
| DAT-05 | Is customer information protected from unauthorized disclosure to other customers or tenants? | Appropriate tenant isolation and segregation controls | Yes | Cloud architecture and isolation evidence |

## 6. Vulnerability and Security Management

| ID | Assessment Question | Expected Security Requirement | Simulated Vendor Response | Evidence Required |
|---|---|---|---|---|
| VUL-01 | Does the organization conduct regular vulnerability assessments? | Documented vulnerability scanning program | Yes | Recent vulnerability assessment summary |
| VUL-02 | Are identified vulnerabilities prioritized and remediated within defined timelines? | Risk-based vulnerability remediation procedures | Partially | Vulnerability remediation records and SLAs |
| VUL-03 | Are systems and applications updated through a documented patch management process? | Formal patch management procedures | Yes | Patch management policy and reports |
| VUL-04 | Does the organization conduct independent penetration testing? | Periodic security testing by qualified independent parties | Yes | Recent penetration testing executive summary |

## 7. Incident Response and Security Monitoring

| ID | Assessment Question | Expected Security Requirement | Simulated Vendor Response | Evidence Required |
|---|---|---|---|---|
| INC-01 | Does the organization maintain a documented incident response plan? | Formal incident response procedures | Yes | Incident response plan |
| INC-02 | Are security incidents reported to affected customers within agreed contractual timelines? | Defined incident notification obligations | Yes | Incident notification policy and proposed contractual terms |
| INC-03 | Does the organization conduct incident response exercises? | Periodic testing of incident response capabilities | Partially | Exercise and tabletop testing records |
| INC-04 | Are systems monitored for suspicious activities and potential security incidents? | Security monitoring and event detection capabilities | Yes | Monitoring procedures and sample reports |

## 8. Business Continuity and Disaster Recovery

| ID | Assessment Question | Expected Security Requirement | Simulated Vendor Response | Evidence Required |
|---|---|---|---|---|
| BCP-01 | Does the organization maintain a documented business continuity plan? | Approved business continuity plan | Yes | Business continuity plan |
| BCP-02 | Does the organization maintain a disaster recovery plan? | Documented disaster recovery procedures | Yes | Disaster recovery plan |
| BCP-03 | Are backup and recovery procedures tested periodically? | Regular backup restoration and recovery testing | Partially | Backup and recovery test results |
| BCP-04 | Are recovery time and recovery point objectives defined? | Documented RTO and RPO | Yes | Recovery objectives and service documentation |

## 9. Fourth-Party and Subcontractor Risk Management

| ID | Assessment Question | Expected Security Requirement | Simulated Vendor Response | Evidence Required |
|---|---|---|---|---|
| TPR-01 | Does the organization maintain an inventory of subcontractors that may access or process customer information? | Documented subcontractor inventory | No | Subcontractor register |
| TPR-02 | Are subcontractors assessed for cybersecurity risks before engagement? | Documented fourth-party due diligence | Partially | Subcontractor assessment procedures |
| TPR-03 | Are subcontractors required to meet appropriate contractual security obligations? | Security requirements incorporated into subcontractor agreements | Yes | Relevant contractual security clauses |

## 10. Independent Assurance and Compliance

| ID | Assessment Question | Expected Security Requirement | Simulated Vendor Response | Evidence Required |
|---|---|---|---|---|
| ASS-01 | Can the vendor provide a recent independent security assurance report, such as a SOC 2 Type II report, covering the proposed services? | Relevant independent assurance evidence | Not Provided | SOC 2 Type II report or equivalent |
| ASS-02 | Does the organization maintain documented procedures for identifying and addressing security control deficiencies? | Formal security control improvement process | Partially | Internal audit findings and remediation records |

## 11. Preliminary Assessment Observations

Based on the simulated responses, the following areas require additional investigation:

1. Periodic access reviews are only partially implemented.
2. Privileged activity monitoring requires further validation.
3. Vulnerability remediation timelines require clarification.
4. Incident response exercises may not be sufficiently frequent.
5. Backup and recovery testing requires additional evidence.
6. Subcontractor inventory and oversight arrangements require improvement.
7. Independent security assurance evidence has not been provided.
8. Some security policies and control claims require supporting documentation.

These observations are preliminary. A vendor response does not establish that a control is operating effectively.

## 12. Due Diligence Assessment Conclusion

The simulated questionnaire responses indicate that CloudServe Solutions has several reported cybersecurity controls in place. However, some areas remain partially implemented, while others require additional evidence or clarification.

Particular attention should be given to privileged access monitoring, vulnerability remediation, incident response testing, backup recovery validation, subcontractor oversight, and independent security assurance.

The bank should not make a final vendor approval decision based solely on questionnaire responses.

The responses and supporting evidence must be evaluated through a formal security control assessment before residual risks and final approval recommendations can be established.

---

**Assessment Type:** Pre-Contract Vendor Security Due Diligence.

**Vendor:** CloudServe Solutions.

**Assessment Owner:** ABC Commercial Bank – Information Security and GRC Team.

**Assessment Status:** Simulated Questionnaire Completed – Supporting Evidence Validation Pending.

**Disclaimer:** All vendor responses in this document are simulated for educational and portfolio demonstration purposes. They do not represent verified statements from an actual service provider.
