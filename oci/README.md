# Oracle Cloud Infrastructure (OCI)

**Status — December 13, 2026:** Local emulator commissioned. No live OCI deployment or OCI CLI installation is claimed.

The [Floci case study](../multi-cloud/floci/README.md) records namespace discovery, bucket creation, object upload, byte-for-byte retrieval, container recreation persistence, remote REST access, post-reboot retrieval and deletion with HTTP 404 verification.

Future OCI work will be driven by demonstrated requirements. Establish tenancy access, IAM, network and cost baselines before any live provisioning. Emulator results do not establish production compatibility or provider IAM enforcement.

## Four-cloud laboratory roadmap

The [curriculum](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/LAB-CURRICULUM.md) and [lab plans and tracker](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/LAB-PLANS.md) cover AWS, Azure, GCP and OCI using MAIN-01 and LT-01. Terraform is the primary learning tool; OpenTofu remains preferred for production. [CLD-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/labs/CLD-01/README.md) is ready for workstation execution. Remaining labs and capstones are planned; provider compatibility and official exam objective mapping remain pending. Existing live-cloud evidence is separate from emulation.

Select exercises using the [consolidated engineering workstreams](https://github.com/scott-renny/darkstar-labs/blob/main/docs/engineering-workstreams.md); combine overlapping implementations and retain provider-specific evidence where applicable.
