# Integration guidance

## SDK

The public SDK is in developer preview. Its supported TypeScript-oriented contracts will cover application authentication, ingestion, storage, agent signals, and mobile/web adapters as they stabilize.

See [vertixia-sdk](https://github.com/vertixia/vertixia-sdk) for current status. Do not use legacy examples or unversioned internal endpoints for production integrations.

## Connectors

Connectors should be narrow in scope, use least-privilege credentials, and expose clear input/output contracts. Sensitive or external side effects should remain approval-gated by the calling application.

## Support requests

Open an issue with the integration goal, platform, and expected contract. Never include credentials, access tokens, customer data, or production logs in a public issue.

