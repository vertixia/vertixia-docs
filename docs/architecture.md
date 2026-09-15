# Architecture principles

Vertixia follows a hard-partition, soft-bridge model:

- Tenant and project boundaries are explicit and enforced in the data and execution layers.
- Agents and tools operate through defined contracts rather than unrestricted ambient access.
- Cross-boundary work is deliberate, auditable, and policy-controlled.
- High-impact operations are designed for human-in-the-loop review.

## What this means for integrators

Integrations should use scoped credentials, preserve tenant context, and provide idempotent, observable operations. Do not assume that a model, connector, or tool receives unrestricted access to customer data or external systems.

## Stability

Architecture concepts may be published before every implementation detail is public. Only explicitly versioned SDK and API contracts should be treated as stable integration commitments.

