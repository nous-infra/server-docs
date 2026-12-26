# Talos – Smart Home

| | |
|---|---|
| Hardware | Raspberry Pi 5, 8 GB |
| System | Raspberry Pi OS |
| Zigbee | Sonoff ZBDongle-E on a USB extension |
| Display | Minix SF10T touch panel |

## Role

| Service | Purpose |
|---|---|
| Home Assistant | Smart home hub and voice pipeline |
| Mosquitto | MQTT broker |
| Zigbee2MQTT | Connects lamps and plugs |
| Music Assistant | Music on the self-built streamer Orpheus |
| `metis` | Correction service for voice commands |
| ESPHome | Firmware for the voice satellites |
| Kiosk panel | Start page for all apps on the touch display |

Home Assistant runs as a Docker container, not as Home Assistant OS. This way
Talos stays a normal Linux machine like the other nodes.

## Zigbee settings that matter

- `adapter: ember` is required for this dongle.
- Channel 15. Pairing the IKEA lamps failed on channel 25.
- Zigbee2MQTT reaches the broker by container name: `mqtt://mosquitto:1883`.

## Devices

- 7 IKEA TRÅDFRI E14 lamps, group "Alexandria"
- 8 Philips Hue lamps, groups "kitchen" and "bedroom"
- 2 IKEA TRÅDFRI plugs for the plant lights
- 2 Home Assistant Voice PE: Metis 1 (living room), Metis 2 (bedroom)

## Wall panel

The touch display hangs on the wall and shows a start page with one tile per
app. The photo shows an early version from December 2026.

![Wall panel with the start page](../../images/wall-panel.jpg)
