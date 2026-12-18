# Google Cloud (GCP)

**Status — December 13, 2026:** Local emulator commissioned; live provider foundations remain planned. Google Cloud CLI is installed on the engineering workstation.

The [Floci case study](../multi-cloud/floci/README.md) records Cloud Storage JSON API bucket creation, object upload, byte-for-byte retrieval, container recreation persistence, remote access, post-reboot retrieval and cleanup. Local REST testing does not establish live Google Cloud IAM or billing behavior.

Future bounded work: identity, networking, compute, security and observability, with live cost and access checks before provisioning.

## Four-cloud laboratory roadmap

The [curriculum](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/LAB-CURRICULUM.md) and [lab plans and tracker](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/LAB-PLANS.md) cover AWS, Azure, GCP and OCI using MAIN-01 and LT-01. Terraform is the primary learning tool; OpenTofu remains preferred for production. [CLD-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/labs/CLD-01/README.md) is ready for workstation execution. Remaining labs and capstones are planned; provider compatibility and official exam objective mapping remain pending. Existing live-cloud evidence is separate from emulation.

Select exercises using the [consolidated engineering workstreams](https://github.com/scott-renny/darkstar-labs/blob/main/docs/engineering-workstreams.md); combine overlapping implementations and retain provider-specific evidence where applicable.
