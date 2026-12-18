# Network and Access Reference

## Addresses used during installation

| Address | Purpose | Where the client must be |
| --- | --- | --- |
| `https://modulink.local` | Operator interface | Basestation's site network |
| `https://<BASESTATION-IP>` | Direct-address fallback | Network with a route to the Basestation |
| `http://modulink.local:8080` | ChirpStack technician console | Trusted site network |

No customer-facing Wi-Fi setup portal or MQTT broker endpoint is provided in v1.0.

## Site network preparation

1. Record the site network owner and the approved local network segment.
2. Reserve the Basestation address in DHCP and record it.
3. Verify access from an operator workstation on the intended network segment.
4. Agree on remote access separately; the local hostname is not a public remote-access address.

## Ports exposed on the site network

| Port | Protocol/service | Intended use |
| --- | --- | --- |
| 443 | HTTPS | Operator interface and API |
| 80 | HTTP | Redirect to HTTPS |
| 8080 | HTTP, ChirpStack | Technician network management |

The Basestation's internal message broker runs strictly on a private container
network for internal ChirpStack-to-backend communication and is **not** a
customer-facing endpoint in v1.0. No customer MQTT broker access or credentials
are supported.

This is a summary of operator-facing services, not a complete firewall policy
for every release. DNS, DHCP, time synchronization, discovery, updates, and
optional remote access need a release-specific network plan. Do not expose
management ports to the internet as a setup shortcut.

## Credentials in the handover

Keep the administrator account, user accounts, ChirpStack account, LoRa join
credentials, and ERP key in the approved private store.
They serve different purposes. An operator token cannot replace a radio key.

The July manual printed shared defaults. Public documentation intentionally uses
placeholders. Each installation still needs a complete private credential handover
and recovery contact before an operator can install it alone.

## Time

The manual describes the Basestation as the site time source. Confirm its date,
time zone, and network time status before accepting data. Compare a fresh report's
time with the workstation. Record unexplained offsets or unknown timing quality.
Do not assume that being online proves a synchronized clock.
