# Implementation Log

## Goal

This document describes the chronological implementation path used to build and troubleshoot the self-hosted WireGuard VPN lab.

The goal was to create a private VPN running on an Ubuntu Desktop machine behind a Vodafone Station router, with support for:

- split tunnel
- full tunnel IPv4
- full tunnel IPv4 + IPv6
- access to the home LAN
- internet egress through the home connection
- troubleshooting in a DS-Lite / IPv6 Host Exposure environment

All commands and values in this document are sanitized. Real public IP addresses, MAC addresses, private keys and QR codes are not included.

---

## 1. Initial Network Discovery

The first step was to identify the active network interface and verify IPv4/IPv6 connectivity.

Commands used:

```bash
ip -br link
ip -br addr
ip -6 addr show scope global
ip route
ping -c 4 192.168.0.1
ping -6 -c 4 google.com
```

Important findings:

```text
Active external interface: <EXTERNAL_INTERFACE>
Home LAN subnet: 192.168.0.0/24
Router gateway: 192.168.0.1
IPv6 connectivity: available
Connection type: DS-Lite / IPv6-based reachability
```

The Vodafone Station showed an AFTR address, which indicated that classic IPv4 port forwarding would not be the correct approach.

Because of this, the VPN server had to be exposed through IPv6 Host Exposure.

---

## 2. Preparing the Ubuntu Machine

The PC was prepared to act as a VPN server.

During the initial lab phase, sleep and suspend were disabled so the machine could stay reachable.

Commands used:

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
systemctl status sleep.target suspend.target hibernate.target hybrid-sleep.target --no-pager
```

Later, after testing, this was reversed because the machine was not intended to provide a permanent always-on production VPN service:

```bash
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Wi-Fi power saving was also disabled to improve stability during testing:

```bash
iw dev <EXTERNAL_INTERFACE> get power_save
sudo iw dev <EXTERNAL_INTERFACE> set power_save off
iw dev <EXTERNAL_INTERFACE> get power_save
```

NetworkManager was configured to keep Wi-Fi power saving disabled:

```bash
sudo nano /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf
```

Example content:

```ini
[connection]
wifi.powersave = 2
```

Then NetworkManager was restarted:

```bash
sudo systemctl restart NetworkManager
```

---

## 3. Installing WireGuard

WireGuard and supporting tools were installed:

```bash
sudo apt update
sudo apt install -y wireguard wireguard-tools qrencode tcpdump
```

Verification commands:

```bash
wg --version
lsmod | grep wireguard
systemctl list-unit-files | grep wg-quick
```

Expected result:

```text
wireguard-tools installed
wireguard kernel module loaded
wg-quick service available
```

---

## 4. Generating WireGuard Keys

A secure key directory was created:

```bash
sudo mkdir -p /etc/wireguard/keys
sudo chmod 700 /etc/wireguard/keys
```

Server keys were generated:

```bash
sudo bash -c 'umask 077; wg genkey > /etc/wireguard/keys/server_private.key'
sudo bash -c 'wg pubkey < /etc/wireguard/keys/server_private.key > /etc/wireguard/keys/server_public.key'
```

Client keys were generated:

```bash
sudo bash -c 'umask 077; wg genkey > /etc/wireguard/keys/phone_private.key'
sudo bash -c 'wg pubkey < /etc/wireguard/keys/phone_private.key > /etc/wireguard/keys/phone_public.key'
```

Permissions were locked down:

```bash
sudo bash -c 'chmod 600 /etc/wireguard/keys/*.key'
sudo ls -l /etc/wireguard/keys
```

Important lesson:

```text
Do not commit real private keys.
Do not upload QR codes.
Do not publish real client configuration files.
```

---

## 5. Enabling IPv4 Forwarding

IPv4 forwarding was enabled so the VPN client could route traffic through the Ubuntu machine.

Configuration file:

```bash
sudo nano /etc/sysctl.d/99-wireguard.conf
```

Initial IPv4 setting:

```conf
net.ipv4.ip_forward=1
```

Apply:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl net.ipv4.ip_forward
```

Expected result:

```text
net.ipv4.ip_forward = 1
```

---

## 6. Creating the Initial WireGuard Server Configuration

The initial server configuration used IPv4 inside the tunnel.

Server-side addressing:

```text
Server VPN IPv4: 10.66.66.1/24
Client VPN IPv4: 10.66.66.2/32
WireGuard port: UDP 51820
```

Server configuration file:

```bash
sudo nano /etc/wireguard/wg0.conf
```

Important sections:

```ini
[Interface]
Address = 10.66.66.1/24
ListenPort = 51820
PrivateKey = <SERVER_PRIVATE_KEY>

[Peer]
PublicKey = <CLIENT_PUBLIC_KEY>
AllowedIPs = 10.66.66.2/32
```

NAT and forwarding rules were added through `PostUp` and `PostDown` using `iptables`.

---

## 7. Starting WireGuard

WireGuard was started manually:

```bash
sudo systemctl start wg-quick@wg0
```

Verification commands:

```bash
sudo systemctl status wg-quick@wg0 --no-pager
ip -br addr show wg0
sudo wg show
sudo ss -ulpn | grep 51820
```

Expected result:

```text
wg0 exists
listening port: 51820
peer configured
```

WireGuard was also enabled for autostart during testing:

```bash
sudo systemctl enable wg-quick@wg0
systemctl is-enabled wg-quick@wg0
```

Later, autostart was disabled because the machine was not intended to be an always-on VPN server:

```bash
sudo systemctl disable wg-quick@wg0
```

Manual start and stop commands:

```bash
sudo systemctl start wg-quick@wg0
sudo systemctl stop wg-quick@wg0
```

---

## 8. Opening the Firewall

UFW was active and blocking incoming traffic by default.

Firewall status was checked with:

```bash
sudo ufw status verbose
sudo iptables -S INPUT | head -30
```

WireGuard was allowed:

```bash
sudo ufw allow 51820/udp comment 'WireGuard VPN'
```

Verification:

```bash
sudo ufw status verbose
sudo ufw status numbered
grep '^IPV6' /etc/default/ufw
```

Expected result:

```text
51820/udp      ALLOW IN    Anywhere
51820/udp (v6) ALLOW IN    Anywhere (v6)
IPV6=yes
```

---

## 9. Configuring Vodafone Station IPv6 Host Exposure

The Vodafone Station was configured to expose UDP 51820 to the Ubuntu machine.

Router path:

```text
Vodafone Station
→ Internet
→ Firewall
→ IPv6 Host Exposure
```

Rule created:

```text
Service Name: WireGuard-VPN
Device: Ubuntu server / selected device
MAC Address: <SERVER_MAC_ADDRESS>
Protocol: UDP
Port range: 51820 - 51820
Status: enabled
```

Important lesson:

```text
The rule must use the MAC address of the active network interface.
If switching from Wi-Fi to Ethernet, the MAC address changes and the rule must be updated.
```

---

## 10. Creating the Split Tunnel Client Profile

The first client profile was a split tunnel profile.

Purpose:

```text
Access the VPN server
Access the home LAN
Keep normal internet traffic outside the VPN
```

Client routing:

```ini
AllowedIPs = 10.66.66.0/24, 192.168.0.0/24
```

A QR code was generated:

```bash
sudo bash -c 'qrencode -t ansiutf8 < /etc/wireguard/clients/phone-split.conf'
```

The profile was imported into the Android WireGuard app.

The tunnel was tested with:

```bash
sudo wg show
```

A working connection showed:

```text
latest handshake: <recent time>
transfer: <bytes received>, <bytes sent>
endpoint: <client endpoint>
```

---

## 11. Troubleshooting Missing Handshake

At first, the WireGuard server was running but the client did not show a handshake.

Server status showed:

```text
listening port: 51820
peer configured
no latest handshake
```

Traffic capture was used:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'udp port 51820'
```

No UDP traffic arrived.

This indicated that the problem was before WireGuard:

```text
client
→ internet
→ Vodafone Station
→ Ubuntu server
```

The issue was not the WireGuard daemon itself.

---

## 12. Verifying External IPv6 Reachability With HTTP

A temporary HTTP test was created to verify whether the Vodafone Station was exposing the correct IPv6 address.

Temporary UFW rule:

```bash
sudo ufw allow 8080/tcp comment 'Temporary IPv6 exposure test'
```

Temporary HTTP server:

```bash
cd ~
python3 -m http.server 8080 --bind ::
```

Temporary Vodafone Station rule:

```text
Service Name: Test-HTTP-8080
Protocol: TCP
Port range: 8080 - 8080
Device: Ubuntu server / selected MAC address
```

Traffic capture:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'tcp port 8080'
```

External test from the phone:

```text
http://[PUBLIC_IPV6_ADDRESS]:8080
```

This test revealed that the Vodafone Station exposed a specific IPv6 address assigned to the Ubuntu machine.

---

## 13. Solving the Multiple IPv6 Address Problem

Ubuntu showed multiple IPv6 addresses on the same interface:

```bash
ip -6 addr show dev <EXTERNAL_INTERFACE> scope global
```

The machine had addresses of different types:

```text
dynamic noprefixroute
temporary dynamic
dynamic mngtmpaddr noprefixroute
```

The working endpoint was not the IPv6 address initially selected.

The correct endpoint was the IPv6 address that successfully passed the HTTP 8080 external test.

Client profiles were updated to use:

```ini
Endpoint = [<VPN_SERVER_PUBLIC_IPV6>]:51820
```

Important lesson:

```text
When using IPv6 Host Exposure behind the Vodafone Station, verify which IPv6 address is actually reachable from outside.
Do not assume that every IPv6 address on the interface is exposed.
```

---

## 14. Split Tunnel Verification

After correcting the endpoint, WireGuard showed a successful handshake.

Verification:

```bash
sudo wg show
```

Expected:

```text
latest handshake: <recent time>
transfer: <bytes received>, <bytes sent>
```

The split tunnel was tested by accessing:

```text
http://192.168.0.1
http://10.66.66.1:8080
```

Result:

```text
Home router reachable through VPN
VPN server reachable through VPN
Split tunnel working
```

---

## 15. Creating the Full Tunnel IPv4 Profile

A separate full tunnel IPv4 client profile was created.

Purpose:

```text
Route all IPv4 traffic through the home connection.
```

Client setting:

```ini
AllowedIPs = 0.0.0.0/0
```

DNS example:

```ini
DNS = 1.1.1.1
```

The profile was imported into the phone as a separate tunnel.

Verification on the server:

```bash
sudo wg show
```

IPv4 egress was tested.

On the server:

```bash
curl -4 ifconfig.me
```

On the phone:

```text
https://ipv4.icanhazip.com
```

Result:

```text
The phone showed the same public IPv4 as the home connection.
Full tunnel IPv4 working.
```

---

## 16. Extending the Server to IPv6

To support full tunnel IPv4 + IPv6, the WireGuard server was extended with an internal IPv6 subnet.

Internal IPv6 tunnel network:

```text
fd42:42:42::/64
```

Server:

```text
fd42:42:42::1/64
```

Client:

```text
fd42:42:42::2/128
```

The server configuration was updated:

```ini
[Interface]
Address = 10.66.66.1/24, fd42:42:42::1/64

[Peer]
AllowedIPs = 10.66.66.2/32, fd42:42:42::2/128
```

---

## 17. Enabling IPv6 Forwarding and Router Advertisements

IPv6 forwarding was enabled:

```conf
net.ipv6.conf.all.forwarding=1
```

The external interface was configured to keep accepting Router Advertisements:

```conf
net.ipv6.conf.<EXTERNAL_INTERFACE>.accept_ra=2
```

Final sysctl example:

```conf
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
net.ipv6.conf.<EXTERNAL_INTERFACE>.accept_ra=2
```

Apply:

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

Expected:

```text
IPv4 forwarding enabled
IPv6 forwarding enabled
accept_ra = 2
IPv6 default route still present
```

---

## 18. Adding IPv6 NAT/NAT66

The system supported IPv6 NAT:

```bash
sudo ip6tables -t nat -L -n -v
```

NAT66 was added in the WireGuard server configuration through `PostUp`:

```bash
ip6tables -t nat -A POSTROUTING -o <EXTERNAL_INTERFACE> -j MASQUERADE
```

And removed through `PostDown`:

```bash
ip6tables -t nat -D POSTROUTING -o <EXTERNAL_INTERFACE> -j MASQUERADE
```

Verification:

```bash
sudo ip6tables -t nat -L POSTROUTING -n -v
```

Expected:

```text
MASQUERADE rule for <EXTERNAL_INTERFACE>
packet counters increasing during IPv6 traffic
```

---

## 19. Allowing Routed Traffic With UFW

UFW showed:

```text
Default: deny (routed)
```

Routed traffic between WireGuard and the external interface was allowed:

```bash
sudo ufw route allow in on wg0 out on <EXTERNAL_INTERFACE> comment 'WireGuard routed traffic'
sudo ufw route allow in on <EXTERNAL_INTERFACE> out on wg0 comment 'WireGuard return traffic'
sudo ufw reload
```

Verification:

```bash
sudo ufw status verbose
sudo ufw status numbered
```

---

## 20. Creating the Full Tunnel IPv4 + IPv6 Profile

A separate dual-stack full tunnel profile was created.

Client addressing:

```ini
Address = 10.66.66.2/32, fd42:42:42::2/128
```

DNS:

```ini
DNS = 1.1.1.1, 2606:4700:4700::1111
```

Routing:

```ini
AllowedIPs = 0.0.0.0/0, ::/0
```

The profile was imported into the phone as:

```text
Home-VPN-Full-Dual
```

Only one WireGuard tunnel was enabled at a time.

---

## 21. Testing IPv6 Inside the Tunnel

Before testing IPv6 internet access, IPv6 inside the tunnel was tested.

Temporary server:

```bash
python3 -m http.server 8080 --bind ::
```

From the phone:

```text
http://[fd42:42:42::1]:8080
```

Result:

```text
IPv6 inside the WireGuard tunnel working.
```

This confirmed:

```text
phone
→ WireGuard IPv6 tunnel
→ Ubuntu server
```

was functional.

---

## 22. Testing Full Tunnel IPv6

The final IPv6 internet test used:

```text
https://ipv6.icanhazip.com
```

Traffic was inspected with:

```bash
sudo tcpdump -ni wg0 'ip6'
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'ip6 and not icmp6'
sudo ip6tables -t nat -L POSTROUTING -n -v
sudo ip6tables -L FORWARD -n -v
```

NAT66 counters increased during IPv6 traffic.

Result:

```text
Full tunnel IPv6 working.
```

Final result:

```text
Phone
→ WireGuard
→ Ubuntu Desktop
→ Vodafone Station
→ Internet IPv4 + IPv6
```

---

## 23. Cleanup

Temporary HTTP testing was removed.

Stop Python server:

```text
CTRL + C
```

Remove temporary UFW 8080 rules:

```bash
sudo ufw status numbered
sudo ufw delete <RULE_NUMBER>
```

Remove temporary Vodafone Station rule:

```text
Test-HTTP-8080
```

Keep only:

```text
WireGuard-VPN UDP 51820
```

---

## 24. Final Working State

Final working features:

```text
WireGuard server on Ubuntu Desktop: working
Vodafone IPv6 Host Exposure: working
Split tunnel: working
Full tunnel IPv4: working
Full tunnel IPv4 + IPv6: working
UFW rules: working
IPv4 NAT: working
IPv6 NAT66: working
tcpdump-based troubleshooting: completed
```

---

## 25. Lessons Learned

Key lessons from the project:

```text
DS-Lite prevents classic public IPv4 port forwarding.
IPv6 Host Exposure can be used instead.
The external client network must support IPv6 if the server is only reachable through IPv6.
Ubuntu may have multiple IPv6 addresses on one interface.
The router may expose only one of those IPv6 addresses.
tcpdump is essential for proving where traffic stops.
UFW routed traffic rules matter when forwarding VPN traffic.
Full tunnel IPv6 requires IPv6 forwarding, default route preservation and NAT66.
WireGuard works best when tested step by step: handshake first, tunnel access second, full routing last.
```

---

## 26. Commands Most Used During the Lab

WireGuard status:

```bash
sudo wg show
```

Interface check:

```bash
ip -br addr
ip -br addr show wg0
```

IPv6 address discovery:

```bash
ip -6 addr show dev <EXTERNAL_INTERFACE> scope global
```

Routing:

```bash
ip route
ip -6 route
```

Firewall:

```bash
sudo ufw status verbose
sudo ufw status numbered
```

Listening port:

```bash
sudo ss -ulpn | grep 51820
```

WireGuard traffic capture:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'udp port 51820'
```

HTTP exposure test:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'tcp port 8080'
```

Tunnel IPv6 test:

```bash
sudo tcpdump -ni wg0 'ip6'
```

IPv4 NAT:

```bash
sudo iptables -t nat -L POSTROUTING -n -v
```

IPv6 NAT:

```bash
sudo ip6tables -t nat -L POSTROUTING -n -v
```

Forwarding:

```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
sysctl net.ipv6.conf.<EXTERNAL_INTERFACE>.accept_ra
```
