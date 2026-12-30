# Monero RPC Gateway

A privacy-focused HAProxy gateway for Monero RPC with blockchain-aware health checks, automatic failover, load balancing, rate limiting, and real-time Prometheus and Grafana monitoring. Designed for resilient, high-availability public Monero nodes.

## Concept

Instead of connecting wallets to a single `monerod` instance, the gateway provides a consistent RPC entry point backed by multiple Monero daemons. It routes requests to healthy backends, removes unhealthy nodes from rotation, and automatically redirects traffic to another available node within the same transport pool.

## Architecture

<img width="1663" height="1245" alt="image" src="https://github.com/user-attachments/assets/958b70ba-85a7-477d-94fc-4e1e65e8982e" />


The illustrated Tier 0 deployment uses two HAProxy instances running in separate FreeBSD jails on the same host, connected locally through a Unix socket. Three independent backend pools handle HTTPS, Tor, and I2P traffic.

| Transport | Architecture |
| --- | --- |
| HTTPS | Wallet TLS terminates at the gateway on ports 443 and 18089. The gateway establishes new TLS connections to backend daemons with certificate and hostname verification. |
| Tor | RPC is carried over Tor to a dedicated pool of onion services. |
| I2P | RPC is carried through I2P to a dedicated I2P backend pool. |

Tor and I2P never fall back to clearnet. If a transport has no healthy backends, the gateway returns an error rather than switching transports. The illustrated deployment has four serving daemons across the three pools and a separate reference daemon used only for HTTPS health checks.

## Key features

- **Blockchain-aware health checks:** Compare daemon blockchain heights and block hashes to identify lagging or inconsistent backends, rather than relying on port availability alone.
- **Automatic failover:** Route new requests away from unhealthy daemons and restore eligible backends as they recover.
- **Load balancing:** Favor healthy backends with fewer active connections.
- **Rate limiting:** Protect daemon capacity and reduce the impact of excessive RPC traffic.
- **Transport isolation:** Separate HTTPS, Tor, and I2P routing pools, with no clearnet fallback for privacy-network requests.
- **Monitoring:** HAProxy statistics, Prometheus metrics, and Grafana dashboards make traffic, backend health, and blockchain synchronization visible in near real time.

## Privacy and availability

Wallet keys remain on the client. Because HTTPS is terminated at the gateway, the gateway can read RPC requests; TLS, Tor, and I2P do not eliminate the trust placed in a remote node. Running a personal Monero node remains the preferred option for users who want to minimize that trust.

The design provides backend redundancy, not complete gateway redundancy: both HAProxy instances in the illustrated deployment depend on a single FreeBSD host. A host outage can interrupt all three transports.
