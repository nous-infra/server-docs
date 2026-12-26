# Security

Three ideas guide the setup: nothing is reachable from the internet, data is
encrypted at rest, and an app that is configured wrongly must not start.

| Layer | Measure |
|---|---|
| Access from outside | WireGuard only, no port forwarding |
| Network | Separate networks for IoT and guests |
| Nodes | UFW closed by default, fail2ban, automatic security updates |
| SSH | Keys only, no passwords; every login sends an alert |
| Data | App data on the Tresor (LUKS) |
| Apps | Own login, HTTPS, rate limit |
| Containers | No published ports for apps where possible |

## Secrets

- Secrets are files on the server, readable only by the service that needs
  them. They are never part of a repository or an image.
- Where possible the server stores only a hash. Example: the monitoring token
  stays on the node, Olymp knows only its SHA-256 hash.
- Every commit is scanned for secrets first.
- A secret that appeared in a chat, a video or a terminal log is replaced.

## Rules for new apps

1. Put the app behind Caddy and publish no port.
2. Sign sessions with HMAC and compare them in constant time.
3. Set cookies to `Secure`, `HttpOnly` and `SameSite`.
4. Check the login file at startup and stop if it is missing or invalid.
5. Protect uploads against path traversal.
6. Run as a non-root user with a read-only file system.
