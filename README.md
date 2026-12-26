# Nous – Server Documentation

How my home server was built, what runs on it, and where it is going.
Everything is self-hosted: local AI, smart home and personal apps. No service
is exposed to the internet; remote access works through WireGuard only.

![The finished rack](images/rack-front.jpg)

## Nodes

| Name | Hardware | Role |
|---|---|---|
| [Aigis](docs/nodes/aigis.md) | UniFi Cloud Gateway Ultra | Gateway, firewall, VLANs, VPN |
| [Olymp](docs/nodes/olymp.md) | Lenovo ThinkCentre M920q | Apps, reverse proxy, notifications |
| [Thoth](docs/nodes/thoth.md) | GMKtec EVO-X2, 64 GB | AI inference: language models and speech |
| [Talos](docs/nodes/talos.md) | Raspberry Pi 5, 8 GB | Home Assistant, Zigbee, wall panel |

The encrypted external SSD on Olymp is called **Tresor**. It holds all app data.

## Overview

```mermaid
flowchart TB
    net((Internet)) --> modem[ISP router] --> aigis[Aigis]
    phone[Phone / laptop away from home] -. WireGuard .-> aigis
    aigis --> olymp[Olymp<br/>apps, Caddy, ntfy]
    aigis --> thoth[Thoth<br/>Ollama, Whisper, Piper]
    aigis --> talos[Talos<br/>Home Assistant, Zigbee]
    aigis --> iot[IoT VLAN<br/>voice satellites]
    olymp --- tresor[(Tresor<br/>encrypted SSD)]
```

## Contents

1. [Building the rack](docs/rack.md)
2. [Network](docs/network.md)
3. [Services](docs/services.md): what runs where
4. [Security](docs/security.md)
5. [Operations](docs/operations.md): restart, updates, alerts, backups
6. [Lessons learned](docs/lessons-learned.md)
7. [Roadmap](docs/roadmap.md)

## Related projects

These apps run on the server but are not part of it. Each has its own repository.

| Project | What it is |
|---|---|
| [Pallas](https://github.com/NoahRolli/pallas) | Personal knowledge management with local AI |
| [Metis](https://github.com/NoahRolli/metis) | Local voice assistant |
| [Nous dashboard](https://github.com/NoahRolli/olymp) | Status of all nodes in one place |
| Kedalion | Personal agent, in development |
| Daedalus | 3D twin of the apartment, no repository yet |

## Rules for this repository

- No passwords, tokens or keys, not even old ones.
- No IP addresses, SSH ports or hostnames. Placeholders look like `<olymp>`.
- No open security findings. They are tracked privately until fixed.
- Remove location data from photos before committing.
- English, simple sentences, at most 250 lines per file.
