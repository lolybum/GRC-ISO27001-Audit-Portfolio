# GRC-139: Automated Leaver Access Removal Retest

> Sanitized portfolio reconstruction — simulated ISO/IEC 27001:2022 readiness engagement. Not an actual client audit or certification decision.

| Assessment detail | Recorded value |
|---|---|
| Reference | GRC-139 |
| Control mapping | A.5.18 |
| Assessment period | 16–26 November 2026 |
| Conclusion | Effective for limited retest |
| Evidence status | Corroborated |
| Responsible role | Head of IT |

## Objective and approach

Evaluate automated leaver access removal retest against the mapped standard and the simulated organization's documented requirements. Compare policy design to available dated operational evidence; distinguish observed failures, missing evidence and proposed remediation.

## Evidence reviewed or referenced

- E01: HR leaver register
- E02: approved automation design
- E03: automation log
- E04: 26 November account snapshot

Evidence labels are descriptive, anonymized references; original records are not published. Historical conclusions are identified where primary evidence was not fully retrieved.

## Findings and professional judgement

Two leavers, three linked accounts tested; 3/3 disabled by next business day (one departure Friday, disabled Monday; one Tuesday, disabled Wednesday). A job failure was alerted and rerun successfully same morning. Manual pre-go-live cleanup and nine admin ID backfills recorded. Snapshot still has blank admin employeeId fields: linkage consistency requires follow-up, even though tested removals worked. No contractor departure tested.

## Risk and business impact

Future automation failure or linkage gaps may leave residual accounts.

## Recommended corrective action

Monitor failed jobs and reconcile identity attributes and contractors; retain logs; expand testing over time. Do not erase earlier failures.

**Proposed accountable role:** Head of IT. Closure requires dated evidence and retesting where applicable; proposals do not imply management approval.

## Conclusion

**Effective for limited retest.** This conclusion applies to the stated assessment date and scope, not to the organization's current real-world compliance.

## Skills demonstrated

ISO 27001 control mapping, evidence evaluation, risk-based judgement, exception reporting and actionable audit documentation.
