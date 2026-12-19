# Modulink Basestation

The Modulink Basestation is the on-site hub for your Modulink system. It runs
the software that receives terminal data and provides dashboards, alerts,
history, and user access.

## What it connects

- Indi LoRa and Agri terminals through the on-site LoRaWAN network.
- Your database or business application through the API, when included in your
  deployment scope.

## Before installation

- Choose a dry location with stable power.
- Confirm access to your site network.
- Confirm LoRa coverage if you will use Indi LoRa or Agri.
- Identify the people who will manage users, backups, and recovery.

## Supported v1.0 Environments

- **Turnkey Base Station appliance:** Raspberry Pi 5 (`aarch64` Linux) with an SPI or USB LoRaWAN concentrator.
- **BYOC Tier-1 (Ubuntu Linux):** Ubuntu 22.04 LTS or 24.04 LTS (`x86_64` or `arm64`) with Docker Engine, Docker Compose v2, and a USB LoRaWAN concentrator (WM1302 USB).
- **BYOC Tier-2 (macOS):** macOS (Apple Silicon or Intel) with Docker Desktop and a USB LoRaWAN concentrator (`modulink-concentratord` Basics Station bridge).
- **Deferred post-v1.0:** Windows 11 / WSL2 BYOC and Ethernet/LAN LoRaWAN gateways are not supported in v1.0.

## Minimum BYOC Host Requirements

| Resource | Minimum Specification |
| --- | --- |
| CPU | 4 vCPU |
| Memory | 4 GB RAM |
| Storage | 32 GB SSD (3,000+ IOPS recommended for PostgreSQL WAL and telemetry retention) |
| Container runtime | Docker Engine 24.0+ with Docker Compose v2 (Ubuntu) or Docker Desktop (macOS) |
| USB interface | 1× USB 2.0/3.0 port with CDC/ACM serial access for the WM1302 USB concentrator |
| Network interface | 1× 100 Mbps+ Ethernet/LAN interface |

## Host Port Matrix

| Port | Protocol | Purpose |
| --- | --- | --- |
| `80` | TCP | HTTP entry (redirects to HTTPS) |
| `443` | TCP | HTTPS Web UI, OpenAPI REST API, authenticated event stream, and MCP |
| `502` | TCP | Modbus TCP ingress/egress (when Modbus TCP is enabled) |
| `3001` | TCP | LoRa Basics Station mTLS (`wss://`) concentrator bridge |
| `41641` | UDP | Encrypted peer-to-peer remote mesh transport (when remote mesh is enabled) |

## What you do after setup

Use a browser on the site network to open the Basestation. Sign in with your
assigned account. Use Devices to review terminals. Use Instrument Manager to
configure installed instruments and supported outputs.

Last reviewed: 2026-12-19.
