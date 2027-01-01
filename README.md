# Nous – Server Documentation

How my home server was built, what runs on it, and where it is going.
Everything is self-hosted: local AI, smart home and personal apps. No service
is exposed to the internet; remote access works through WireGuard only.

![The finished rack](images/rack-front.jpg)

## The machines

Five devices run around the clock. Each has a name from mythology and one job.

| Name | In plain words | Hardware |
|---|---|---|
| [Aigis](docs/nodes/aigis.md) | **Router and firewall.** Separates the networks and lets me in from outside through a VPN | Ubiquiti UniFi Cloud Gateway Ultra, Wi-Fi: UniFi U7 Lite |
| [Olymp](docs/nodes/olymp.md) | **Main server.** Runs my own apps and stores their data | Lenovo ThinkCentre M920q, Intel Core i5-9500T, 16 GB, 256 GB NVMe SSD |
| [Thoth](docs/nodes/thoth.md) | **AI computer.** Runs the language models and understands speech | GMKtec EVO-X2, AMD Ryzen AI Max+ 395, 64 GB shared memory |
| [Talos](docs/nodes/talos.md) | **Smart home controller.** Switches the lights and drives the wall panel | Raspberry Pi 5, 8 GB, Sonoff ZBDongle-E for Zigbee |
| [Skylla](docs/nodes/skylla.md) | **Robot arm controller.** Moves the arm on my desk and reads its two cameras | Raspberry Pi 5, 4 GB, SO-101 robot arm |

**Tresor** is the encrypted external SSD on Olymp that holds the app data
(Samsung T7 Shield, 1 TB).

The **[wall panel](docs/wall-panel.md)** is a Minix SF10T touch screen connected
to Talos. It opens all apps with one tap or by voice.

## Overview

```mermaid
flowchart TB
    net((Internet)) --> modem[ISP router] --> aigis["<b>Aigis</b><br/>Router and firewall<br/><i>UniFi Cloud Gateway Ultra</i>"]
    phone[Phone or laptop<br/>away from home] -. WireGuard VPN .-> aigis
    aigis --> olymp["<b>Olymp</b><br/>Main server: apps and data<br/><i>Lenovo ThinkCentre M920q</i>"]
    aigis --> thoth["<b>Thoth</b><br/>AI: language models, speech<br/><i>GMKtec EVO-X2</i>"]
    aigis --> talos["<b>Talos</b><br/>Smart home controller<br/><i>Raspberry Pi 5</i>"]
    aigis --> skylla["<b>Skylla</b><br/>Robot arm controller<br/><i>Raspberry Pi 5</i>"]
    aigis --> iot["<b>IoT network</b><br/>Voice assistants,<br/>kept separate"]
    talos --- panel["<b>Wall panel</b><br/>Touch screen for all apps<br/><i>Minix SF10T</i>"]
    olymp --- tresor[("<b>Tresor</b><br/>Encrypted SSD<br/><i>Samsung T7 Shield</i>")]
    olymp -. nightly backup .-> thoth
    talos -. nightly backup .-> thoth
```

## What runs here

| Area | Programs |
|---|---|
| Own apps | [Pallas](https://github.com/NoahRolli/pallas), [Metis](https://github.com/NoahRolli/metis), [Nous dashboard](https://github.com/NoahRolli/olymp), [Skylla](https://github.com/NoahRolli/skylla), [Daedalus](https://github.com/NoahRolli/daedalus), Kleis |
| AI | [Ollama](https://ollama.com), [Whisper](https://github.com/OHF-Voice/wyoming-faster-whisper), [Kokoro](https://github.com/remsky/Kokoro-FastAPI), [Piper](https://github.com/OHF-Voice/wyoming-piper), [Argos](https://github.com/NoahRolli/argos) |
| Smart home | [Home Assistant](https://www.home-assistant.io), [Zigbee2MQTT](https://www.zigbee2mqtt.io), [Mosquitto](https://mosquitto.org), [Music Assistant](https://www.music-assistant.io), [ESPHome](https://esphome.io) |
| Infrastructure | [Caddy](https://caddyserver.com), [ntfy](https://ntfy.sh), [SearXNG](https://docs.searxng.org), [Docker](https://www.docker.com), [WireGuard](https://www.wireguard.com) |

The full list, with the node each program runs on, is in
[Services](docs/services.md).

## Contents

1. [Building the rack](docs/rack.md)
2. [Network](docs/network.md)
3. [Services](docs/services.md): what runs where
4. [Security](docs/security.md)
5. [Wall panel](docs/wall-panel.md)
6. [Operations](docs/operations.md): restart, updates, alerts, backups
7. [Lessons learned](docs/lessons-learned.md)
8. [Roadmap](docs/roadmap.md)

## Related projects

These apps run on the server but are not part of it. Most have their own repository.

| Project | What it is |
|---|---|
| [Pallas](https://github.com/NoahRolli/pallas) | Personal knowledge management with local AI |
| [Metis](https://github.com/NoahRolli/metis) | Local voice assistant |
| [Nous dashboard](https://github.com/NoahRolli/olymp) | Status of all nodes in one place |
| [Skylla](https://github.com/NoahRolli/skylla) | Control panel for the robot arm |
| [Argos](https://github.com/NoahRolli/argos) | Image recognition for the robot arm |
| [Daedalus](https://github.com/NoahRolli/daedalus) | Live 3D twin of the apartment, shown with an invented flat |
| Kedalion | Personal agent, in development |
| Kleis | Lock for the wall panel, private |

## What the names mean

| Name | Origin | Why it fits |
|---|---|---|
| Nous | Greek for mind | The whole system |
| Aigis | Protective shield of Zeus and Athena | Firewall |
| Olymp | Home of the Greek gods | Home of the apps |
| Thoth | Egyptian god of writing and knowledge | AI |
| Talos | Bronze giant who guarded Crete | Automation at home |
| Panoptes | The giant with a hundred eyes | Alerts |
| Pallas | Epithet of Athena, goddess of wisdom | Knowledge app |
| Metis | Goddess of wise counsel | Voice assistant |
| Daedalus | Master builder of the labyrinth | 3D model of the apartment |
| Orpheus | Musician whose songs moved stones | Music streamer |
| Skylla | Sea monster with many long necks | Robot arm |
| Argos | Another name of the giant who sees everything | Image recognition |
| Kleis | Greek for bolt or key | Panel lock |
| Kedalion | Guide who sat on blind Orion's shoulders | Personal agent |

## Rules for this repository

- No passwords, tokens or keys, not even old ones.
- No IP addresses, SSH ports or hostnames. Placeholders look like `<olymp>`.
- No open security findings. They are tracked privately until fixed.
- Remove location data from photos before committing.
- English, simple sentences, at most 250 lines per file.

## Copyright

© 2026 Noah Rolli. All rights reserved. The documentation is public so that
you can read it. Please ask me before you copy or reuse it.
