# GRC-125: ICT Readiness Business Continuity

> Sanitized portfolio reconstruction — simulated ISO/IEC 27001:2022 readiness engagement. Not an actual client audit or certification decision.

| Assessment detail | Recorded value |
|---|---|
| Reference | GRC-125 |
| Control mapping | A.5.30 |
| Assessment period | November 2026 |
| Conclusion | Partially implemented |
| Evidence status | Corroborated |
| Responsible role | Head of Engineering |

## Objective and approach

Evaluate ict readiness business continuity against the mapped standard and the simulated organization's documented requirements. Compare policy design to available dated operational evidence; distinguish observed failures, missing evidence and proposed remediation.

## Evidence reviewed or referenced

- E01: Business impact analysis
- E02: DR plan
- E03: updated restore register

Evidence labels are descriptive, anonymized references; original records are not published. Historical conclusions are identified where primary evidence was not fully retrieved.

## Findings and professional judgement

Updated register shows six historical tests, five passing and one failing. The failed database recovery took 31 hours vs 8-hour RTO; the 13 November retest passed in 6.5 hours, 48 days after retest due date. It restored only the database in the primary region; application, file store, DNS, alternate-region and RPO assurance were not demonstrated.

## Risk and business impact

Database recovery alone does not establish end-to-end service continuity.

## Recommended corrective action

Exercise full application and regional recovery with measured RTO/RPO; document runbook and deputy capability.

**Proposed accountable role:** Head of Engineering. Closure requires dated evidence and retesting where applicable; proposals do not imply management approval.

## Conclusion

**Partially implemented.** This conclusion applies to the stated assessment date and scope, not to the organization's current real-world compliance.

## Skills demonstrated

ISO 27001 control mapping, evidence evaluation, risk-based judgement, exception reporting and actionable audit documentation.
