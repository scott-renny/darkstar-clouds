# BISHOP integration — planned

BISHOP is the AI engineering workstream within DARKSTAR SYSTEMS. Cloud integration is planned, not deployed or validated.

The [Bedrock evaluation](../aws/projects/bedrock/README.md) demonstrates why model advice requires human review. The [Floci lab](../multi-cloud/floci/README.md) provides a local environment for future bounded API experiments.

Proposed requirements: authorized APIs rather than direct database edits, synthetic data, scoped identities, explicit approval before consequential actions, auditability, cost limits and separate validation against live providers. Do not grant unrestricted shell, cloud administrator or Docker access merely to enable AI integration. Start with read-only operations and expand only when justified.

No live BISHOP cloud adapter, autonomous deployment or production IAM integration is claimed.
