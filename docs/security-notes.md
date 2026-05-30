# Security Notes

## Goal

This document defines the security rules used for this WireGuard VPN project.

The main objective is to keep the public GitHub repository safe by avoiding the publication of sensitive data.

---

## Do Not Commit Secrets

Never commit the following files or values:

- WireGuard private keys
- Real WireGuard client configuration files
- QR codes
- Real public IPv4 addresses
- Real public IPv6 addresses
- Real MAC addresses
- Router serial numbers
- Router screenshots containing sensitive data
- Real DNS or Dynamic DNS hostnames if they identify the home network

---

## Safe to Commit

The following values are safe to commit as examples:

```text
10.66.66.0/24
10.66.66.1/24
10.66.66.2/32
fd42:42:42::/64
fd42:42:42::1/64
fd42:42:42::2/128
UDP 51820
wg0
<EXTERNAL_INTERFACE>
<VPN_SERVER_PUBLIC_IPV6>
<SERVER_PRIVATE_KEY>
<SERVER_PUBLIC_KEY>
<CLIENT_PRIVATE_KEY>
<CLIENT_PUBLIC_KEY>
```

These are example addresses or placeholders.

---

## Unsafe to Commit

Do not commit real values like:

```text
PrivateKey = real_private_key_here
Endpoint = [real_public_ipv6_here]:51820
MAC Address = real_mac_address_here
```

Use placeholders instead:

```text
PrivateKey = <SERVER_PRIVATE_KEY>
Endpoint = [<VPN_SERVER_PUBLIC_IPV6>]:51820
MAC Address = <SERVER_MAC_ADDRESS>
```

---

## WireGuard Keys

WireGuard uses public/private key pairs.

### Private Keys

Private keys must stay private.

Examples:

```text
server_private.key
phone_private.key
```

These files must never be committed.

### Public Keys

Public keys are less sensitive than private keys, but this project still uses placeholders in the public repository.

Example placeholder:

```text
PublicKey = <CLIENT_PUBLIC_KEY>
```

---

## QR Codes

WireGuard QR codes contain the full client configuration, including the client private key.

Do not:

- commit QR codes
- upload QR code screenshots
- share QR codes publicly
- store QR codes in the repository

---

## Screenshots

Screenshots must be sanitized before being committed.

Remove or hide:

- public IP addresses
- IPv6 prefixes
- MAC addresses
- serial numbers
- router identifiers
- QR codes
- private keys
- client endpoints

Recommended approach:

```text
Do not commit real screenshots unless they are fully redacted.
Prefer diagrams and sanitized examples instead.
```

---

## .gitignore Rules

The repository `.gitignore` should block sensitive local files.

Recommended entries:

```gitignore
*.key
*.conf.real
*.conf.private
*.qr
secrets/
private/
keys/
qr-codes/
etc-wireguard/
*.log
```

---

## Real Configuration Storage

Real WireGuard configuration files should stay on the local system:

```text
/etc/wireguard/wg0.conf
/etc/wireguard/clients/
```

Only sanitized examples should be copied to the repository:

```text
configs/wg0.conf.example
configs/phone-split.conf.example
configs/phone-full-ipv4.conf.example
configs/phone-full-dual.conf.example
```

---

## Before Committing

Before every commit, run:

```bash
git status
```

Then inspect file changes:

```bash
git diff
```

Search for possible secrets:

```bash
grep -R "PrivateKey" .
grep -R "Endpoint" .
grep -R "2a0" .
grep -R "192.168" .
```

Review every match before committing.

---

## Emergency: Secret Was Committed

If a private key or QR code was committed:

1. Stop using that key immediately.
2. Generate a new key pair.
3. Remove the exposed peer from the server.
4. Recreate the client configuration.
5. Remove the secret from Git history if the repository was public.

Treat exposed private keys as compromised.
