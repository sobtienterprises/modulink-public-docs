# Set Up Agri Irrigation

Use this 4-step guided workflow to prepare an **R6 Class A** Agri terminal for
soil-tension monitoring and optional latching-valve control. Completing setup
does not open a valve or start automatic watering.

## Farm, Block, Point & Navigation

Modulink Agri organizes sites using a canonical 3-level hierarchy (`Farm -> Block -> Point`):

- **Farm** — the operation, timezone, preferred units (`cb`/`kPa`, US/Metric),
  and language (English / Español).
- **Block** — a management area with a crop preset, soil texture preset, and
  shared comfort-band thresholds. A 1-point Block auto-collapses straight into
  **Monitor & Water**; multi-point Blocks display a horizontal Point switcher
  strip.
- **Point** — an individual R6 Agri field terminal with 1–3 Watermark 200SS
  probes, an optional DS18B20 temperature probe, and an optional latching valve.

The Agri workspace uses **4+1 navigation**: **Today · Blocks · Watering ·
Activity · Settings**, with **$0 Core** and **Devices** always reachable.

## $0 Core vs. Paid Agri (Irrigation Intelligence)

| Capability | $0 Core (permanently free) | Paid Agri (Irrigation Intelligence) |
| --- | --- | --- |
| Live soil-tension readings & telemetry history | Included | Included |
| Manual timed valve runs & unconditional **STOP** | Included | Included |
| Weekly weekday schedules | Included | Included |
| Root-zone depth workflows & Wetness-First charts | — | Included |
| 48 h Rain-Skip & weather-aware advisories | — | Included |
| Bounded Auto (Dry-Start) & soft soil-response checks | — | Included |

If a paid license expires, history, manual timed runs, unconditional **STOP**,
and weekly schedules remain permanently free in **$0 Core**.

## 4-Step Guided Onboarding

Open **Irrigation → Blocks** and select **Add Point** (or **New block**) to
start the guided wizard. You do not need to register Core channels manually.

### Step 1 — Confirm Hardware (QR / DevEUI & Live Frame Join)

1. Scan the terminal's QR code or enter the **DevEUI** printed on the enclosure
   label.
2. Wait for the wizard to confirm the terminal via a **live Basestation frame
   receipt**.

> **Hardware note:** The R6 Agri enclosure has **no external button**
> (no external commissioning button) and only a **dim internal red LED** inside
> the sealed housing. Do not try to confirm field join by watching an LED
> outdoors — rely strictly on the live Basestation frame receipt shown in the
> wizard.

### Step 2 — 15-Second Commissioning Window & Probe Check

During initial setup, the terminal uses a **15 s commissioning window** (15
seconds) so live probe changes appear promptly while you check installation.
After setup, production reporting returns to the standard battery-friendly
cadence (15 min or longer; shorter intervals reduce 4× C-cell battery life).

1. Verify the auto-detected Watermark 200SS probes (1–3 installed probes).
2. Choose the physical role of the DS18B20 temperature probe: **Soil
   temperature** or **Air temperature**. If no temperature probe is installed or
   reporting, the built-in WATERMARK 200SS calculation falls back to a 24 °C
   reference and marks tension readings as **Estimated**.
3. Complete the **3-item Watermark field checklist**:
   - **Pre-soak / wet-dry cycle** — soak probes overnight before burial so
     readings settle quickly.
   - **Tight slurry contact** — seat each probe in mud slurry with zero air
     pockets around the sensor.
   - **Active root-zone placement (6–12 in from emitter)** — place probes 6–12
     inches from an active emitter in the representative root zone and away from
     direct fertilizer bands.

### Step 3 — Optional 1-Minute Live Valve Polarity Test

If a 2-wire DC latching valve is wired to the terminal, run the optional
**1-minute polarity test**:

1. Start the short test pulse from the wizard (confirm the disclosure dialog).
2. Check the irrigation line physically and answer: **“Did water physically start
   and then stop?”** Confirm the pulse current reading (IPROPI, A) looks
   consistent with the coil.
3. If flow did not start/stop as expected, stop, inspect 2-wire polarity and
   solenoid continuity in **Devices**, and retest.
4. Select **Skip** if no valve is installed yet; the Point saves cleanly in
   monitoring mode.

> **Honesty rule:** An electrical valve command, pulse acknowledgment, or
> reported open/closed state is **not metered flow** and never proves water is
> flowing through the pipe.

### Step 4 — Fast Block Setup

1. Pick an existing **Block** or enter a new **Block name** under your **Farm**.
2. Choose a **Crop preset** (Avocado, Citrus, Wine Grape, Tree Nuts, or Custom).
3. Choose a **Soil texture preset** (Sand / DG, Sandy Loam, Loam / Silt Loam, or
   Clay Loam / Clay).
4. Save the Point. New Points start safely in **Manual & Scheduled** (or
   **Monitor Only** without a valve); no automatic watering starts on save.

## R6 Class A Operating Notes

- **Downlink wait:** Because R6 is a battery-powered **LoRaWAN Class A**
  device, remote OPEN and STOP commands wait for the terminal's next check-in
  receive window (~15 min production cadence).
- **On-device failsafes:** 60-min communication watchdog auto-close, 12-hr
  maximum open ceiling, and `< 4.4 V` reserve-battery auto-close.
- **No metered flow:** Electrical state and coil-pulse current confirm solenoid
  actuation attempts only; elapsed runtime is never reported as measured volume.

## Next Steps

- Operate valves safely: [Operate Irrigation](operate-irrigation.md)
- Low-level device inspection and recovery: [Register and Commission a Terminal](commission-a-terminal.md)
- Installation limits and records: [Self-install Readiness](../reference/self-install-gaps.md) and [Installation Record](../reference/installation-record.md)

Last reviewed: 2026-12-21.
