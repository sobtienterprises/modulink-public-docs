# Modulink Documentation

Use these product guides and installation procedures with the handover for your
Modulink system. The industrial procedures include the Rev E installation manual,
updated for the current application source. Start with a supplied, configured
Basestation; these pages do not build a blank station image.

Read the [remaining self-install gaps](reference/self-install-gaps.md) before
planning an unattended installation. Current Indi LoRa and Agri still need
complete product-specific field installation instructions and acceptance evidence.

## Products

| Product | Connection | Use |
| --- | --- | --- |
| [Modulink Basestation](hardware/basestation.md) | Site network | Runs dashboards, alerts, history, and user access. |
| [Indi Wi-Fi](hardware/indi-wifi.md) | Wi-Fi | Connects industrial instruments and compatible control interfaces. |
| [Indi LoRa](hardware/indi-lora.md) | LoRaWAN | Connects line-powered industrial equipment at low data rates. |
| [Agri](hardware/agri.md) | LoRaWAN | Monitors soil conditions and controls one latching irrigation valve. |
| [Vibi R1](workflows/use-vibi.md) | LoRaWAN | Monitor machine vibration. Draft installation and operator guide. |

## Start here

1. [Plan a Deployment](workflows/plan-a-deployment.md).
2. [Set Up a Basestation](workflows/set-up-a-basestation.md).
3. Read [Field Wiring](reference/safety-and-wiring.md) and match the product's drawing.
4. [Connect Indi Wi-Fi](workflows/connect-indi-wifi.md) or [connect a LoRa terminal](workflows/connect-lora-terminal.md).
5. [Register and Commission a Terminal](workflows/commission-a-terminal.md).
6. [Set Up Sensors and Verify Readings](workflows/configure-sensors.md).
7. [Configure Terminal Settings and Outputs](workflows/configure-instruments.md), if used.
8. Set up the application: [Falcon](workflows/set-up-falcon.md) and [operate Falcon](workflows/operate-falcon.md), or [set up Agri Irrigation](workflows/set-up-agri-irrigation.md) and [operate it](workflows/operate-irrigation.md).
9. For a timed Indi LoRa output demonstration, use the [Industrial Demonstrator workflow](workflows/use-benchtop.md).
10. Complete the [Installation Record and Acceptance Checklist](reference/installation-record.md).

## What this site does not contain

This site does not contain passwords, device keys, factory procedures, or
internal engineering records. Contact Modulink when you need those items.

Last reviewed: 2026-09-27.
