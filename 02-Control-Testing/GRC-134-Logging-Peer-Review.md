# GRC-134: Logging Peer Review

> Sanitized portfolio reconstruction — simulated ISO/IEC 27001:2022 readiness engagement. Not an actual client audit or certification decision.

| Assessment detail | Recorded value |
|---|---|
| Reference | GRC-134 |
| Control mapping | A.8.15 |
| Assessment period | 23 November 2026 |
| Conclusion | Effective with exceptions (historical) |
| Evidence status | Corroborated |
| Responsible role | Head of IT / SOC |

## Objective and approach

Evaluate logging peer review against the mapped standard and the simulated organization's documented requirements. Compare policy design to available dated operational evidence; distinguish observed failures, missing evidence and proposed remediation.

## Evidence reviewed or referenced

- E01: Logging standard
- E02: log source inventory

Evidence labels are descriptive, anonymized references; original records are not published. Historical conclusions are identified where primary evidence was not fully retrieved.

## Findings and professional judgement

14 listed sources tested against production and nonproduction requirements: 12 production and 2 nonproduction. At cutoff production forwarded to central monitoring with 365-day retention and nonproduction retained locally for 90 days, permitted. One historical production forwarding interruption lasted weeks, restored and backfilled; 13/14 compliant without exception. Not all production sources had silence alerts, an improvement area.

## Risk and business impact

Long periods without central logs can impair detection and investigation.

## Recommended corrective action

Validate backfill and incident closure; extend silence monitoring to all production coverage. Do not classify permitted local nonproduction retention as failure.

**Proposed accountable role:** Head of IT / SOC. Closure requires dated evidence and retesting where applicable; proposals do not imply management approval.

## Conclusion

**Effective with exceptions (historical).** This conclusion applies to the stated assessment date and scope, not to the organization's current real-world compliance.

## Skills demonstrated

ISO 27001 control mapping, evidence evaluation, risk-based judgement, exception reporting and actionable audit documentation.
