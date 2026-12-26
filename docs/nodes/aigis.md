# Aigis – Gateway

Router and firewall of the home network.

| | |
|---|---|
| Hardware | Ubiquiti UniFi Cloud Gateway Ultra |
| Access point | Ubiquiti UniFi U7 Lite |
| Upstream | ISP router in front of the gateway |

## Role

- Routes and separates the networks (main, IoT, guests)
- Firewall between the networks
- WireGuard server for access from outside

## Setup, in short

1. Connect the gateway behind the ISP router.
2. Create the networks: main, IoT (VLAN 20), guests.
3. Set the firewall rules between them, see [Network](../network.md).
4. Enable WireGuard and create one client per device.
5. Keep the public address current with dynamic DNS (DuckDNS).
