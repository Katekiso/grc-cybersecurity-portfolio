# Third-Party Security Control Assessment

## 1. Purpose

The purpose of this assessment is to evaluate the design and implementation of CloudServe Solutions' cybersecurity controls based on the simulated vendor security questionnaire responses and supporting evidence recorded during the due diligence process.

The assessment evaluates whether the vendor's reported security controls are adequate to protect ABC Commercial Bank's sensitive customer information and support the security requirements of the proposed cloud hosting relationship.

The assessment focuses on identifying control weaknesses, determining areas requiring further validation, and documenting recommendations for improving the vendor's cybersecurity posture.

## 2. Assessment Scope

The assessment covers the following security control domains:

1. Security governance and risk management.
2. Identity and access management.
3. Data protection and encryption.
4. Vulnerability and patch management.
5. Incident response and security monitoring.
6. Business continuity and disaster recovery.
7. Fourth-party risk management.
8. Independent security assurance.

## 3. Assessment Methodology

Each control is evaluated using the following considerations:

### 3.1 Control Design

Determines whether the control is appropriately designed to address the relevant cybersecurity risk.

### 3.2 Control Implementation

Determines whether the vendor has implemented the control as described in its security policies and questionnaire responses.

### 3.3 Operating Effectiveness

Determines whether supporting evidence demonstrates that the control operates consistently and effectively.

### 3.4 Evidence Validation

Evidence is evaluated based on:

- Relevance to the proposed services.
- Completeness of documentation.
- Approval and review dates.
- Applicability to the vendor's actual environment.
- Demonstration of implementation and operation.
- Identification of outstanding limitations.

## 4. Control Assessment Results

The following assessments are based on the fictional vendor responses and simulated evidence descriptions developed for this project.

### 4.1 Security Governance and Risk Management

| Control ID | Control Area | Assessment Observation | Assessment Result |
|---|---|---|---|
| GOV-01 | Information Security Policy | Policy reported as available, but approval and review dates require validation | Partially Effective |
| GOV-02 | Security Governance | Security ownership is reported, but accountability documentation requires further validation | Partially Effective |
| GOV-03 | Cybersecurity Risk Assessments | Risk assessment practices are partially implemented and assessment coverage is unclear | Partially Effective |
| GOV-04 | Security Awareness | Training records are available, but employee coverage and completion evidence require validation | Partially Effective |

**Assessment conclusion:**

CloudServe Solutions reports having a basic security governance structure. However, further evidence is required to establish whether security policies are formally approved, reviewed, communicated, and consistently implemented.

The bank should request evidence of management oversight, risk assessment frequency, and employee security training coverage.

### 4.2 Identity and Access Management

| Control ID | Control Area | Assessment Observation | Assessment Result |
|---|---|---|---|
| IAM-01 | Multi-Factor Authentication | MFA is reported as implemented, but privileged account coverage requires configuration validation | Partially Effective |
| IAM-02 | Least Privilege | Role-based access is reported, but actual permissions and role assignments require validation | Partially Effective |
| IAM-03 | Periodic Access Reviews | Access review arrangements are partially implemented and supporting records are incomplete | Partially Effective |
| IAM-04 | User Access Revocation | Timely access removal is reported, but supporting joiner-mover-leaver records were not separately documented | Not Demonstrated |
| IAM-05 | Privileged Activity Monitoring | Monitoring is partially implemented, but coverage and alerting effectiveness require validation | Partially Effective |

**Assessment conclusion:**

Identity and access management presents an important area of concern because CloudServe Solutions may access sensitive banking information and administer supporting cloud infrastructure.

Inadequate privileged access management could increase the likelihood of unauthorized access, privilege abuse, and exposure of customer information.

The bank should require evidence of MFA coverage, privileged access restrictions, periodic access reviews, timely account revocation, and administrative activity monitoring.

### 4.3 Data Protection and Encryption

| Control ID | Control Area | Assessment Observation | Assessment Result |
|---|---|---|---|
| DAT-01 | Encryption at Rest | Encryption is reported as implemented, but storage configuration and coverage require verification | Partially Effective |
| DAT-02 | Encryption in Transit | Secure transmission is reported, but approved protocols and system coverage require verification | Partially Effective |
| DAT-03 | Data Retention and Disposal | Procedures are partially documented and backup deletion requirements remain unclear | Partially Effective |
| DAT-04 | Restricted Data Access | Access restrictions are reported, but actual data access permissions require validation | Partially Effective |
| DAT-05 | Tenant Isolation | Isolation controls are reported, but technical architecture evidence is required | Partially Effective |

**Assessment conclusion:**

CloudServe Solutions reports several data protection controls. However, the bank cannot yet establish whether these controls provide adequate protection across all relevant systems and information assets.

Particular attention should be given to encryption coverage, access restrictions, cloud tenant segregation, and secure deletion of customer information.

### 4.4 Vulnerability and Security Management

| Control ID | Control Area | Assessment Observation | Assessment Result |
|---|---|---|---|
| VUL-01 | Vulnerability Assessments | Vulnerability assessment reports are available, but assessment scope and recency require validation | Partially Effective |
| VUL-02 | Vulnerability Remediation | Remediation practices are partially implemented and timelines require clarification | Partially Effective |
| VUL-03 | Patch Management | Patch management procedures are reported, but patch deployment records require validation | Partially Effective |
| VUL-04 | Penetration Testing | Independent penetration testing is reported, but scope, date, findings, and remediation evidence require validation | Partially Effective |

**Assessment conclusion:**

The vendor reports having vulnerability and patch management activities. However, the available evidence does not yet establish whether identified vulnerabilities are prioritized and remediated within appropriate timeframes.

The bank should request vulnerability remediation records, patch compliance reports, and recent penetration testing summaries.

### 4.5 Incident Response and Security Monitoring

| Control ID | Control Area | Assessment Observation | Assessment Result |
|---|---|---|---|
| INC-01 | Incident Response Plan | A documented plan is reported, but approval, review, and applicability require validation | Partially Effective |
| INC-02 | Incident Notification | Notification procedures are reported, but contractual timelines and obligations require confirmation | Partially Effective |
| INC-03 | Incident Response Exercises | Exercises are partially implemented and testing evidence requires further review | Partially Effective |
| INC-04 | Security Monitoring | Monitoring capabilities are reported, but detection coverage and effectiveness require validation | Partially Effective |

**Assessment conclusion:**

CloudServe Solutions reports having incident response and monitoring capabilities. However, the bank must establish whether the vendor can detect, investigate, report, and respond to security incidents affecting its information.

Contractual incident notification obligations should be clearly defined before engagement.

### 4.6 Business Continuity and Disaster Recovery

| Control ID | Control Area | Assessment Observation | Assessment Result |
|---|---|---|---|
| BCP-01 | Business Continuity | A business continuity plan is reported, but testing and approval evidence require validation | Partially Effective |
| BCP-02 | Disaster Recovery | A disaster recovery plan is reported, but recovery capability requires further evidence | Partially Effective |
| BCP-03 | Backup and Recovery Testing | Backup testing is partially implemented and test results are incomplete | Partially Effective |
| BCP-04 | Recovery Objectives | RTO and RPO are reported as defined, but supporting documentation and service commitments require validation | Partially Effective |

**Assessment conclusion:**

The vendor's continuity arrangements require further assessment to establish whether the bank's expected service availability and recovery requirements can be met.

The bank should request backup restoration results, disaster recovery test reports, and documented recovery time and recovery point objectives.

### 4.7 Fourth-Party Risk Management

| Control ID | Control Area | Assessment Observation | Assessment Result |
|---|---|---|---|
| TPR-01 | Subcontractor Inventory | Vendor reports that no formal subcontractor inventory is maintained | Ineffective |
| TPR-02 | Subcontractor Risk Assessments | Subcontractor assessment practices are only partially implemented | Partially Effective |
| TPR-03 | Subcontractor Security Obligations | Contractual security requirements are reported, but supporting agreements require validation | Partially Effective |

**Assessment conclusion:**

Fourth-party risk management is a significant concern.

Without a complete inventory of subcontractors, ABC Commercial Bank may not have sufficient visibility into which external organizations could process or access its customer information.

The vendor should establish a formal subcontractor inventory, document security assessment requirements, and demonstrate appropriate contractual security obligations.

### 4.8 Independent Security Assurance

| Control ID | Control Area | Assessment Observation | Assessment Result |
|---|---|---|---|
| ASS-01 | Independent Security Assurance | No independent security assurance report has been provided | Not Demonstrated |
| ASS-02 | Security Control Remediation | Remediation procedures are partially documented and require supporting evidence | Partially Effective |

**Assessment conclusion:**

The absence of independent security assurance evidence limits the bank's ability to obtain external validation of the vendor's control environment.

The bank should request a relevant independent assurance report, such as a SOC 2 Type II report, or other appropriate evidence of independent control assessment.

## 5. Summary of Assessment Results

The assessment covers 29 security control questions across eight cybersecurity domains.

| Assessment Result | Number of Controls |
|---|---:|
| Effective | 0 |
| Partially Effective | 26 |
| Ineffective | 1 |
| Not Demonstrated | 2 |
| **Total** | **29** |

### Key Interpretation

The absence of controls rated fully Effective does not mean the vendor has no functioning security controls.

It means that the simulated evidence available for this assessment does not yet provide sufficient assurance to conclude that any control is fully effective.

The assessment therefore identifies areas requiring further evidence, validation, and remediation before a final vendor approval decision can be made.

## 6. Priority Control Weaknesses

The following issues require particular attention:

| Finding ID | Control Weakness | Potential Consequence | Priority |
|---|---|---|---|
| CA-001 | Incomplete privileged access monitoring evidence | Unauthorized administrative activity may go undetected | High |
| CA-002 | Incomplete periodic access review records | Excessive or inappropriate access may remain active | High |
| CA-003 | Incomplete vulnerability remediation evidence | Known vulnerabilities may remain exploitable | High |
| CA-004 | Incomplete incident response exercise evidence | Delayed incident detection and response | High |
| CA-005 | Incomplete backup recovery testing evidence | Extended service disruption or data recovery failure | High |
| CA-006 | No formal subcontractor inventory | Limited visibility into fourth-party exposure | High |
| CA-007 | No independent security assurance report supplied | Limited independent assurance over security controls | Medium |
| CA-008 | Incomplete data disposal evidence | Sensitive information may remain accessible after termination | High |

Priority ratings are preliminary assessment judgments. Final risk ratings will be determined through the risk analysis process.

## 7. Recommended Corrective Actions

The following actions should be communicated to CloudServe Solutions.

1. Provide evidence demonstrating MFA coverage across all privileged accounts.
2. Establish and document periodic user access reviews.
3. Provide evidence of privileged activity logging and monitoring.
4. Demonstrate that vulnerability remediation follows defined risk-based timelines.
5. Conduct and document periodic incident response exercises.
6. Provide evidence of successful backup restoration and disaster recovery testing.
7. Establish and maintain a formal subcontractor inventory.
8. Provide appropriate independent security assurance evidence.
9. Strengthen data retention and secure disposal procedures.
10. Provide evidence demonstrating the effectiveness of implemented security controls.

## 8. Assessment Limitations

The following limitations apply:

- All vendor responses are simulated.
- All evidence descriptions are illustrative.
- No actual vendor documentation has been independently authenticated.
- No penetration testing or technical configuration review has been conducted.
- Control effectiveness ratings are preliminary and based on the simulated assessment scenario.
- Final risk ratings and approval recommendations will be determined through the subsequent risk assessment process.

## 9. Overall Assessment Conclusion

The assessment indicates that CloudServe Solutions reports having several cybersecurity controls across its governance, access management, data protection, vulnerability management, incident response, and business continuity functions.

However, the simulated assessment identifies significant evidence gaps and weaknesses requiring additional validation and remediation.

The most important areas requiring attention include privileged access management, vulnerability remediation, backup and recovery testing, fourth-party oversight, and independent security assurance.

ABC Commercial Bank should not grant production access or provide final vendor approval until the identified high-priority issues have been appropriately addressed or formally evaluated through its risk acceptance process.

The findings documented in this assessment will form the basis for the subsequent control gap analysis, cybersecurity risk register, and risk treatment plan.

---

**Assessment Status:** Preliminary Security Control Assessment Completed.

**Assessment Owner:** ABC Commercial Bank – Information Security and GRC Team.

**Vendor:** CloudServe Solutions.

**Disclaimer:** This is a simulated third-party cybersecurity control assessment. All findings, vendor responses, and assessment results are fictional and intended for educational and portfolio demonstration purposes.
