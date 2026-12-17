# TrueNAS Dataset Inventory

This page describes the main ZFS dataset organization on my TrueNAS system. The pool is named `Vault`. I use separate datasets to keep application data, media, installation files, and other storage areas organized.

## Dataset hierarchy

```text
Vault
├── immich
├── ISO
├── jellyfin
├── Media
├── nginx
├── opengym
├── portwarp
├── postgres
├── PterodactylPanel
├── VMs
└── WindowShare
```

The password-management service also has dedicated storage. I intentionally leave its dataset name and internal details out of this public inventory.

## Dataset overview

| Dataset | Purpose in my environment |
|---|---|
| `Vault/immich` | Storage associated with my Immich deployment |
| `Vault/ISO` | ISO images and installation media |
| `Vault/jellyfin` | Jellyfin application data and metadata |
| `Vault/Media` | Media files used by my media library |
| `Vault/nginx` | Nginx Proxy Manager application data |
| `Vault/opengym` | OpenGym application data |
| `Vault/portwarp` | Data for the PortWarp service used with my Vintage Story server |
| `Vault/postgres` | PostgreSQL learning-environment data |
| `Vault/PterodactylPanel` | Data from my previous Pterodactyl game-server setup; no longer active |
| `Vault/VMs` | Storage area for virtual-machine files |
| `Vault/WindowShare` | Files made available through my Windows file share |

The media area contains three folders: `data`, `movies`, and `tv shows`. Jellyfin uses `movies` and `tv shows` for its libraries. These are folders within the media area, not separate ZFS datasets.

## Capacity snapshot

These values were recorded from the TrueNAS interface during my inventory. They are a point-in-time snapshot, not guaranteed current usage.

| Dataset | Reported used space |
|---|---:|
| immich | 11.31 GiB |
| ISO | 3.06 GiB |
| jellyfin | 1.76 GiB |
| Media | 1.28 TiB |
| nginx | 2.98 MiB |
| opengym | 191.81 KiB |
| portwarp | 127.88 KiB |
| postgres | 14.26 MiB |
| PterodactylPanel | 5.05 MiB |
| VMs | 304.69 GiB |
| WindowShare | 12.21 GiB |

The interface showed approximately 1.86 TiB of pool capacity at the time of the inventory. Usage changes as I add, remove, and update data.

## Data organization and protection

I separate application data from the media library and other general storage. This makes it easier to understand which services use the pool and to consider the impact of maintenance or recovery work.

My snapshot tasks include daily and weekly snapshots for Immich, the media library, and AMP. Nginx Proxy Manager, Dockge, Jellyfin, virtual-machine storage, and the ISO library have weekly snapshot tasks.

Snapshots on the same pool are useful for recovering from some accidental changes, but they are not an independent backup. They do not protect against loss of the pool or the system itself. I treat independent backup and restore planning as a separate part of protecting important data.

I keep private mount paths, ACL exports, application environment files, authentication data, database contents, and password-management data out of this repository.
