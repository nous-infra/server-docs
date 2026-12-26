# Operations

## Restarting Olymp

The system disk and the Tresor are encrypted, so a restart needs two
passphrases.

1. Enter the system passphrase on the monitor connected to Olymp.
2. Log in and find the name of the Tresor. It can change between restarts:

   ```bash
   lsblk
   ```

3. Unlock and mount it. Replace `sdX` with the name from step 2:

   ```bash
   sudo cryptsetup open /dev/sdX tresor && sudo mount /dev/mapper/tresor /mnt/tresor
   ```

4. Restart the apps that use it. They started before the Tresor was there:

   ```bash
   docker restart pallas olymp-dashboard daedalus
   ```

5. Check that all containers are up:

   ```bash
   docker ps
   ```

Never run `luksFormat` here. It erases the disk.

If the passphrase is refused, check the keyboard layout first. There is no
limit on attempts.

## Restarting Thoth and Talos

Both come back without help. Check with `docker ps`:

- Thoth: Whisper and Piper
- Talos: Home Assistant, Mosquitto, Zigbee2MQTT, Music Assistant, Metis

A container that was stopped by hand stays stopped after a restart
(`unless-stopped`). If Mosquitto is down, Zigbee2MQTT fails too, so start
Mosquitto first.

## Alerts

Panoptes is an ntfy server on Olymp. It sends push messages to the phone:

| Alert | When |
|---|---|
| ☠️ Security updates | Daily check at 08:00 UTC |
| ❗ Updates | Daily check at 08:00 UTC |
| SSH login | At every login on a node |

Each node has its own account, which can only write.

## Backups

Every night Olymp and Talos send an encrypted copy to Thoth.

| Copy | Where | How often | Status |
|---|---|---|---|
| Local | Thoth, encrypted with `age` | Every night, automatic | Running |
| Offsite | Second encrypted SSD, kept outside the apartment | Monthly, by hand | Planned |

- **Olymp:** all data on the Tresor, including Pallas and Daedalus, and the
  settings of the services.
- **Talos:** Home Assistant, Zigbee2MQTT, Mosquitto, Music Assistant and the
  settings of Metis and the panel.
- Databases are copied with the SQLite backup function and checked. A plain
  file copy can miss the newest entries.
- The servers hold only the public key. The private key is stored elsewhere;
  without it no backup can be opened.
- Olymp and Talos can only deliver to Thoth. They cannot read or delete there.
- Thoth keeps 7 daily, 4 weekly and 6 monthly copies.

### Alerts

Panoptes reports a failed backup. Thoth also checks every morning and warns
when a node has sent nothing for 36 hours.

### Restore test

A backup counts only after it has been restored once. A script on the laptop
decrypts a copy into a temporary folder, checks every database and deletes the
folder again. Repeat this every month.

| Date | Node | Result |
|---|---|---|
| 26 December 2026 | Talos | All databases intact |
| 26 December 2026 | Olymp | All databases intact, journal key file matches |

The offsite SSD will be connected only while copying. This also protects it
from mistakes and malware.
