# Lightweight security assessment workflow

## 1. Establish scope

Record the business owner, authorized assessor, systems included and excluded, assessment window, allowed methods, evidence handling rules, interruption contacts and approval record. Agree how to handle unexpected sensitive data and service availability risks. For operational technology, explicit operator approval and process safety constraints take precedence.

## 2. Understand the environment

Collect an approved asset inventory. Group assets by business service, owner, data sensitivity and operational importance. Mark unconfirmed assets separately. Start with read-only document review, existing inventories and authorized configuration evidence.

## 3. Assess controls

Use the checklist in this repository. Record each control as Effective, Partially effective, Ineffective, Not assessed or Not applicable. Not assessed means evidence is insufficient or the control was not examined; do not count it as a pass. Not applicable requires a written justification.

Record evidence references in a separate access-controlled file. Evaluate findings against explicit criteria and the current environment rather than assuming that a generic tool result is correct.

## 4. Evaluate risk

Use an agreed likelihood and impact scale. Consider business interruption, confidentiality, integrity and recoverability. A simple qualitative matrix can support prioritization; it is not a numerical probability model.

| Likelihood / impact | Low | Medium | High |
|---|---|---|---|
| Low | Low | Low | Medium |
| Medium | Low | Medium | High |
| High | Medium | High | High |

Explain the rationale and uncertainty. Record existing controls, responsible owner, proposed treatment and due date. Obtain owner approval for acceptance of residual risk.

## 5. Treat and verify

For each finding, agree the correction, change approval, maintenance window and rollback plan where appropriate. Verification should use an authorized, repeatable method and compare the outcome against the original acceptance criteria. Record results and evidence. Reopen failed corrections; do not close them just because a change ticket was completed.

## 6. Report and follow up

Summarize scope, limitations, assessed controls, key risks and agreed actions. Separate verified findings from unverified observations. Record follow-up dates. Store evidence according to organizational retention policy and remove unnecessary copies.

## Further reading
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- CISA Cross-Sector Cybersecurity Performance Goals: https://www.cisa.gov/cross-sector-cybersecurity-performance-goals

These resources are supplementary; use the applicable requirements for your organization.
