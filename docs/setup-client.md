# WireGuard Client Setup

## Goal

Create WireGuard client profiles for a mobile device or laptop.

This project includes three client modes:

- Split tunnel
- Full tunnel IPv4
- Full tunnel IPv4 + IPv6

All examples are sanitized. Do not commit real private keys, QR codes or real public endpoints.

---

## 1. Client Configuration Files

Example client files are stored in:

```text
configs/
├── phone-split.conf.example
├── phone-full-ipv4.conf.example
└── phone-full-dual.conf.example
```

Real client files should be stored outside the Git repository or ignored by `.gitignore`.

---

## 2. Split Tunnel Client

The split tunnel profile routes only VPN and home LAN traffic through the tunnel.

Example:

```ini
AllowedIPs = 10.66.66.0/24, 192.168.0.0/24
```

Use this mode when you want to access:

- the VPN server
- the home router
- local home network devices
- local services

Normal Internet traffic stays outside the VPN.

---

## 3. Full Tunnel IPv4 Client

The full tunnel IPv4 profile routes all IPv4 traffic through the VPN.

Example:

```ini
AllowedIPs = 0.0.0.0/0
```

Use this mode when you want the client device to use the home public IPv4 address.

This setup requires:

- IPv4 forwarding on the server
- IPv4 NAT/MASQUERADE on the server
- a working WireGuard tunnel

---

## 4. Full Tunnel IPv4 + IPv6 Client

The full dual-stack profile routes both IPv4 and IPv6 traffic through the VPN.

Example:

```ini
AllowedIPs = 0.0.0.0/0, ::/0
```

Use this mode when you want all client traffic to leave through the home connection.

This setup requires:

- IPv4 forwarding
- IPv6 forwarding
- IPv4 NAT/MASQUERADE
- IPv6 NAT66/MASQUERADE
- correct UFW routed traffic rules
- working IPv6 connectivity on the server

---

## 5. Importing a Client Profile on Android

Install the official WireGuard app.

Then:

```text
WireGuard app
→ +
→ Scan from QR code
→ Name the tunnel
→ Save
```

Only one tunnel should be active at a time.

Example names:

```text
Home-VPN-Split
Home-VPN-Full-IPv4
Home-VPN-Full-Dual
```

---

## 6. Generate a QR Code

On the VPN server, generate a QR code from a real client configuration file:

```bash
sudo bash -c 'qrencode -t ansiutf8 < /etc/wireguard/clients/phone-full-dual.conf'
```

Important:

```text
The QR code contains the client private key.
Never commit it.
Never share it publicly.
Never upload it to GitHub.
```

---

## 7. Testing the Client

### Check WireGuard Handshake

On the server:

```bash
sudo wg show
```

A working connection shows:

```text
latest handshake: <recent time>
transfer: <bytes received>, <bytes sent>
endpoint: <client public endpoint>
```

If there is no `latest handshake`, the client has not connected.

---

## 8. Test Split Tunnel

With the split tunnel profile enabled, test access to the VPN server:

```text
http://10.66.66.1
```

Or test a temporary server on the VPN server:

```bash
python3 -m http.server 8080 --bind ::
```

Then open from the client:

```text
http://10.66.66.1:8080
```

For IPv6 tunnel testing:

```text
http://[fd42:42:42::1]:8080
```

---

## 9. Test Full Tunnel IPv4

On the server:

```bash
curl -4 ifconfig.me
```

On the client, with the full IPv4 tunnel active, open:

```text
https://ipv4.icanhazip.com
```

The IPv4 address shown on the client should match the server/home connection.

---

## 10. Test Full Tunnel IPv6

On the client, with the full dual-stack tunnel active, open:

```text
https://ipv6.icanhazip.com
```

The IPv6 address should belong to the home connection, not the mobile network.

If IPv6 does not work, check:

```bash
sudo wg show
sudo ip6tables -t nat -L POSTROUTING -n -v
sudo ip6tables -L FORWARD -n -v
sudo tcpdump -ni wg0 'ip6'
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'ip6 and not icmp6'
```

---

## 11. Common Client Problems

### No Handshake

Possible causes:

- wrong endpoint
- client network has no IPv6
- Vodafone IPv6 Host Exposure points to the wrong server IPv6 address
- UDP 51820 is blocked
- wrong public/private key pair
- WireGuard service is not running on the server

Check:

```bash
sudo wg show
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'udp port 51820'
```

---

### Handshake Works but Internet Does Not

Possible causes:

- forwarding disabled
- NAT missing
- UFW routed traffic blocked
- wrong AllowedIPs
- DNS issue

Check:

```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
sudo iptables -t nat -L POSTROUTING -n -v
sudo ip6tables -t nat -L POSTROUTING -n -v
sudo ufw status verbose
```

---

### IPv4 Works but IPv6 Does Not

Possible causes:

- client profile does not include `::/0`
- server does not have IPv6 forwarding enabled
- NAT66 is missing
- UFW blocks routed IPv6 traffic
- IPv6 default route is missing on the server

Check:

```bash
ip -6 route
sysctl net.ipv6.conf.all.forwarding
sudo ip6tables -t nat -L POSTROUTING -n -v
sudo tcpdump -ni wg0 'ip6'
```

---

## Security Notes

Client configuration files contain private keys.

Do not commit real files such as:

```text
phone-split.conf
phone-full-ipv4.conf
phone-full-dual.conf
```

Only commit sanitized examples ending in:

```text
.example
```
