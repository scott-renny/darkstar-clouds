# Microsoft Azure

**Status — December 13, 2026:** Local Azure emulator commissioned; live Azure foundations remain planned. Azure CLI is installed on the engineering workstation.

The [Floci case study](../multi-cloud/floci/README.md) records successful Blob storage creation, upload, retrieval, persistence, remote API access and cleanup. A Cosmos DB account API response was also verified remotely. This does not demonstrate live Azure deployment or Entra ID enforcement.

Provider foundations: [identity](entra-id/README.md), [networking](networking/README.md), [compute](compute/README.md), [security](security/README.md), [projects](projects/README.md). Verify account eligibility, pricing and cost controls before live provisioning.

## Four-cloud laboratory roadmap

The [curriculum](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/LAB-CURRICULUM.md) and [lab plans and tracker](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/LAB-PLANS.md) cover AWS, Azure, GCP and OCI using MAIN-01 and LT-01. Terraform is the primary learning tool; OpenTofu remains preferred for production. [CLD-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/labs/CLD-01/README.md) is ready for workstation execution. Remaining labs and capstones are planned; provider compatibility and official exam objective mapping remain pending. Existing live-cloud evidence is separate from emulation.

Select exercises using the [consolidated engineering workstreams](https://github.com/scott-renny/darkstar-labs/blob/main/docs/engineering-workstreams.md); combine overlapping implementations and retain provider-specific evidence where applicable.
