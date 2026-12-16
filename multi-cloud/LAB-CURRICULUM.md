# Four-cloud laboratory curriculum

Status: planned, 2026-12-16. Scope: AWS, Azure, GCP and OCI only. Use the existing centralized Floci lab from MAIN-01 and LT-01. See [commissioning evidence](floci/README.md). No new hardware or billable cloud resources required for planning. Live deployments require explicit approval.

## Curriculum and capability register

V = verified basic operation; U = unverified. A module is not complete until applicable exercises pass. Record unsupported operations separately, with evidence.

| ID | Module | Exercises | AWS | Azure | GCP | OCI |
|---|---|---|---|---|---|---|
| CLD-01 | Fundamentals | CLI/SDK endpoints, naming, tagging | U | U | U | U |
| CLD-02 | Storage | CRUD, integrity, versioning, lifecycle | V (CRUD only) | V (CRUD only) | V (CRUD only) | V (CRUD only) |
| CLD-03 | Identity | Roles, policies, positive/negative access tests | U | U | U | U |
| CLD-04 | Encryption and secrets | Keys, secrets, rotation | U | U | U | U |
| CLD-05 | Networking | Networks, subnets, routes, rules, DNS | U | U | U | U |
| CLD-06 | Compute | Instance and volume lifecycle | U | U | U | U |
| CLD-07 | Databases | SQL/NoSQL, queries, restore | U | U | U | U |
| CLD-08 | Serverless | Functions, APIs, triggers, errors | U | U | U | U |
| CLD-09 | Messaging | Queues, events, retries | U | U | U | U |
| CLD-10 | Containers | Registries, deployment, cleanup | U | U | U | U |
| CLD-11 | IaC | OpenTofu, Ansible, state, drift, teardown | U | U | U | U |
| CLD-12 | DevSecOps | CI/CD, scans, deployment | U | U | U | U |
| CLD-13 | Observability | Metrics, logs, alerts | U | U | U | U |
| CLD-14 | Security | Findings, detection, response | U | U | U | U |
| CLD-15 | Governance | Auditing, NIST CSF/CIS mapping | U | U | U | U |
| CLD-16 | Recovery | Backup, restore, integrity, RTO/RPO | U | U | U | U |
| CLD-17 | FinOps | Cost models, budgets, optimization | U | U | U | U |
| CLD-18 | AI | APIs, inference integration, evaluation | U | U | U | U |

Azure Cosmos account API has prior basic verification, not database workload acceptance. Existing unsigned API behavior means production IAM enforcement is not established.

## Execution standard

Complete each applicable exercise horizontally across all four providers before moving on. Use synthetic data, dedicated dummy credentials and explicit local endpoints; fail closed if endpoint validation fails. Preserve existing resources and avoid production credentials. Prefer FOSS tooling. Record installed image/version, operation, expected behavior, actual behavior, evidence, limitations and cleanup. A successful HTTP response alone is insufficient. Do not infer real cloud performance, security enforcement or cost from emulation. Use the existing project template and publish sanitized evidence only.

## First execution gate

Inspect installed emulator capability inventories and client tooling on both workstations. Record exact supported operations and distinguish advertised support from tested behavior. Reuse commissioning evidence rather than repeating storage CRUD without reason. Start CLD-01 with endpoint safety and portable client configuration. No runtime capability audit or new lab execution is claimed by this document.
