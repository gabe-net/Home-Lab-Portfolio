# Applications in My Home Lab

These are the services I currently run or maintain in my home lab. I use them to learn about application hosting, container management, storage, identity, remote access, and ongoing maintenance.

![TrueNAS Apps](../images/TruenasApps.png)

## Application inventory

| Application | What I use it for | Status |
|---|---|---|
| Homarr | Organizing my apps into one interface allowing monitoring and quick access to those apps | In use |
| Jellyfin | Organizing and streaming my personal media library | In use |
| Immich | Self-hosted photo and video library for my family | In use; remote access enabled |
| Authentik | Identity provider and authentication integrations | Disabled |
| Nginx Proxy Manager | Reverse proxy and TLS certificate management | In use |
| Dockge | Managing Docker Compose stacks | In use |
| AMP | Managing my game server instances | In use |
| OpenGym | Self-hosted workout and exercise application | In use |
| PostgreSQL | Practicing relational database concepts and SQL | Separate learning environment |

## TrueNAS

TrueNAS SCALE is the foundation of my storage and application environment. I use it to organize data with ZFS, host applications, and manage storage for services such as Immich and Jellyfin.

## Homarr

I use Homarr to organize and monitor the status of my apps on a single interface that doesn't require me to remember all of their IP's and port numbers. It also has non app related features such as a calendar, weather domain monitoring and many more options I can tweak or add.

## Jellyfin

![Jellyfin](../images/Jellyfin.png)

I use Jellyfin to organize and stream my movie and television libraries. My media folder contains the `movies`, `tv shows`, and `data` folders. Jellyfin uses the movie and television folders as its libraries.

I regularly explore Jellyfin's plugin ecosystem and interface options. Testing plugins and adjusting the experience helps me understand how a self-hosted media platform can be maintained and tailored to fit my needs.

## Immich

Immich is my self-hosted photo and video platform. I make it available remotely so family members can access the shared photo experience when they are away from my local network.

The service is hosted on my TrueNAS system and uses my reverse-proxy and DNS setup for remote access. I am continuing to improve the authentication and security design while keeping the family experience straightforward.

See [Immich Remote Access and Security](immich-remote-access.md) for more about the design and my current work.

## Authentik

I run Authentik as an identity provider for authentication integrations. It is part of my effort to centralize identity-related services instead of configuring every application in isolation.

I am working through application integrations and testing their sign-in behavior. At the current moment I have disabled Authentik due to a bug causing sign in problems with Immich. I do not treat an integration as complete until the full sign-in flow works as expected.

## Nginx Proxy Manager

I use Nginx Proxy Manager as the reverse proxy for selected applications, including Jellyfin and Immich. It also manages my TLS certificates for the hostnames I use.



## Dockge

![Dockge](../images/Dockge.png)

Dockge is where I manage my Docker Compose stacks. I use it for services that I deploy and maintain outside the standard TrueNAS application interface, including my game-server environment.

## AMP and game servers

I use AMP to manage game server instances. My AMP deployment runs through a custom Docker Compose setup managed with Dockge, rather than as a standard TrueNAS application. The deployment is based on [AMP-dockerized by MitchTalmadge](https://github.com/MitchTalmadge/AMP-dockerized).

| Game server | Setup | Current state |
|---|---|---|
| Minecraft Family Server | Vanilla; remote connectivity through a playit.gg tunnel | Online |
| Vintage Story (VintageServer) | Vanilla; remote connectivity through PortWarp | Online |

I manage the play.it agent through Dockge as a Compose service. The Vintage Story server currently runs vanilla; I have been experimenting with mods which help create slightly elevated resource use which has shown any problems so far.

## OpenGym

![OpenGym](../images/OpenGym.png)

OpenGym is an open-source workout application that I host on TrueNAS. I can access it from my phone while connected to my home network through my VPN. It includes workout guides, scheduling, and recommendations based on the workout days I set.

I chose to self-host it because it gives me a straightforward way to organize workouts without relying on a paid fitness subscription.

## PostgreSQL learning environment

I maintain a separate PostgreSQL instance for learning relational database design and practicing SQL. I use it to work on queries and database concepts; it is not a shared backend for the other applications in my lab.

## What I learn from running these services

Maintaining these applications gives me practical experience with container deployments, persistent storage, service dependencies, DNS, reverse proxies, TLS, authentication, updates, and troubleshooting. I document the architecture here while keeping live configuration and sensitive access details private. I have also learned the basics of docker containers by using Dockge as well as TrueNAS's built in docker which has shown me differences but all around similar experiences just with more customizability with Dockge. This difference is most likely due to Dockge being a dedicated docker program unlike TrueNAS which is NAS software.
