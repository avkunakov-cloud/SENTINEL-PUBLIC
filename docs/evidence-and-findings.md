# Evidence and findings

## Evidence record

Assign a unique evidence ID and record: assessment scope ID, source, collection time (with time zone), collector, method, relevant control, access classification, storage reference and verification state.

Keep original evidence access-controlled. Use sanitized extracts in reports. When integrity needs to be demonstrated, record a cryptographic file hash alongside the original filename and collection timestamp. A hash establishes byte identity, not source truth or correct interpretation.

## Findings record

Every finding should have an ID, affected scope, control objective, expected condition, observed condition, evidence reference, limitations, business consequence, proposed remedy and owner. Treat unconfirmed observations as such. Keep different findings separate when their evidence or remedies differ.

## Status rules

- Open: evidence supports the finding and treatment is pending.
- In progress: an authorized corrective action is underway.
- Awaiting verification: a change is reported but not independently verified.
- Closed: evidence confirms the agreed acceptance criteria.
- Risk accepted: an authorized owner accepted residual risk with an expiry or review date.
- Not assessed: insufficient examination; not a successful assessment.

## Review checklist

- Is the evidence relevant, current and attributable?
- Does the observation support the stated consequence?
- Were contradictory observations recorded?
- Is the remedy proportionate to the risk and safe for the business?
- Can a reviewer distinguish verified results from assumptions?
- Are sensitive identifiers and records excluded from public material?
