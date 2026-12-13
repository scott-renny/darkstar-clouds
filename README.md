<div align="center">

# Cloud Engineering Portfolio
### AWS Foundations · Multi-Cloud Labs · Security · Lifecycle Evidence

![edition: engineering portfolio](https://img.shields.io/badge/edition-engineering%20portfolio-22d3ee?style=flat-square)
![foundation: AWS](https://img.shields.io/badge/foundation-AWS-2563eb?style=flat-square)

[License](LICENSE)

</div>

[Start here](#start-here) · [Portfolio structure](#portfolio-structure) · [What a finished project demonstrates](#what-a-finished-project-demonstrates) · [Cost discipline](#cost-discipline) · [Connected engineering work](#connected-engineering-work) · [Progression](#progression)

---

**Scott Renny · Hands-on cloud engineering and security · AWS first**

A growing portfolio of cloud systems designed, built, secured, validated, and cleaned up with clear engineering evidence. AWS is the starting point, followed by Azure and GCP; multi-cloud work will follow demonstrated needs and completed provider foundations.

**AWS milestone — September 26, 2026:** All five AWS onboarding credit activities are complete: Budgets, EC2, Bedrock, Lambda web app, and RDS/Aurora. **[Family IT Help Desk](aws/projects/family-it-helpdesk/README.md)** remains the retained serverless project, and v0.2 authenticated ticket management is complete after end-to-end lifecycle validation. The disposable Aurora PostgreSQL lab was validated with IAM authentication and SQL operations, then fully removed.

The [completion record](aws/COMPLETION-RECORD.md) distinguishes observed results, retained resources, and unverified billing/reward details.

**Local multi-cloud milestone — December 13, 2026:** [Floci commissioning](multi-cloud/floci/README.md) is complete for basic storage lifecycle, persistence, restricted remote access and automatic startup across AWS, Azure, GCP and OCI emulators. This is local engineering evidence, not a claim of production cloud deployment.

## Start here
| Sequence | Project | Engineering focus | Status |
|---|---|---|---|
| 1 | [AWS Budgets](aws/fundamentals/aws-budgets/README.md) | Cost visibility and spending controls | Complete · retained |
| 2 | [EC2](aws/compute/ec2/README.md) | Secure compute lifecycle | Complete · instance/EBS removed |
| 3 | [RDS/Aurora](aws/projects/rds/README.md) | Managed PostgreSQL, IAM DB authentication, lifecycle and cleanup | Complete · cluster/backups removed |
| 4 | [Lambda](aws/serverless/lambda/README.md) | Serverless application, authenticated ticket workflow and scoped execution | Complete · Help Desk v0.2 |
| 5 | [Bedrock](aws/projects/bedrock/README.md) | Bounded foundation-model evaluation | Complete · two-request evaluation |
| 6 | [Floci multi-cloud lab](multi-cloud/floci/README.md) | Local storage lifecycle, secure remote access and persistence | Complete · basic commissioning |

See the [AWS activity guide](aws/README.md) for eligibility checks and the completion workflow. Completed entries contain recorded outcomes, including the completed RDS/Aurora case study and teardown.

## Portfolio structure
```text
cloud-engineering-portfolio/
├── README.md
├── aws/
│   ├── fundamentals/
│   ├── networking/
│   ├── iam-security/
│   ├── compute/
│   ├── serverless/
│   ├── monitoring/
│   └── projects/
├── azure/
│   ├── entra-id/
│   ├── networking/
│   ├── compute/
│   ├── security/
│   └── projects/
├── gcp/
├── multi-cloud/
│   └── floci/
├── architecture/
└── templates/
```

## What a finished project demonstrates
Each case study explains an objective, architecture, implementation, security decisions, validation results, troubleshooting, cost and cleanup, and lessons learned. Use the [project template](templates/PROJECT-TEMPLATE.md) to connect each claim to a small set of sanitized evidence.

A project is complete when its agreed minimum outcome works, essential security and validation checks pass, and cleanup or explicitly accepted ongoing operation is recorded. Optional enhancements stay in a future-work list and do not reopen a completed milestone. Finish one bounded project before expanding its scope.

Statuses are **Planned**, **In progress**, **Blocked**, and **Complete**. Record blockers precisely. Never substitute a successful resource-creation screenshot for functional validation.

## Cost discipline
The target is **$0 additional out-of-pocket cost**, not unlimited use of credits. Verify the account plan, eligible credits, expiration, regional pricing, and every dependent service before provisioning. Credits are finite and may not cover every charge. If coverage or cost is uncertain, pause the deployment and complete the design locally.

Keep experiments small, short-lived, and manually controlled. Budget alerts are visibility controls, not a hard spending cap. Record estimated and observed usage separately from credit rewards. Clean up in the same session, then revisit billing after usage data has settled. The budget and Family IT Help Desk services are deliberately retained for use. Exact ongoing charges remain unverified; $0 additional cost is the operating target, not a measured billing claim.

## Connected engineering work
| Work | Relationship to this portfolio |
|---|---|
| [Cyber Operations Center (COC)](https://github.com/scott-renny/cyber-operations-center-engineering-program) | Future cloud telemetry and defensive operations integration. This repository documents cloud architecture and controls; COC owns the operational detection and response perspective. |
| [Oberon integration note](architecture/oberon-integration.md) | Future AI engineering connection. A related personal AI-assistant project (private for now) may connect here later; no deployed cloud integration is claimed. |

## Progression
1. Preserve the completed AWS starter milestones and continue cost monitoring for intentionally retained services.
2. Extend AWS into least-privilege IAM, VPC design, logging, encryption, and repeatable infrastructure.
3. Plan and establish Azure identity, networking, compute, and security foundations; Azure planning began after completion of the AWS starter activities.
4. Add GCP foundations and use the commissioned local multi-cloud lab for bounded experiments; validate real-provider behavior separately.

Only delivered results belong in completed-project summaries. Publish concise decisions and representative evidence; keep credentials, raw account exports, private infrastructure details, and sensitive screenshots out of Git.
