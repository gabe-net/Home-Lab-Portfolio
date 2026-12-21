# My TrueNAS System

TrueNAS is the foundation of my home lab. I use it for centralized storage and to host many of the applications that I run at home.

## Hardware and platform

| Item | My system |
|---|---|
| Platform | TrueNAS SCALE |
| Version documented | 25.10.0 |
| Storage pool | `Vault` |
| CPU | Intel Core i5-11600K |
| Memory | 32 GB |
| System / application SSD | 256 GB |
| Data drives | 3 × 2 TB HDDs |

## Storage

My main pool, `Vault`, uses a three-drive RAIDZ1 vdev. Each drive was reported at approximately 1.82 TiB. At the time I recorded the pool status, TrueNAS reported it as ONLINE with no read, write, or checksum errors.

I use datasets to organize application data, media, installation files, and other storage. See the [Dataset Inventory](datasets.md) and [Storage Layout](storage-layout.md) pages for more detail.

![ZFSHealth](../images/ZFSstorage.png)

## Applications

I use TrueNAS as the host for several of my self-hosted applications, including Immich, Jellyfin, Nginx Proxy Manager, Dockge, OpenGym, and supporting services. I also run some services through Docker Compose deployments managed with Dockge.

The [Applications](applications.md) page explains what I use each service for and how it fits into the lab.

## How I maintain the system

My regular administration work includes:
- Monitoring pool health, available capacity, and disk status.
- Reviewing dataset permissions and application storage.
- Maintaining snapshot tasks for important application and media data.
- Updating applications and the TrueNAS platform.
- Troubleshooting application startup, storage, and connectivity issues.
- Considering backup and restore requirements for important data.

I use snapshots as one layer of recovery, not as a substitute for an independent backup. My goal is to keep the system reliable while continuing to learn more about ZFS, application hosting, and infrastructure administration.
