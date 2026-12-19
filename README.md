# DARKSTAR-CLOUDS — Cloud Engineering Portfolio

**Multi-cloud engineering · Cloud security · Infrastructure automation**

Scott Renny | Part of [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) · [Portfolio and journal](https://scott-renny.github.io/)

[![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)](aws/README.md) [![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)](azure/README.md) [![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square)](gcp/README.md) [![OCI](https://img.shields.io/badge/Oracle_Cloud-C74634?style=flat-square)](oci/README.md)

[Projects](#engineering-projects) · [Provider tracks](#provider-tracks) · [Learning lab](multi-cloud/floci/README.md) · [Architecture](#architecture-and-security) · [Operational follow-up](#operational-follow-up) · [License](LICENSE)

I use this portfolio to document practical cloud engineering: what I built, why I chose the design, what failed, how I validated the fix, and how I controlled cost. The work spans live AWS projects and a locally hosted four-provider learning lab within DARKSTAR SYSTEMS. DARKSTAR-CLOUDS is a logical engineering domain within DARKSTAR-LABS, not a separate physical system.

## Engineering scope

| Workstream | Current position |
|---|---|
| Live cloud engineering | AWS projects completed; Azure, GCP and OCI live foundations planned |
| Local learning and lab work | Floci commissioned on DARKSTAR-MAIN-01 |
| Cloud security and cost governance | Documented controls and bounded exercises; operational checks remain open |
| Infrastructure automation | Requirements-driven future work; no deployed IaC platform claimed |
| BISHOP | Owner-led development; cloud integration planned, not deployed |

## Latest milestone — December 13, 2026

**[Floci multi-cloud learning lab](multi-cloud/floci/README.md) — commissioned for local lab work and learning.**

Floci is used for education, experimentation, repeatable API exercises and local testing. It is not a production cloud platform or a substitute for live-provider validation.

One centralized Docker deployment on DARKSTAR-MAIN-01 supports AWS, Microsoft Azure, Google Cloud and Oracle Cloud Infrastructure. An authorized laptop accesses the same environment using restricted SSH tunnels. No billable cloud resources were created for commissioning.

| Verified capability | AWS | Azure | GCP | OCI |
|---|---|---|---|---|
| Storage creation, upload and retrieval | Pass | Pass | Pass | Pass |
| Persistence after container recreation | Pass | Pass | Pass | Pass |
| Remote API access | Pass | Pass | Pass | Pass |
| Automatic startup and post-reboot retrieval | Pass | Pass | Pass | Pass |
| Resource deletion and HTTP 404 verification | Pass | Pass | Pass | Pass |

All four emulator containers reported healthy after reboot; the unified console was accessible. These results demonstrate local storage lifecycle and infrastructure operation, not production cloud equivalence.

## Provider tracks

| Provider | Live provider evidence | Local lab |
|---|---|---|
| [Amazon Web Services](aws/README.md) | Five onboarding activities complete; retained serverless application | Storage lifecycle verified |
| [Microsoft Azure](azure/README.md) | Foundations planned; CLI installed | Blob storage lifecycle and Cosmos account API verified |
| [Google Cloud](gcp/README.md) | Foundations planned; CLI installed | Cloud Storage JSON API lifecycle verified |
| [Oracle Cloud Infrastructure](oci/README.md) | Live deployment not demonstrated | Object Storage REST lifecycle verified |

## Engineering projects

| Project | Skills demonstrated | Status |
|---|---|---|
| [Floci multi-cloud lab](multi-cloud/floci/README.md) | Docker, SSH, persistence, lifecycle testing, troubleshooting | Complete · local learning lab commissioning |
| [Family IT Help Desk](aws/projects/family-it-helpdesk/README.md) | Lambda, API Gateway, Cognito, DynamoDB, SNS, authenticated ticket lifecycle | v0.2 complete · retained |
| [EC2 secure instance lifecycle](aws/compute/ec2/README.md) | Linux, SSH, IMDSv2, encrypted EBS, teardown | Complete |
| [Aurora PostgreSQL](aws/projects/rds/README.md) | IAM database authentication, TLS, SQL, cleanup | Complete |
| [Bedrock evaluation](aws/projects/bedrock/README.md) | Human-reviewed AI security analysis, inference cost awareness | Complete |
| [AWS Budgets](aws/fundamentals/aws-budgets/README.md) | Cost visibility and alert configuration | Complete · retained |
| [AWS account baseline](aws/iam-security/account-baseline/README.md) | Root MFA, non-root administration, documented gaps | Initial controls established |

The [AWS completion record](aws/COMPLETION-RECORD.md) preserves the September 2026 milestones, resource disposition and reward evidence. Current live billing and retained-service availability have not been reverified in this documentation update.

## Architecture and security

- [Multi-cloud engineering](multi-cloud/README.md): local-first experimentation, repeatable lifecycle checks and separate live-provider validation.
- [Architecture decisions](architecture/README.md): trust boundaries, dependencies and design tradeoffs.
- [BISHOP integration](architecture/bishop-integration.md): planned AI-assisted cloud engineering with bounded permissions and human approval; no deployed integration claimed.
- [DARKSTAR workstation engineering](https://github.com/scott-renny/darkstar-main-01): host implementation and operational configuration.
- DARKSTAR-GRC: private governance, security change management, risk and recovery records. No compliance certification is claimed.

## Engineering standards

**Keep it simple.** Reuse existing infrastructure; introduce new components only when a demonstrated requirement warrants them. Prefer free and open-source infrastructure tooling; cloud-provider tools and services are explicit exceptions where needed for learning. Use least privilege, synthetic test data, sanitized evidence and explicit acceptance criteria.

**Cost discipline.** The target is zero additional out-of-pocket cloud cost. Verify current account eligibility, pricing, credits and dependencies before provisioning. Budget alerts are not spending caps. Track actual charges, rewards and cleanup separately. Local hardware and electricity are not free.

**Evidence over claims.** Document implementation, failures, fixes, functional tests, security tests and cleanup. A completed local emulator exercise does not prove live-provider IAM fidelity, performance or service coverage. Independent backup and restore testing remain subject to the DARKSTAR disaster recovery plan.

Use the [project template](templates/PROJECT-TEMPLATE.md) for new work. Publish no credentials, private endpoints, raw account exports or sensitive screenshots.

## Operational follow-up

- Confirm AWS administrator MFA and recovery access; review current billing and retained Help Desk availability before further live work.
- Revalidate Floci remote access after the planned overlay-network migration.
- Independent backup and restore acceptance remains a DARKSTAR-GRC disaster recovery dependency.

## Next steps

Continue bounded AWS, Azure, GCP and OCI exercises using the existing lab where appropriate. Evaluate repeatable infrastructure and configuration automation when required. Validate live cloud behavior separately and only after cost and security review. BISHOP integration remains planned.

## Related engineering records

- [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) — engineering program and standards.
- [Engineering dashboard](https://scott-renny.github.io/dashboard/) — public project status snapshot.
- [Journal](https://scott-renny.github.io/journal/) — implementation narratives and lessons learned.

## Repository layout

```text
aws/           Live AWS projects and foundations
azure/         Azure provider track
gcp/           Google Cloud provider track
oci/           Oracle Cloud Infrastructure provider track
multi-cloud/   Shared local lab and cross-provider projects
architecture/  Design decisions and planned integrations
templates/     Evidence-based project documentation
```

## Four-cloud laboratory roadmap

The [curriculum](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/LAB-CURRICULUM.md) and [lab plans and tracker](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/LAB-PLANS.md) cover AWS, Azure, GCP and OCI using MAIN-01 and LT-01. Terraform is the primary learning tool; OpenTofu remains preferred for production. [CLD-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/labs/CLD-01/README.md) is ready for workstation execution. Remaining labs and capstones are planned; provider compatibility and official exam objective mapping remain pending. Existing live-cloud evidence is separate from emulation.

Cloud exercises are selected through the [DARKSTAR-LABS workstreams](https://github.com/scott-renny/darkstar-labs/blob/main/docs/engineering-workstreams.md); reuse evidence and combine overlapping labs. Capstones are integration targets, not new mandatory platforms.

Windows endpoint implementation: [DARKSTAR-LT-01](https://github.com/scott-renny/darkstar-lt-01). Cloud lab definitions, procedures, validation and sanitized lab evidence are owned by DARKSTAR-LABS; cloud implementation and operational records remain in DARKSTAR-CLOUDS.

## December 18 tooling checkpoint

[LT-01 baseline](https://github.com/scott-renny/darkstar-lt-01/blob/main/docs/baseline.md) records Terraform installation for learning, CLI versions, Git/GitHub access and Python/editor tooling. These are tooling checks, not a new completed cloud lab or live-provider test. Reuse them in the CLD-01 audit when appropriate. [AUTO-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/automation-platform.md) is a future orchestration direction, not a deployed cloud IaC service. OpenTofu remains preferred for production; no new billable resources authorized.

December 19 [MAIN-01 toolkit evidence](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/build/commissioning-journal.md#entry-009--engineering-toolkit-and-final-commissioning-health-checkpoint-2026-12-19): Terraform 1.17.3, Ansible core 2.21.7, PowerShell 7.7.1 and Conftest 0.71.1 installed and scoped tests passed; all four Floci provider containers remained healthy. No IaC provider apply, live cloud spend or additional lab completion is claimed.
