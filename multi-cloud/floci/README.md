# Local multi-cloud learning lab — Floci

**Status:** Complete (basic commissioning) · **Date:** December 13, 2026

## Objective

Provide a dedicated environment for learning, lab work and experimentation. Build a single local environment for AWS, Azure, Google Cloud and Oracle Cloud experimentation without provisioning billable cloud resources. Reuse the existing DARKSTAR workstation and remote-access infrastructure rather than maintain separate deployments on each client.

## Architecture

Docker Engine 29.10.2 and Compose 5.8.1 on Linux Mint host five containers: four cloud emulators and a unified web console. Images are pinned by digest; persistent storage survives container recreation. The consolidated Compose configuration is maintained with the workstation deployment, not duplicated here.

| Component | Local port |
|---|---:|
| Unified console | 4500 |
| AWS (Floci 2.6.0 community) | 4566 |
| Azure | 4577 |
| Google Cloud | 4588 |
| Oracle Cloud | 4599 |

All published ports bind to IPv4 loopback. An authorized laptop connects using existing encrypted overlay networking and restricted OpenSSH local forwarding. No Docker socket is mounted into the stack. The client alias is `ssh floci`; the console is then available at `http://127.0.0.1:4500`.

## Validation evidence

| Test | AWS | Azure | GCP | OCI |
|---|---|---|---|---|
| Create storage resource and upload test object | Pass | Pass | Pass | Pass |
| Retrieve and compare original content | Pass | Pass | Pass | Pass |
| Persistence after container recreation | Pass | Pass | Pass | Pass |
| Remote API access | Pass | Pass | Pass | Pass |
| Automatic startup after host reboot | Pass | Pass | Pass | Pass |
| Remote retrieval after reboot | Pass | Pass | Pass | Pass |
| Delete test resources and verify HTTP 404 | Pass | Pass | Pass | Pass |

All four emulators reported healthy after reboot; the UI was running and browser access was confirmed. Docker, containerd, overlay networking and SSH were active, with zero failed systemd units. The UI has no container health check; browser testing supplies functional evidence.

Representative remote retrieval responses:

```text
DARKSTAR SYSTEMS - Floci commissioning test
DARKSTAR SYSTEMS - Azure commissioning test
DARKSTAR SYSTEMS - GCP commissioning test
DARKSTAR SYSTEMS - OCI commissioning test
```

A forwarding attempt to an unauthorized destination was rejected with `administratively prohibited`. All four test storage resources subsequently returned HTTP 404. This establishes normal API removal, not permanent erasure of retained data.

## Security and troubleshooting

The existing SSH baseline originally disabled forwarding at both server and authorized-key levels. A narrowly scoped change enabled local TCP forwarding only to the five loopback endpoints, retaining public-key authentication, source restrictions and disabled agent, remote, X11 and Unix socket forwarding. Configuration backups and syntax validation preceded reload.

The first tunnel attempt failed public-key authentication and reported an invalid public-key file format. Fingerprint and agent checks matched the existing key; verbose SSH subsequently showed successful key acceptance and signing. Retrying the tunnel worked without regenerating keys or weakening authentication. Root cause remains unconfirmed.

The forwarding policy limits SSH's forwarding mechanism, not the capabilities of an authorized interactive shell user. Emulator APIs accepted unsigned local requests; access relies on the host and tunnel boundary, not production cloud IAM enforcement.

## Cost, scope and lessons

No billable cloud resources were provisioned for this lab; additional subscription cost is zero. Existing hardware, electricity and storage still have costs. Local emulation is useful for repeatable development and lifecycle exercises but does not establish production provider compatibility, IAM fidelity, performance or service coverage. Some AWS execution features may require additional dependencies; they were not validated.

Manual disk unlocking is required after host reboot. Independent backups and restore testing are pending the disaster recovery plan. Remote access is currently verified for one authorized laptop; future overlay migration requires revalidation. The commissioning milestone is complete without claiming these outstanding capabilities.

## Related work

- [Workstation engineering record](https://github.com/scott-renny/darkstar-main-01) — deployment and operational configuration.
- Governance and recovery records are maintained separately in the private DARKSTAR-GRC repository.

Future labs should add only demonstrated requirements and record real-provider validation separately from emulator results.
