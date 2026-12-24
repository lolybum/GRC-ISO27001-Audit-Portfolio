# GRC-127: Client Data Deletion

> Sanitized portfolio reconstruction — simulated ISO/IEC 27001:2022 readiness engagement. Not an actual client audit or certification decision.

| Assessment detail | Recorded value |
|---|---|
| Reference | GRC-127 |
| Control mapping | A.8.10 |
| Assessment period | November 2026 initial review |
| Conclusion | Not effective (historical) |
| Evidence status | Historical conclusion; partial evidence |
| Responsible role | Head of Engineering |

## Objective and approach

Evaluate client data deletion against the mapped standard and the simulated organization's documented requirements. Compare policy design to available dated operational evidence; distinguish observed failures, missing evidence and proposed remediation.

## Evidence reviewed or referenced

- E01: Offboarding register
- E02: retention schedule
- E03: prior deletion workpaper summary

Evidence labels are descriptive, anonymized references; original records are not published. Historical conclusions are identified where primary evidence was not fully retrieved.

## Findings and professional judgement

Register showed a completed purge and issued certificate for a former customer; prior record-level workpaper reported 412 employee and 4,944 payroll rows still present, 142 days overdue at the test. Underlying row-count export not recovered, so this is historical reported evidence rather than freshly recomputed. Later SoA reports purge completion; independent closure not verified.

## Risk and business impact

False deletion certification and retained data increase privacy and contractual exposure.

## Recommended corrective action

Reconcile all stores and backups to retention rules, validate purge results before certifying and retain technical proof.

**Proposed accountable role:** Head of Engineering. Closure requires dated evidence and retesting where applicable; proposals do not imply management approval.

## Conclusion

**Not effective (historical).** This conclusion applies to the stated assessment date and scope, not to the organization's current real-world compliance.

## Skills demonstrated

ISO 27001 control mapping, evidence evaluation, risk-based judgement, exception reporting and actionable audit documentation.
