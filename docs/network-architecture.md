# Network Architecture

I designed my home network to separate general household devices from the systems and services I run in the lab. Segmentation helps me organize traffic, limit unnecessary access between device groups, and keep infrastructure management separate from services intended for regular users.

This page documents the design at a high level. I do not publish live IP addresses, subnet ranges, firewall rules, routing details, or management endpoints.

## Main components

| Component | How it fits into my network |
|---|---|
| UniFi Gateway | Routes traffic between network segments and provides internal DNS |
| Managed switching | Connects wired devices and carries segmented network traffic |
| Wireless bridge and access infrastructure | Provides connectivity where a direct wired uplink is not available |
| TrueNAS host | Provides shared storage and hosts applications |
| Client devices | Access services and provide administration workstations |
| Authentik | Provides identity and authentication services |
| Nginx Proxy Manager | Routes selected application requests and handles TLS termination |
| Public DNS provider | Resolves names for services I make available remotely |

## VLAN segmentation

I use VLANs to separate device groups by purpose. The identifiers and general roles are suitable for this overview; I keep the associated addressing and policy configuration private.

![VLANs](../images/VLAN IDS.png)

| Network role | VLAN ID | Purpose |
|---|---:|---|
| Default | 1 | Main network and general devices |
| Guest | 51 | Guest devices and visitors |
| IoT | 52 | Smart-home and IoT equipment |
| Trusted Devices | 53 | My trusted personal devices |
| Servers | 60 | Hosts and services supporting my home lab |

## DNS design

My network uses the UniFi Gateway for internal DNS and a public DNS provider for remote service access.

- Devices at home use internal DNS for private service names.
- Public DNS supports remote access to the Immich service.
- Internal and public DNS have different roles; I do not publish actual records, addresses, hostnames, or resolver configuration.

## Conceptual traffic flow

```text
Devices on my home network
        |
        v
UniFi Gateway and internal DNS
        |
        +------> TrueNAS and hosted applications
        |
        +------> Internal services and administration

Family devices away from home
        |
        v
Public DNS and remote-access path
        |
        v
Immich
```

This diagram shows the intended high-level relationships, not the actual firewall policy, routes, DNS records, or reachable endpoints.

## Security boundaries

I keep the following details out of this public repository:

- Firewall rules, policy exports, and inter-VLAN access details.
- NAT, port-forwarding, and destination translation settings.
- GeoIP or country-based filtering configuration.
- Gateway administration settings and credentials.
- VPN configuration, keys, and peer details.
- Private IP addresses, subnet ranges, internal DNS records, and live hostnames.
- Management-interface exposure paths and public origin addresses.

The purpose of this documentation is to demonstrate how I organize and think about network segmentation without publishing a working map of the security controls protecting my home network.
