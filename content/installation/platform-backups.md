# Platform Backups

This page describes what the platform backs up on its own, where the backups are stored, how often they run, and what remains the responsibility of each organisation.

It is written for the team that operates an SCO installation.

## Who Backs Up What

| Data | Backed up by | How |
|------|--------------|-----|
| Platform state (control plane, identity, secret stores, cluster configuration) | The platform, automatically | Scheduled backups to S3-compatible object storage |
| Virtual machines | The organisation that owns them | [Snapshots and backup schedules](../how-to-guides/user/back-up-virtual-machine.md) the organisation creates per virtual machine |
| Organisation databases | The organisation that owns them | Backups enabled per database, to a platform bucket or the organisation's own S3 bucket |
| Other application data on volumes | The organisation that owns it | The organisation's own backup tooling |

!!! note
    The platform does not back up data inside an organisation's workloads. Each organisation decides what to protect, how often, and for how long.

## What the Platform Backs Up

| Component | Schedule | Kept for |
|-----------|----------|----------|
| Hosting cluster state | Daily and weekly | 7 days (daily), 28 days (weekly) |
| Hosted cluster state, one per hosted cluster | Daily and weekly | 7 days (daily), 28 days (weekly) |
| Project and organisation API state | Full copy every 10 minutes, changes every 5 minutes | Managed by the platform |
| Platform secret store | Daily | 30 days |
| Organisation secret stores, one per organisation | Daily | Not expired automatically |
| Identity provider database | Daily, plus continuous change archiving | 7 days |
| Cluster resource definitions | Daily | 7 days |

All schedules run without operator action once the installation is complete.

!!! note
    The daily copy of cluster resource definitions does not contain Secrets or volume data. Secrets are restored from the secret stores.

## Where Backups Are Stored

Backups are stored in S3-compatible object storage. Some backups can already use any S3-compliant storage. For the others this is planned, and they use AWS S3 today.

| Bucket | How many | Any S3-compliant storage |
|--------|----------|--------------------------|
| Hosting cluster state | One per installation | Planned |
| Project and organisation API state | One per installation | Available |
| Cluster resource definitions | One per installation | Planned |
| Platform secret store | One per installation | Planned |
| Platform databases | One per installation | Available |
| Organisation secret store | One per organisation | Planned |
| Hosted cluster state | One per hosted cluster | Planned |

An installation therefore starts with five buckets and gains one for each organisation and one for each hosted cluster.

Each bucket has its own access key. A component can only read and write its own bucket.

## What to Plan For

- **Keep backups away from the cluster.** Use storage in a location that does not share a failure with the hosting cluster.
- **Protect the buckets against deletion.** Consider versioning or object lock on the storage side, and restrict who can delete buckets.
- **Keep a way in that does not depend on the cluster.** After a full cluster loss you reach the backups through the storage provider directly, so make sure administrator access to it exists and is documented.
- **Treat the backups as secrets.** Cluster state backups contain the same sensitive data as the live cluster. See [Choosing the Platform Secret Store Unseal Method](openbao-unseal.md).
- **Agree responsibilities with each organisation.** Make it clear that virtual machine, database and application backups are theirs to configure.
- **Test restores.** Restore time depends on the amount of data and on the hardware. Measure it in your own environment before you commit to a recovery time.

## What's Next?

- [Back Up a Virtual Machine](../how-to-guides/user/back-up-virtual-machine.md) - Snapshots and backup schedules for organisation virtual machines
- [Choosing the Platform Secret Store Unseal Method](openbao-unseal.md) - How the unseal method affects backups
