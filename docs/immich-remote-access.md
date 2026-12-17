# Immich Remote Access and Security

## Why I run Immich

I run Immich on my TrueNAS system as a self-hosted photo and video library for my family. Remote access is enabled so family members can use it when they are away from home. This project has given me practical experience with DNS, reverse proxies, TLS certificates, application authentication, and the trade-offs involved in exposing a self-hosted service to the internet.

## Current architecture

The remote-access path uses several components:

- **Immich** hosts the photo and video service on my TrueNAS system.
- **Nginx Proxy Manager** acts as the reverse proxy for selected applications and handles TLS certificates.
- **Public DNS** allows remote devices to resolve the Immich service name.
- **UniFi Gateway DNS** handles internal name resolution for devices on my home network.
- **Authentik** is part of my identity and authentication work.

I keep actual hostnames, DNS records, IP addresses, origin destinations, proxy rules, gateway policies, and credentials private.

## How DNS fits into the design

I use public and internal DNS for different purposes.

| DNS component | How I use it |
|---|---|
| Public DNS provider | Resolves the Immich service name for remote family access |
| UniFi Gateway DNS | Provides internal name resolution for devices at home |

The public documentation does not include actual DNS records, resolver addresses, internal hostnames, or public service URLs.

## Authentication and security work

Remote access is useful for my family, but it also means I need to pay attention to the security of the application and the path leading to it. I am working on strengthening the sign-in experience and reducing unnecessary exposure without making the service difficult for family members to use.

Authentik is deployed in my environment and is part of the identity architecture I am developing. I am treating the Immich authentication integration as work in progress until I have validated the complete sign-in flow. I do not describe multi-factor authentication or external identity enforcement as protecting Immich unless that behavior has been tested end to end.

My ongoing security work includes:
- Keeping Immich, the reverse proxy, and related services updated.
- Using individual accounts rather than shared family credentials.
- Reviewing authentication behavior and access logs.
- Understanding how reverse-proxy and DNS changes affect remote and internal access.
- Avoiding accidental exposure of administrative interfaces or unrelated services.
- Preserving family access while reducing the public attack surface.

## Storage and recovery

Immich stores important family photos and videos, so protecting the data matters as much as securing remote access. I use ZFS snapshots as one recovery mechanism. Snapshots on the same storage pool are not an independent backup, so I treat separate backup copies and restore testing as important work beyond snapshot scheduling.

## What I keep private

This repository does not publish exact URLs, DNS records, IP addresses, gateway rules, proxy-host entries, access lists, firewall policies, management paths, OAuth secrets, tokens, signing keys, or recovery codes. The goal is to explain the architecture and the engineering decisions without exposing the live security perimeter.

## Current state

| Area | State |
|---|---|
| Immich hosted on TrueNAS | In use |
| Remote family access | In use |
| UniFi Gateway internal DNS | In use |
| Public DNS for remote service access | In use |
| Nginx Proxy Manager reverse proxy | In use |
| Authentik identity service | In use |
| Immich sign-in integration with Authentik | Being configured and tested |
| Additional restrictions on remote access | Under evaluation |
| Independent backup and restore process | Ongoing work |

My aim is to keep remote access convenient for my family while improving authentication, limiting exposure, and making sure important data can be recovered.
