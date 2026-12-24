# GRC-140: Access Control Gap Assessment

## Assessment Summary

| Field | Details |
|---|---|
| Assessment ID | GRC-140 |
| Framework | ISO/IEC 27001:2022 |
| Control | Annex A.5.15 - Access Control |
| Assessment Type | Corrective Action Reassessment |
| Rating | Partially Implemented |
| Control Owner | Head of IT |
| Environment | Simulated Cloud Service Provider |

## 1. Assessment Objective

Reassess access control implementation following the
revision of the organisation's Access Control Policy
from version 1.2 to version 2.0.

Determine whether previously identified deficiencies
have been addressed through documented requirements
and operational evidence.

## 2. Control Requirements

The organisation must establish and implement access
control rules based on business and information
security requirements.

Key requirements include:

- Least privilege and role-based access.
- Formal access approval.
- Segregation of duties.
- Joiner, mover and leaver procedures.
- Periodic privileged access reviews.
- Guest and supplier access governance.
- Timely removal of unnecessary access.
- Documented policy ownership and review cycles.

## 3. Assessment Methodology

- Reviewed the revised access control policy.
- Evaluated policy ownership and approval.
- Compared original gaps against revised requirements.
- Examined privileged access review records.
- Examined supplier access review records.
- Assessed review frequency and remediation status.
- Evaluated evidence against control requirements.

## 4. Evidence Reviewed

| Reference | Evidence Description |
|---|---|
| E-01 | Access Control Policy v2.0 |
| E-02 | Privileged Access Review |
| E-03 | Supplier Access Review |
| E-04 | Information Security Policy Register |
| E-05 | Identity and Access Account Inventory |
| E-06 | Control Owner Evidence Request Response |

Original evidence is excluded from this public
repository to protect confidentiality.

## 5. Original Gap Reassessment

| Original Gap | Revised Policy Status |
|---|---|
| Undefined policy ownership | Addressed |
| Outdated policy | Addressed |
| Missing access review requirements | Addressed |
| Inadequate guest access rules | Addressed |
| Inadequate supplier access rules | Addressed |

## 6. Positive Findings

- Formal policy ownership and approval established.
- Quarterly privileged access reviews introduced.
- Supplier and guest access requirements documented.
- Operational access review records available.
- Independent review of senior administrator access.
- Unnecessary privileged access identified for removal.
- Six-monthly general user access reviews established.

## 7. Outstanding Findings

### Finding 01: Excessive Supplier Permissions

A supplier integration credential retained broader
access than required for its business purpose.

Risk:

- Unauthorised access to client information.
- Excessive exposure of sensitive data.
- Increased impact of credential compromise.

Recommended Action:

Restrict the integration credential to authorised
client environments and verify the resulting
permissions.

### Finding 02: Access Review Coverage

Complete coverage of privileged and supplier accounts
across all applicable systems was not demonstrated
by the available evidence.

Recommended Action:

Reconcile review records against current account
inventories and retain evidence of review decisions
and completed access changes.

## 8. Professional Judgement

The first six-monthly general user access review
was not yet due under the revised policy.

Its absence was therefore not classified as a
control deficiency.

Historical findings were distinguished from current
deficiencies, and planned remediation was not
treated as completed remediation.

## 9. Corrective Action Plan

| Action | Responsible Owner | Target |
|---|---|---|
| Restrict supplier credential permissions | Head of Engineering | Agreed remediation date |
| Reconcile privileged account inventory | Head of IT | Before certification audit |
| Verify supplier review coverage | Head of IT | Before certification audit |
| Retain remediation evidence | Head of IT | Ongoing |
| Complete general user access review | Head of IT | Within policy review cycle |

## 10. Assessment Conclusion

Rating: PARTIALLY IMPLEMENTED

The revised policy addresses the original design
deficiencies and demonstrates operational progress.

However, outstanding excessive supplier permissions
and incomplete evidence of review coverage prevent
a fully implemented rating.

The control should be reassessed following verified
completion of corrective actions.

## 11. Skills Demonstrated

- ISO 27001 Control Assessment
- Identity and Access Management Governance
- Policy Compliance Review
- Privileged Access Governance
- Third-Party Risk Assessment
- Evidence Analysis
- Corrective Action Validation
- Audit Documentation
- Risk-Based Professional Judgement

## Disclaimer

This is a sanitised educational work sample from
a simulated ISO 27001 readiness engagement.
It is not an actual client audit or certification
opinion.
