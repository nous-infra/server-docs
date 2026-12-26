# Services

| Service | Node | Purpose | More |
|---|---|---|---|
| Caddy | Olymp | HTTPS and routing | [Network](network.md) |
| Nous dashboard | Olymp | Status of all nodes | [Repository](https://github.com/NoahRolli/olymp) |
| Pallas | Olymp | Knowledge, notes, journal | [Repository](https://github.com/NoahRolli/pallas) |
| Daedalus | Olymp | 3D twin of the apartment | |
| Panoptes | Olymp | Push notifications (ntfy) | [Operations](operations.md#alerts) |
| Ollama | Thoth | Language models | [Thoth](nodes/thoth.md) |
| Whisper, Piper | Thoth | Speech in and out | [Thoth](nodes/thoth.md) |
| Home Assistant | Talos | Smart home | [Talos](nodes/talos.md) |
| Mosquitto, Zigbee2MQTT | Talos | Lamps and plugs | [Talos](nodes/talos.md) |
| Metis | Talos | Corrects voice commands | [Repository](https://github.com/NoahRolli/metis) |
| Music Assistant | Talos | Music | [Talos](nodes/talos.md) |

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
