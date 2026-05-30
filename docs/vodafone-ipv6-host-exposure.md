# Vodafone Station IPv6 Host Exposure

## Goal

Expose the WireGuard VPN server through the Vodafone Station using IPv6 Host Exposure.

This was required because the internet connection used in this lab was based on DS-Lite / IPv6 reachability, where classic public IPv4 port forwarding was not available.

---

## Why IPv6 Host Exposure Was Needed

The Vodafone Station showed an AFTR address, which usually indicates DS-Lite.

In this situation:

```text
Classic IPv4 port forwarding: not available or not usable
IPv6 reachability: available
```

Therefore, the WireGuard server had to be reached from outside through IPv6.

---

## Router Path

```text
Vodafone Station
→ Internet
→ Firewall
→ IPv6 Host Exposure
```

A new rule was created for WireGuard.

---

## WireGuard Exposure Rule

Example rule:

```text
Service Name: WireGuard-VPN
Device: Ubuntu Desktop / selected device
MAC Address: <SERVER_MAC_ADDRESS>
Protocol: UDP
Port range: 51820 - 51820
Status: enabled
```

The real MAC address is not included in this repository.

---

## Important: Use the Correct MAC Address

The Vodafone Station rule was linked to the MAC address of the active network interface.

In this lab, the server used Wi-Fi.

Example:

```text
Wi-Fi interface: <EXTERNAL_INTERFACE>
MAC address: <SERVER_MAC_ADDRESS>
```

If the server is later connected by Ethernet, the MAC address changes and the Vodafone Station rule must be updated.

---

## Multiple IPv6 Addresses on Ubuntu

The Ubuntu server received multiple IPv6 addresses on the same interface.

Example structure:

```text
IPv6 address 1: dynamic noprefixroute
IPv6 address 2: temporary dynamic
IPv6 address 3: dynamic mngtmpaddr noprefixroute
```

The important lesson was:

```text
The working public endpoint was the IPv6 address actually exposed by the Vodafone Station.
It was not necessarily the most stable-looking IPv6 address shown by Linux.
```

---

## How the Working IPv6 Endpoint Was Found

A temporary HTTP server was started on the Ubuntu machine:

```bash
python3 -m http.server 8080 --bind ::
```

UFW was temporarily opened for TCP 8080:

```bash
sudo ufw allow 8080/tcp comment 'Temporary IPv6 exposure test'
```

A temporary IPv6 Host Exposure rule was created on the Vodafone Station:

```text
Service Name: Test-HTTP-8080
Protocol: TCP
Port range: 8080 - 8080
Device: Ubuntu Desktop / selected MAC address
```

Then the public IPv6 addresses shown by Ubuntu were tested from an external mobile network:

```text
http://[PUBLIC_IPV6_ADDRESS]:8080
```

The IPv6 address that successfully loaded the test page was used as the WireGuard endpoint.

---

## Verifying External Reachability

On the server:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'tcp port 8080'
```

From the mobile client:

```text
http://[PUBLIC_IPV6_ADDRESS]:8080
```

A successful test showed TCP traffic reaching the Ubuntu server and HTTP requests in the Python server output.

---

## WireGuard Endpoint Format

When using a raw IPv6 address as WireGuard endpoint, square brackets are required.

Correct format:

```ini
Endpoint = [PUBLIC_IPV6_ADDRESS]:51820
```

Example placeholder:

```ini
Endpoint = [<VPN_SERVER_PUBLIC_IPV6>]:51820
```

Incorrect format:

```ini
Endpoint = <VPN_SERVER_PUBLIC_IPV6>:51820
```

---

## Testing WireGuard Reachability

After creating the Vodafone IPv6 Host Exposure rule for UDP 51820, WireGuard traffic was checked with:

```bash
sudo tcpdump -ni <EXTERNAL_INTERFACE> 'udp port 51820'
```

A successful test showed UDP packets arriving from the external client.

WireGuard status was checked with:

```bash
sudo wg show
```

A successful connection showed:

```text
latest handshake: <recent time>
transfer: <bytes received>, <bytes sent>
endpoint: <client endpoint>
```

---

## Cleanup After Testing

The temporary HTTP test should be removed after troubleshooting.

Remove the UFW rule:

```bash
sudo ufw status numbered
sudo ufw delete <RULE_NUMBER>
```

Remove the temporary Vodafone Station rule:

```text
Test-HTTP-8080
```

Keep only the WireGuard rule:

```text
WireGuard-VPN UDP 51820
```

---

## Important Limitations

### External Client Must Support IPv6

If the home VPN server is reachable only through IPv6, the external client network must also support IPv6.

This means:

```text
Client with IPv6: can connect
Client with IPv4 only: cannot connect directly
```

### Dynamic IPv6 May Change

The public IPv6 endpoint can change after:

- router reboot
- reconnect
- network changes
- DHCPv6 renewal
- switching from Wi-Fi to Ethernet

If the endpoint changes, the WireGuard client profile must be updated.

---

## Future Improvement

A cleaner future setup would be:

```text
FRITZ!Box with WireGuard directly on the router
+
MyFRITZ! or Dynamic DNS
+
Dual Stack internet connection
```

This would avoid exposing a desktop PC and would make the VPN easier to maintain.
