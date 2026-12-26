# Services

Every program on the servers, with a link to its project. Most of them
run in Docker.

## Self-built

| Program | Node | Purpose |
|---|---|---|
| [Nous dashboard](https://github.com/NoahRolli/olymp) | Olymp | Status of all nodes |
| [Pallas](https://github.com/NoahRolli/pallas) | Olymp | Knowledge, notes, encrypted journal |
| Daedalus ([private](#why-daedalus-is-private)) | Olymp | 3D twin of the apartment, voice command journal |
| [Metis](https://github.com/NoahRolli/metis) | Talos | Corrects and runs voice commands |
| [Nous panel](wall-panel.md) | Talos | Start page on the wall panel, runs directly on Talos |
| Nous agent | Thoth, Talos | Sends load and temperature to the dashboard, systemd service |
| Panoptes scripts | All | Alerts for logins, updates and failed backups, systemd timers |
| Nous backup | All | [Encrypted nightly backups](operations.md#backups), systemd timer |
| Kedalion | Olymp | Personal agent, in development |

### Why Daedalus is private

Daedalus contains the real floor plan of my apartment and the position of the
devices in it. For security reasons it stays private until further notice.

Before it can be published:

1. Create a sample apartment with invented rooms and devices.
2. Move the real floor plan out of the code, so that it exists only on the
   server.
3. Start the public repository with a fresh history that never contained the
   real data.
4. Take screenshots of the sample apartment only.

## Open source

| Program | Node | Purpose |
|---|---|---|
| [Caddy](https://caddyserver.com) | Olymp | Reverse proxy, HTTPS |
| [ntfy](https://ntfy.sh) | Olymp | Push notifications, called Panoptes here |
| [Ollama](https://ollama.com) | Thoth | Runs the language models |
| [Whisper](https://github.com/OHF-Voice/wyoming-faster-whisper) | Thoth | Speech to text |
| [Piper](https://github.com/OHF-Voice/wyoming-piper) | Thoth | Text to speech |
| [Home Assistant](https://www.home-assistant.io) | Talos | Smart home hub |
| [Mosquitto](https://mosquitto.org) | Talos | MQTT broker |
| [Zigbee2MQTT](https://www.zigbee2mqtt.io) | Talos | Lamps and plugs |
| [Music Assistant](https://www.music-assistant.io) | Talos | Music |
| [ESPHome](https://esphome.io) | Talos | Firmware for the voice satellites |

## Base

| Program | Where | Purpose |
|---|---|---|
| [Docker](https://www.docker.com) | Olymp, Thoth, Talos | Runs the services |
| [WireGuard](https://www.wireguard.com) | Aigis | Access from outside |
| [age](https://github.com/FiloSottile/age) | Olymp, Talos | Encrypts the backups |

## Voice command, step by step

```mermaid
flowchart LR
    mic[Voice PE<br/>wake word] --> stt[Whisper<br/>Thoth]
    stt --> metis[Metis<br/>Talos]
    metis -->|clear| ha[Home Assistant]
    metis -->|unclear| ask[Asks back]
    ha --> lamp[Lamp switches]
    ha --> tts[Piper<br/>Thoth] --> speaker[Speaker]
```

Simple commands never go through the language model. This keeps them fast and
stops the model from inventing actions.

## Node monitoring

Thoth and Talos each run a small read-only agent. Every ten seconds it sends
load, temperature, memory and containers to the dashboard over HTTPS. The
agent opens no port and accepts no commands.
