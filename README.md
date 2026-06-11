# The Homelab

A self-hosted media and network-services stack running as 15 containers on a single
virtualised Linux host. This repo is the public, sanitised write-up — architecture and
tooling, no addresses or configuration.

**Live page:** https://ray98872.github.io/homelab/

## Highlights

- **Zero inbound ports** — remote access rides a Tailscale mesh; one service is
  selectively published via Tailscale funnel behind its own login
- **Fail-closed downloads** — the download clients share the Gluetun VPN container's
  network namespace; if the tunnel drops they have no route out at all
- **Declarative everything** — two Docker Compose projects define the entire stack;
  images are version-pinned and updated deliberately (Diun notifies, nothing self-updates)
- **Self-healing** — healthchecks on every service, with a sidecar (Deunhealth) that
  restarts anything unhealthy; Homepage dashboards the lot
- **Hardware transcoding in a VM** — Intel iGPU PCI passthrough gives Jellyfin
  QuickSync transcode and GPU HDR tone-mapping inside a KVM guest on a 6 GB RAM budget

## The stack

| Layer | Services |
|---|---|
| Acquisition & management | Sonarr, Radarr, Lidarr, Bazarr, Prowlarr, qBittorrent, NZBGet, Recyclarr |
| Playback & requests | Jellyfin, Seerr |
| Network & platform | Pi-hole, Gluetun, Homepage, Diun, Deunhealth |

## Privacy note

This write-up was generated from the live system and deliberately excludes secrets,
addresses, ports, domains, hostnames, usernames, file paths, and raw configuration.
When in doubt, it was left out.

---

Part of [ray98872](https://github.com/ray98872)'s portfolio.
