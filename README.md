# My Home Lab Infrastructure Portfolio

I built this home lab to get hands-on experience with networking, storage, Linux and Windows services, self-hosting, identity, and security. I learn by deploying real services, troubleshooting problems, improving the design, and documenting what I have built.

This repository is an overview of my homelab environment and the work I have done. It explains the architecture and tools without publishing live network addressing, firewall rules, credentials, or administrative access paths to not expose any unknown weak points in my system.

## What I have built

- **Storage and application hosting:** TrueNAS SCALE with ZFS for shared storage and self-hosted applications.
- **Media and photo services:** Jellyfin for media streaming and Immich for photo and video management.
- **Identity and remote access:** Authentik, Nginx Proxy Manager, DNS, and TLS certificates.
- **Container management:** Docker Compose deployments managed with Dockge, including my game-server environment.
- **Network segmentation:** A UniFi-based network with separate VLANs for guest, IoT, trusted-device, and server traffic.
- **Database practice:** A separate PostgreSQL environment for relational database concepts and SQL.

## Main platforms and services

| Platform / service | How I use it |
|---|---|
| TrueNAS SCALE | Main storage platform and application host |
| Homarr | App status and dashboard |
| Jellyfin | Organizes and streams my media library |
| Immich | Hosts my family photo and video library |
| Authentik | Provides identity and authentication services |
| Nginx Proxy Manager | Routes selected application traffic and manages TLS certificates |
| Dockge | Manages my Docker Compose stacks |
| AMP | Manages my game server instances |
| OpenGym | Self-hosted workout and exercise application |
| PostgreSQL | Separate environment for learning and practicing SQL |

PostgreSQL is a standalone learning environment, not the shared database backend for my other services.

## Repository layout

```text
.
├── README.md
├── docs/
│   ├── applications.md
│   ├── datasets.md
│   ├── immich-remote-access.md
│   ├── network-architecture.md
│   ├── storage-layout.md
│   └── truenas-overview.md
└── images/
    ├── Dockge.png
    ├── Homelab.jpeg
    ├── Jellyfin.png
    ├── OpenGym.png
    └── TruenasApps.png
```

## How I approach the lab

I treat the lab as a working environment, not just a collection of applications. When I add or change something, I consider its effect on network access, storage, permissions, backups, and the other services that depend on it. Troubleshooting is part of the learning process, and I record useful design decisions here.

I keep this repository separate from the live configuration. It does not include credentials, tokens, private keys, recovery codes, internal IP addressing, private DNS records, VPN peer details, firewall or NAT policies, or management endpoints.

## Current focus

I continue to improve remote-access security, authentication, storage protection, and service organization. Some services are already in daily use while parts of the access and recovery design are still being improved. The documentation describes the current state without presenting planned changes as completed work.
