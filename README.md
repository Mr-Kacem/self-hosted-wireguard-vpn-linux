# Self-Hosted WireGuard VPN on Ubuntu Desktop

## Overview

This project documents the setup of a self-hosted WireGuard VPN server running on an Ubuntu Desktop machine behind a Vodafone Station router.

The goal was to build a private VPN that can be used while away from home to securely access the home network and optionally route all IPv4 and IPv6 traffic through the home internet connection.

This project was built as a practical Linux networking lab focused on:

- WireGuard VPN server setup
- Vodafone Station IPv6 Host Exposure
- Split tunnel routing
- Full tunnel IPv4 routing
- Full tunnel IPv4 + IPv6 routing
- UFW firewall configuration
- IPv4 NAT with iptables
- IPv6 NAT/NAT66 with ip6tables
- Troubleshooting with tcpdump, wg, ss, ip, iptables and ip6tables

Sensitive values such as real public IP addresses, MAC addresses, router identifiers and private keys are intentionally not included in this repository.

---

## Lab Environment

| Component | Description |
|---|---|
| VPN server | Ubuntu Desktop |
| Router | Vodafone Station |
| Internet type | DS-Lite / IPv6-based reachability |
| VPN software | WireGuard |
| Client device | Android smartphone |
| Server network interface | Wi-Fi interface |
| VPN interface | wg0 |
| VPN port | UDP 51820 |

---

## Network Topology

```text
Mobile Client
    |
    | WireGuard VPN
    |
Internet IPv6
    |
Vodafone Station
    |
IPv6 Host Exposure
UDP 51820
    |
Ubuntu Desktop
WireGuard Server
    |
Home LAN
```

---

## Implemented VPN Modes

### 1. Split Tunnel

The split tunnel profile routes only VPN and home LAN traffic through the tunnel.

Use cases:

- Access the VPN server
- Access the home router
- Access local home network services

Example client routing:

```ini
AllowedIPs = 10.66.66.0/24, 192.168.0.0/24
```

---

### 2. Full Tunnel IPv4

The full tunnel IPv4 profile routes all IPv4 traffic through the VPN server.

Use case:

- Use the home public IPv4 address while connected from a mobile network

Example client routing:

```ini
AllowedIPs = 0.0.0.0/0
```

---

### 3. Full Tunnel IPv4 + IPv6

The dual-stack full tunnel profile routes both IPv4 and IPv6 traffic through the VPN server.

Use cases:

- Route all mobile traffic through the home network
- Verify both IPv4 and IPv6 egress through the home connection

Example client routing:

```ini
AllowedIPs = 0.0.0.0/0, ::/0
```

---

## Example WireGuard Addressing

The following internal VPN addresses were used in the lab:

```text
VPN IPv4 network: 10.66.66.0/24
VPN IPv6 network: fd42:42:42::/64

Server IPv4: 10.66.66.1/24
Client IPv4: 10.66.66.2/32

Server IPv6: fd42:42:42::1/64
Client IPv6: fd42:42:42::2/128
```

These addresses are examples and can be changed if required.

---

## Key Technical Lessons

### DS-Lite and IPv6 Reachability

The Vodafone Station connection used in this lab did not provide a classic public IPv4 port forwarding setup.

Instead, the VPN server had to be exposed through IPv6 Host Exposure.

This means the external client network also needs IPv6 support in order to reach the VPN server directly.

---

### Multiple IPv6 Addresses on the Server

The Ubuntu machine received multiple IPv6 addresses on the same network interface.

The working VPN endpoint was the IPv6 address actually exposed by the Vodafone Station, not necessarily the first or most stable-looking IPv6 address shown by Linux.

This was verified with a temporary HTTP server and tcpdump.

Example test:

```bash
python3 -m http.server 8080 --bind ::
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'tcp port 8080'
```

---

### Firewall and NAT

The final setup required:

- UFW rule for UDP 51820
- IPv4 forwarding
- IPv6 forwarding
- IPv4 masquerading with iptables
- IPv6 masquerading with ip6tables
- UFW routed traffic rules between wg0 and the external interface

---

## Useful Commands

### Check WireGuard status

```bash
sudo wg show
```

### Check the WireGuard interface

```bash
ip -br addr show wg0
```

### Check the listening UDP port

```bash
sudo ss -ulpn | grep 51820
```

### Check IPv6 addresses

```bash
ip -6 addr show
```

### Check IPv4 and IPv6 routes

```bash
ip route
ip -6 route
```

### Check firewall status

```bash
sudo ufw status verbose
sudo ufw status numbered
```

### Check IPv4 NAT rules

```bash
sudo iptables -t nat -L POSTROUTING -n -v
```

### Check IPv6 NAT rules

```bash
sudo ip6tables -t nat -L POSTROUTING -n -v
```

### Capture WireGuard traffic

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'udp port 51820'
```

### Capture IPv6 traffic inside the tunnel

```bash
sudo tcpdump -ni wg0 'ip6'
```

---

## Repository Structure

```text
self-hosted-wireguard-vpn-linux/
├── README.md
├── configs/
│   ├── wg0.conf.example
│   ├── phone-split.conf.example
│   ├── phone-full-ipv4.conf.example
│   └── phone-full-dual.conf.example
├── docs/
│   ├── setup-server.md
│   ├── setup-client.md
│   ├── vodafone-ipv6-host-exposure.md
│   ├── troubleshooting.md
│   ├── implementation-log.md
│   └── security-notes.md
├── diagrams/
└── screenshots/
```

---

## Security Notes

This repository must never contain:

- WireGuard private keys
- Real client configuration files
- QR codes
- Real public IP addresses
- Real MAC addresses
- Router serial numbers
- Screenshots with sensitive information

Only sanitized `.example` files should be committed.

---

## Project Status

Current status:

| Feature | Status |
|---|---|
| WireGuard server | Working |
| Split tunnel | Working |
| Full tunnel IPv4 | Working |
| Full tunnel IPv4 + IPv6 | Working |
| Vodafone IPv6 Host Exposure | Working |
| Troubleshooting documentation | In progress |

---

## Future Improvements

Planned improvements:

- Add sanitized configuration examples
- Add setup documentation
- Add troubleshooting guide
- Add architecture diagram
- Add helper scripts for checking VPN status
- Add a separate router-based WireGuard VPN project in the future
