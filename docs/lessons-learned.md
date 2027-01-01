# Lessons Learned

Problems that cost time, and what solved them.

## Network and Docker

| Problem | Solution |
|---|---|
| Published Docker ports ignore UFW | Publish no port; use a shared network with Caddy |
| Zigbee2MQTT cannot reach the broker | Use the container name instead of the host IP |
| Devices in the IoT VLAN have no route | Enable "Allow Internet Access" in UniFi, otherwise no default route is handed out |
| Local names do not resolve on the laptop | A commercial VPN replaced the DNS server; turn it off |
| A node resolves a local name to the public IP | It uses an external DNS server; add the name to `/etc/hosts` |

## Linux

| Problem | Solution |
|---|---|
| SSH port change has no effect on newer Ubuntu | SSH is started by `ssh.socket`; manual changes conflict with its generator |
| Login alert cannot read its token | PAM scripts run as the user who logs in, not as root |
| A copied database lacks the newest entries | SQLite keeps them in a `-wal` file; use its backup function |
| A backup script was written but never switched on | A second machine checks that new backups arrive |
| Tresor not found after a restart | The device name changes; always run `lsblk` first |

## AI and voice

| Problem | Solution |
|---|---|
| Whisper hears "bad room" instead of "bedroom" | Larger model, plus a correction service |
| The language model reports actions that never happened | It no longer controls devices; Metis checks and switches |
| A spoken answer cannot be interrupted | Music Assistant cannot stop announcements; play long answers as normal media |
| Metis needed 15 seconds before it listened again | The media player of the satellite was stuck; it now notices this and restarts |
| The model claims to remember earlier talks | Tell it in its instructions that every conversation starts empty |
| The wake word is missed while Metis speaks | Lower the speech volume |
| A search engine refuses automatic requests | Test each engine on its own and keep the ones that answer |
| Names in search words are misheard | Let the local model repair them, but accept small changes only |
| Wake word training fills the disk | Plan 60 to 70 GB, or train with one voice engine only |

## Robot arm

| Problem | Solution |
|---|---|
| Image recognition runs although nobody uses the arm | The motors still held after a restart, which counted as active; cameras now run only when needed |
| OpenCV does not see the Raspberry Pi camera | It needs libcamera; `rpicam-vid` delivers finished JPEG images |
| Detailed CAD parts slow down the 3D model | Simplify the meshes; a tenth of the triangles looks almost the same |

## Working method

- Check which machine the terminal is on before running a command.
- Change one thing, test it, then continue.
