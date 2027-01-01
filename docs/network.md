# Network

| Network | Used by | Rule |
|---|---|---|
| Main | Olymp, Thoth, Talos, Skylla, own devices | Trusted, but every node has its own firewall |
| IoT (VLAN 20) | Voice satellites | Separate; reaches only what it needs |
| Guests | Visitors | Separate |
| VPN | Phone and laptop away from home | WireGuard, ends on Aigis |

## How a request reaches an app

```mermaid
sequenceDiagram
    participant D as Device (home or VPN)
    participant C as Caddy on Olymp
    participant A as App container
    D->>C: HTTPS to the app's subdomain
    C->>C: End HTTPS, choose app by subdomain
    C->>A: Forward inside a Docker network
    A-->>D: Login page or content
```

- No port is forwarded from the internet.
- Certificates come from Let's Encrypt with the DNS-01 challenge through
  DuckDNS, so no open port is needed for them either.
- A wildcard certificate keeps the names of the apps out of public logs.

## Docker and the firewall

Ports published by Docker bypass UFW. Therefore apps publish no port at all
and share a private Docker network with Caddy. Pallas is the exception: it
uses the host network, and UFW allows only Caddy's network to reach it.
