# Services

Every program on the servers, with a link to its project. Most of them
run in Docker.

## Self-built

| Program | Node | Purpose |
|---|---|---|
| [Nous dashboard](https://github.com/NoahRolli/olymp) | Olymp | Status of all nodes |
| [Pallas](https://github.com/NoahRolli/pallas) | Olymp | Knowledge, notes, encrypted journal |
| [Daedalus](https://github.com/NoahRolli/daedalus) | Olymp | 3D twin of the apartment with live lamps, windows and robot arm, voice command journal |
| Kleis | Olymp | [Lock for the wall panel](wall-panel.md#lock), approval by Face ID on the phone |
| [Metis](https://github.com/NoahRolli/metis) | Talos | Corrects and runs voice commands, holds conversations |
| [Skylla](https://github.com/NoahRolli/skylla) | Skylla | Control panel for the robot arm |
| [Argos](https://github.com/NoahRolli/argos) | Thoth | Recognises faces and objects for Skylla |
| [Nous panel](wall-panel.md) | Talos | Start page on the wall panel, runs directly on Talos |
| Nous agent | Thoth, Talos | Sends load and temperature to the dashboard, systemd service |
| Panoptes scripts | All | Alerts for logins, updates and failed backups, systemd timers |
| Nous backup | All | [Encrypted nightly backups](operations.md#backups), systemd timer |
| Kedalion | Olymp | Personal agent, in development |

### How Daedalus stays private

The real floor plan of my apartment and the position of the devices in it are
not public. The code is, because the two are kept apart:

1. The public repository only contains an invented flat. All pictures show it.
2. The real model is a separate file on the encrypted Tresor.
3. The public repository started with a fresh history that never contained the
   real data.
4. A script runs before every deployment and stops if something from the real
   apartment appears in the code.

## Open source

| Program | Node | Purpose |
|---|---|---|
| [Caddy](https://caddyserver.com) | Olymp | Reverse proxy, HTTPS |
| [ntfy](https://ntfy.sh) | Olymp | Push notifications, called Panoptes here |
| [Ollama](https://ollama.com) | Thoth | Runs the language models |
| [Whisper](https://github.com/OHF-Voice/wyoming-faster-whisper) | Thoth | Speech to text |
| [Kokoro](https://github.com/remsky/Kokoro-FastAPI) | Thoth | Text to speech, the voice of Metis |
| [Piper](https://github.com/OHF-Voice/wyoming-piper) | Thoth | Text to speech, used if Kokoro is not available |
| [SearXNG](https://docs.searxng.org) | Talos | Web search for Metis, reachable on Talos only |
| [Home Assistant](https://www.home-assistant.io) | Talos | Smart home hub |
| [Mosquitto](https://mosquitto.org) | Talos | MQTT broker |
| [Zigbee2MQTT](https://www.zigbee2mqtt.io) | Talos | Lamps and plugs |
| [Music Assistant](https://www.music-assistant.io) | Talos | Music |
| [ESPHome](https://esphome.io) | Talos | Firmware for the voice satellites |

## Base

| Program | Where | Purpose |
|---|---|---|
| [Docker](https://www.docker.com) | Olymp, Thoth, Talos | Runs most services |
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
    ha --> tts[Kokoro<br/>Thoth] --> speaker[Speaker]
```

Simple commands never go through the language model. This keeps them fast and
stops the model from inventing actions.

## Web search by voice

Only on request ("search the web for ..."). The language model never decides
by itself that something goes to the internet.

1. The language model repairs misheard search words.
2. Metis asks SearXNG, which passes only these words to a search engine.
3. The language model answers from the results and names the source.

Text from web pages is treated as a quote. It cannot switch anything, because
the language model controls no devices.

## Node monitoring

Thoth and Talos each run a small read-only agent. Every ten seconds it sends
load, temperature, memory and containers to the dashboard over HTTPS. The
agent opens no port and accepts no commands.
