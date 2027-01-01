# Olymp – Services

Main server: runs the apps and stores their data.

| | |
|---|---|
| Hardware | Lenovo ThinkCentre M920q |
| Processor | Intel Core i5-9500T |
| Memory | 16 GB |
| System | Ubuntu Server 24.04 LTS |
| System disk | 256 GB NVMe, LUKS-encrypted |
| Data disk | Tresor: Samsung T7 Shield 1 TB, LUKS-encrypted |

## Role

Olymp runs the apps and is the only entry point to them. Caddy accepts HTTPS
and forwards each subdomain to the right container.

| Container | Purpose |
|---|---|
| Caddy | Reverse proxy, HTTPS certificates |
| `panoptes` | ntfy server for push notifications |
| `olymp-dashboard` | Nous dashboard |
| `pallas` | Pallas |
| `daedalus` | 3D twin of the apartment, voice journal |
| `kleis` | Lock for the wall panel, approvals on the phone |

## Setup, in short

1. Install Ubuntu Server with full-disk encryption.
2. Create the user, allow SSH by key only, enable UFW, fail2ban and automatic
   security updates.
3. Install Docker with Compose.
4. Encrypt the external SSD with LUKS and mount it at `/mnt/tresor`.
5. Start Caddy, then the apps. Templates are in the
   [olymp repository](https://github.com/NoahRolli/olymp/tree/main/infra).

## Good to know

After a restart the system disk and the Tresor must be unlocked by hand.
See [Operations](../operations.md#restarting-olymp).
