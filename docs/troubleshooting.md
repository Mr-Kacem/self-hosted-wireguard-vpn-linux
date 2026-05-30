# Troubleshooting Guide

## Goal

This document summarizes the troubleshooting process used to debug the WireGuard VPN setup behind a Vodafone Station with IPv6 Host Exposure.

The main tools used were:

- `wg`
- `ip`
- `ss`
- `ufw`
- `iptables`
- `ip6tables`
- `tcpdump`
- `curl`
- temporary Python HTTP server

---

## 1. Check WireGuard Server Status

```bash
sudo systemctl status wg-quick@wg0 --no-pager
sudo wg show
ip -br addr show wg0
```

Expected:

```text
wg0 exists
listening port: 51820
peer configured
```

A working client connection should show:

```text
latest handshake: <recent time>
transfer: <bytes received>, <bytes sent>
endpoint: <client endpoint>
```

If `latest handshake` is missing, the client has not connected.

---

## 2. Check UDP 51820 Listening Port

```bash
sudo ss -ulpn | grep 51820
```

Expected:

```text
0.0.0.0:51820
[::]:51820
```

This means WireGuard is listening on both IPv4 and IPv6.

---

## 3. Check UFW Rules

```bash
sudo ufw status verbose
sudo ufw status numbered
```

Expected rule:

```text
51820/udp      ALLOW IN    Anywhere
51820/udp (v6) ALLOW IN    Anywhere (v6)
```

If missing:

```bash
sudo ufw allow 51820/udp comment 'WireGuard VPN'
```

---

## 4. Check If Packets Reach the Server

Capture WireGuard traffic on the external interface:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'udp port 51820'
```

Then activate the WireGuard tunnel on the client.

### If packets appear

The router and external network can reach the server.

### If no packets appear

Possible causes:

- wrong client endpoint
- wrong IPv6 address
- client network has no IPv6
- router IPv6 Host Exposure rule is wrong
- wrong MAC address in the router rule
- UDP 51820 blocked before reaching the server

---

## 5. Test IPv6 Host Exposure With HTTP

If UDP troubleshooting is unclear, test external IPv6 reachability with TCP 8080.

Start a temporary HTTP server:

```bash
cd ~
python3 -m http.server 8080 --bind ::
```

Temporarily allow TCP 8080:

```bash
sudo ufw allow 8080/tcp comment 'Temporary IPv6 exposure test'
```

Create a temporary Vodafone Station IPv6 Host Exposure rule:

```text
Service Name: Test-HTTP-8080
Protocol: TCP
Port range: 8080 - 8080
Device: Ubuntu server / selected MAC address
```

From an external IPv6-capable client, open:

```text
http://[PUBLIC_IPV6_ADDRESS]:8080
```

Capture traffic:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'tcp port 8080'
```

If this works, IPv6 Host Exposure is working.

---

## 6. Multiple IPv6 Address Problem

Ubuntu may show multiple IPv6 addresses on the same interface:

```bash
ip -6 addr show dev <EXTERNAL_INTERFACE> scope global
```

Example types:

```text
dynamic noprefixroute
temporary dynamic
dynamic mngtmpaddr noprefixroute
```

The correct endpoint is the IPv6 address that is actually reachable from outside through the router.

Do not assume that the first IPv6 address or the most stable-looking address is the one exposed by the router.

Use the temporary HTTP test to find the reachable address.

---

## 7. Check IPv4 Forwarding

```bash
sysctl net.ipv4.ip_forward
```

Expected:

```text
net.ipv4.ip_forward = 1
```

If not enabled, configure:

```conf
net.ipv4.ip_forward=1
```

inside:

```text
/etc/sysctl.d/99-wireguard.conf
```

Apply:

```bash
sudo sysctl --system
```

---

## 8. Check IPv6 Forwarding

```bash
sysctl net.ipv6.conf.all.forwarding
```

Expected:

```text
net.ipv6.conf.all.forwarding = 1
```

If not enabled, configure:

```conf
net.ipv6.conf.all.forwarding=1
```

inside:

```text
/etc/sysctl.d/99-wireguard.conf
```

---

## 9. Keep IPv6 Default Route While Forwarding

When IPv6 forwarding is enabled, Linux may stop accepting Router Advertisements.

For the external interface, configure:

```conf
net.ipv6.conf.<EXTERNAL_INTERFACE>.accept_ra=2
```

Verify:

```bash
sysctl net.ipv6.conf.<EXTERNAL_INTERFACE>.accept_ra
ip -6 route | grep default
```

Expected:

```text
net.ipv6.conf.<EXTERNAL_INTERFACE>.accept_ra = 2
default via fe80::... dev <EXTERNAL_INTERFACE>
```

---

## 10. Check IPv4 NAT

```bash
sudo iptables -t nat -L POSTROUTING -n -v
```

Expected:

```text
MASQUERADE  all  --  *  <EXTERNAL_INTERFACE>
```

If missing, add it in the WireGuard `PostUp` rule:

```bash
iptables -t nat -A POSTROUTING -o <EXTERNAL_INTERFACE> -j MASQUERADE
```

---

## 11. Check IPv6 NAT/NAT66

```bash
sudo ip6tables -t nat -L POSTROUTING -n -v
```

Expected:

```text
MASQUERADE  all  --  *  <EXTERNAL_INTERFACE>
```

If missing, add it in the WireGuard `PostUp` rule:

```bash
ip6tables -t nat -A POSTROUTING -o <EXTERNAL_INTERFACE> -j MASQUERADE
```

---

## 12. Check Routed Traffic With UFW

If UFW shows:

```text
Default: deny (routed)
```

allow routed traffic between `wg0` and the external interface:

```bash
sudo ufw route allow in on wg0 out on <EXTERNAL_INTERFACE> comment 'WireGuard routed traffic'
sudo ufw route allow in on <EXTERNAL_INTERFACE> out on wg0 comment 'WireGuard return traffic'
sudo ufw reload
```

---

## 13. Test Split Tunnel

With split tunnel enabled, test access to the VPN server:

```text
http://10.66.66.1:8080
```

For IPv6 inside the tunnel:

```text
http://[fd42:42:42::1]:8080
```

If this works, the tunnel itself is functional.

---

## 14. Test Full Tunnel IPv4

On the server:

```bash
curl -4 ifconfig.me
```

On the client:

```text
https://ipv4.icanhazip.com
```

Both should show the same public IPv4 address.

---

## 15. Test Full Tunnel IPv6

On the client:

```text
https://ipv6.icanhazip.com
```

The IPv6 address should belong to the home connection.

If it does not work, check:

```bash
sudo tcpdump -ni wg0 'ip6'
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'ip6 and not icmp6'
sudo ip6tables -t nat -L POSTROUTING -n -v
sudo ip6tables -L FORWARD -n -v
```

---

## 16. Useful tcpdump Commands

WireGuard UDP traffic:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'udp port 51820'
```

Temporary HTTP test:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'tcp port 8080'
```

IPv6 inside the tunnel:

```bash
sudo tcpdump -ni wg0 'ip6'
```

Forwarded IPv6 traffic outside the tunnel:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'ip6 and not icmp6'
```

---

## 17. Cleanup Temporary HTTP Test

Stop the Python server:

```text
CTRL + C
```

Remove UFW test rule:

```bash
sudo ufw status numbered
sudo ufw delete <RULE_NUMBER>
```

Remove the Vodafone Station rule:

```text
Test-HTTP-8080
```

Keep only the WireGuard exposure rule:

```text
WireGuard-VPN UDP 51820
```
