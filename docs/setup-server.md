# WireGuard Server Setup on Ubuntu

## Goal

Set up an Ubuntu Desktop machine as a WireGuard VPN server behind a Vodafone Station router.

The server supports:

- Split tunnel mode
- Full tunnel IPv4 mode
- Full tunnel IPv4 + IPv6 mode
- IPv4 forwarding and NAT
- IPv6 forwarding and NAT66
- UFW firewall rules
- Vodafone Station IPv6 Host Exposure

---

## 1. Install Required Packages

```bash
sudo apt update
sudo apt install -y wireguard wireguard-tools qrencode tcpdump
```

Check WireGuard:

```bash
wg --version
lsmod | grep wireguard
systemctl list-unit-files | grep wg-quick
```

---

## 2. Create WireGuard Key Directory

```bash
sudo mkdir -p /etc/wireguard/keys
sudo chmod 700 /etc/wireguard/keys
```

---

## 3. Generate Server Keys

```bash
sudo bash -c 'umask 077; wg genkey > /etc/wireguard/keys/server_private.key'
sudo bash -c 'wg pubkey < /etc/wireguard/keys/server_private.key > /etc/wireguard/keys/server_public.key'
```

---

## 4. Generate Client Keys

Example for one phone client:

```bash
sudo bash -c 'umask 077; wg genkey > /etc/wireguard/keys/phone_private.key'
sudo bash -c 'wg pubkey < /etc/wireguard/keys/phone_private.key > /etc/wireguard/keys/phone_public.key'
```

Set safe permissions:

```bash
sudo bash -c 'chmod 600 /etc/wireguard/keys/*.key'
sudo ls -l /etc/wireguard/keys
```

---

## 5. Enable IPv4 and IPv6 Forwarding

Create the sysctl file:

```bash
sudo nano /etc/sysctl.d/99-wireguard.conf
```

Example content:

```conf
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
net.ipv6.conf.<EXTERNAL_INTERFACE>.accept_ra=2
```

Replace:

```text
<EXTERNAL_INTERFACE>
```

with the real external network interface, for example:

```text
<EXTERNAL_INTERFACE>
enp4s0
eth0
```

Apply the configuration:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
sysctl net.ipv6.conf.<EXTERNAL_INTERFACE>.accept_ra
ip -6 route | grep default
```

Expected result:

```text
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
net.ipv6.conf.<EXTERNAL_INTERFACE>.accept_ra = 2
default via fe80::... dev <EXTERNAL_INTERFACE>
```

The IPv6 default route must remain present.

---

## 6. Create WireGuard Server Configuration

Create:

```bash
sudo nano /etc/wireguard/wg0.conf
```

Use `configs/wg0.conf.example` as a reference.

Important server fields:

```ini
[Interface]
Address = 10.66.66.1/24, fd42:42:42::1/64
ListenPort = 51820
PrivateKey = <SERVER_PRIVATE_KEY>
```

Example peer section:

```ini
[Peer]
PublicKey = <CLIENT_PUBLIC_KEY>
AllowedIPs = 10.66.66.2/32, fd42:42:42::2/128
```

Set permissions:

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
```

---

## 7. Allow WireGuard Through UFW

Allow UDP 51820:

```bash
sudo ufw allow 51820/udp comment 'WireGuard VPN'
```

Check:

```bash
sudo ufw status verbose
sudo ufw status numbered
```

Expected:

```text
51820/udp      ALLOW IN    Anywhere
51820/udp (v6) ALLOW IN    Anywhere (v6)
```

---

## 8. Allow Routed Traffic Between wg0 and the External Interface

If UFW blocks routed traffic by default, allow routing between WireGuard and the external interface.

```bash
sudo ufw route allow in on wg0 out on <EXTERNAL_INTERFACE> comment 'WireGuard routed traffic'
sudo ufw route allow in on <EXTERNAL_INTERFACE> out on wg0 comment 'WireGuard return traffic'
sudo ufw reload
```

Check:

```bash
sudo ufw status numbered
```

---

## 9. Start WireGuard

```bash
sudo systemctl start wg-quick@wg0
```

Check status:

```bash
sudo systemctl status wg-quick@wg0 --no-pager
ip -br addr show wg0
sudo wg show
sudo ss -ulpn | grep 51820
```

Expected:

```text
wg0 UNKNOWN 10.66.66.1/24 fd42:42:42::1/64
listening port: 51820
```

---

## 10. Optional: Enable WireGuard at Boot

Enable automatic startup:

```bash
sudo systemctl enable wg-quick@wg0
```

Check:

```bash
systemctl is-enabled wg-quick@wg0
```

Disable automatic startup:

```bash
sudo systemctl disable wg-quick@wg0
```

Start manually when needed:

```bash
sudo systemctl start wg-quick@wg0
```

Stop manually:

```bash
sudo systemctl stop wg-quick@wg0
```

---

## 11. Verify NAT Rules

IPv4 NAT:

```bash
sudo iptables -t nat -L POSTROUTING -n -v
```

IPv6 NAT:

```bash
sudo ip6tables -t nat -L POSTROUTING -n -v
```

Expected:

```text
MASQUERADE  all  --  *  <EXTERNAL_INTERFACE>
```

---

## 12. Troubleshooting Commands

Check WireGuard:

```bash
sudo wg show
```

Check listening port:

```bash
sudo ss -ulpn | grep 51820
```

Capture WireGuard traffic on the external interface:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'udp port 51820'
```

Capture traffic inside the tunnel:

```bash
sudo tcpdump -ni wg0
```

Capture IPv6 traffic inside the tunnel:

```bash
sudo tcpdump -ni wg0 'ip6'
```

Check routes:

```bash
ip route
ip -6 route
```

Check firewall:

```bash
sudo ufw status verbose
sudo iptables -L FORWARD -n -v
sudo ip6tables -L FORWARD -n -v
```

---

## Notes

This setup was tested behind a Vodafone Station using IPv6 Host Exposure.

The public endpoint was reachable through IPv6, not through classic IPv4 port forwarding.

Because of this, the external client network also needed IPv6 support.
