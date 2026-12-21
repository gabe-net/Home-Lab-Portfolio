# Storage Layout

My TrueNAS system uses ZFS to organize application data, media, and other files. This page describes the pool layout and the snapshot practices I have configured.

## Pool and disk layout

| Item | Configuration |
|---|---|
| Pool | `Vault` |
| Data vdev layout | RAIDZ1 |
| Drives in the RAIDZ1 vdev | 3 HDDs |
| Reported size per drive | 1.82 TiB |
| Pool health at inventory | ONLINE, with no read, write, or checksum errors reported |

![ZFSHealth](../images/ZFSstorage.png)


The system also has a separate SSD for the operating system and application-related use. RAIDZ1 provides single-drive parity, allowing the vdev to tolerate one drive failure. It is not a replacement for an independent backup.

## Storage organization

I use separate datasets to organize application data, media, installation images, virtual-machine storage, and file sharing. The [Dataset Inventory](datasets.md) lists the main areas in the pool.

My media folder is organized as:

```text
/Vault/Media
├── data
├── movies
└── tv shows
```

Jellyfin uses the `movies` and `tv shows` folders for its movie and television libraries. The folders are directories within the media area, not separate ZFS datasets.

## Snapshot schedule

These recurring snapshot tasks were configured in TrueNAS when I documented the system:

![Snapshots](../images/Snapshots.png)

| Dataset / workload | Daily snapshots | Weekly snapshots |
|---|---|---|
| Immich | Yes | Yes |
| Media library | Yes | Yes |
| AMP | Yes | Yes |
| Nginx Proxy Manager | — | Yes |
| Dockge | — | Yes |
| Jellyfin | — | Yes |
| Virtual-machine storage | — | Yes |
| ISO library | — | Yes |

I have not included retention periods in this overview. Snapshot scheduling and retention are separate settings, and the schedule alone does not describe how long each recovery point is kept.

## Recovery considerations

ZFS snapshots give me local recovery points for some accidental changes or deletions. Because they are stored on the same pool, they do not protect against pool loss, theft, or major hardware failure. An independent backup copy and a tested restore process are important parts of a complete data-protection plan.

I keep drive serial numbers, device identifiers, host addressing, network interfaces, DNS settings, management URLs, credentials, VPN configuration, and routing details out of this public overview.
