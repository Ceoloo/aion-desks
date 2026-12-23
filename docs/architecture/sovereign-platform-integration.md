# aion-desks — sovereign platform integration

Status: Proposed; documentation only.

Retain ADR-004 permanent product-commerce satellite. Operator Desk and Everyday Desk remain draft-only where specified. Checkout stays isolated from agent execution: verified webhook/idempotency and human-controlled entitlement; no automatic provisioning or sending until governed Runtime capability approved. Future desk commands use authenticated server-side Runtime client and scope per customer; never expose provider keys in browser.

Acceptance: signed webhook, duplicate handling, checkout failure, draft-only invariant, tenant isolation, disconnected mode and explicit install consent. Existing prices and commerce flow unchanged.

## Shared constraints
Proposal only, dependent on [master consolidation PR](https://github.com/Ceoloo/aion-docs/pull/116) and accepted ADR-002/003/016. Runtime is sole governed command ingress; Core owns authorization; Data owns canonical records. Server-derived tenant/actor, scoped permissions, explicit approval for governed side effects, stable correlation, reconciliation on ambiguous completion. Protected data never goes to public inference; external integrations default disabled for protected workloads. No credentials, private implementation details or customer data in public docs. No production activation authorized. Existing revenue proof remains independent. Tests below are required, not passed.
