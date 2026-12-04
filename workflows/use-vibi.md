# Install and use Vibi R1

**Draft for operator rehearsal.** Signed R1 firmware has completed a single-probe bench run. The independent installation and appliance rehearsal are pending. Use the configured Basestation and Vibi R1 released for your site. Confirm the firmware, station software and Machine Monitoring features in your handover.

- [Commission a point](#commission-one-point)
- [Inspect and export a spectrum](#inspect-and-export-reported-spectra)
- [Recover a reading](#recover-a-reading)

## Check the kit and mount

Match the R1 label's 16-character device identifier (DevEUI) to the handover. Check the packing list and confirm who supplies each item.

- Specified power supply and lead
- Enclosure mount and its fitting instructions
- Antenna and coax cable
- External temperature probe and its attachment

Obtain the station address, installer and operator access, and support contact.

1. **Choose the point.** With the equipment owner, identify a fixed panel or housing. Record the machine, location and sensor-axis orientation. Resolve any missing mount, orientation or supply specification before fitting the unit.
2. **Fit the enclosure.** Make the equipment safe to approach under site procedures. Follow the supplied mount instructions and check the enclosure sits firmly on the approved stationary surface.
3. **Attach the probe and route the leads.** Secure the probe to the specified machine contact point. Keep the leads clear of moving parts, hot surfaces and service access. Follow the kit instructions for antenna connection and power.
4. **Record the position.** With permission, photograph the point, orientation and probe contact. Save the mount method and photo reference so the placement can be reproduced after service.

## Commission one point

### Administrator setup

1. Open the supplied [Basestation](../hardware/basestation.md). Confirm radio registration for the label DevEUI and Vibi profile. Match the identifier in **Devices** and wait for the authenticated device announcement after power-up. A similarly named unit or a radio join alone cannot confirm this point is reporting.
2. In **Configuration**, check the effective acquisition settings against the handover. If they already match, proceed to the operator checks. On a new unit, choose **Create acquisition draft** when offered. Its defaults are acquisition enabled, a 30-second interval and ±4 g.
3. To apply the approved settings, select **Review configuration application**. Check settings and deadline, confirm **Allow Core to apply these acquisition settings**, then select **Apply reviewed configuration**.
4. Use **Check original request status** to follow that request. When the device reports application, refresh and verify the effective settings. Record a rejection or timeout and consult the installer.

### Operator acceptance

1. Open **Live Data → Vibi Basic**. Watch at least two successive report numbers from this device and session. Check X, Y and Z for AC RMS acceleration, absolute peak acceleration and a spectrum.
2. Record the interval, sample number, revision, receipt time and valid-bin coverage. A recent summary can arrive while parts of the spectrum are still missing.
3. Verify the time and quality of [both readings](#read-the-two-temperatures). Enter any missing measurement in the [installation record](../reference/installation-record.md) before accepting the point.

## Read the two temperatures

Signed R1 firmware 0.1.4 delivered both temperatures to Core in each of 11 consecutive 30-second bench reports. At your installation, open **Devices → Live Data** for the DevEUI on the puck. Check that each temperature has a fresh receipt and advances in **Telemetry History**.

### Machine temperature

`machine_temperature` (°C) comes from the external DS18B20 at the machine contact point. Check the contact, timestamp, sensor age and quality. If the probe is disconnected, this channel should have no value.

### Ambient temperature

`ambient_temperature` (°C) comes from the STM32 package inside the enclosure. Enclosure conditions and electronics heating affect it. During commissioning, compare it with a nearby air thermometer and record the placement and difference. Use the site's qualified interpretation for air temperature.

Treat each channel independently. A fresh ambient reading can accompany a disconnected machine probe. A stale value describes an earlier measurement. A valid 0 °C is a reading. Preserve the quality reason for an unavailable value and leave its numeric field blank.

## Capture a normal operating reference

1. Ask the machine owner to identify a known-good run. Give the reference a name and version. Record the device, mount and orientation, applied settings, machine state, speed, load and program. Use the maintenance log for the reference and service notes.
2. Start before the run and continue through the return to idle. Note times with the time zone as the machine changes state. On a washer, for example, mark idle, acceleration, stable spin and stop. Label a report that spans two phases as a transition. If you cannot align a receipt with the actual phase, label it unknown.
3. Save complete, fresh X/Y/Z readings from repeated intervals in each stable state you intend to compare. Use the [spectrum export](#inspect-and-export-reported-spectra). Keep the sample identities, coverage and both temperature records with the operator's state notes. Exclude clipped, partial or stale intervals from the reference. Record where coverage was insufficient.
4. Have the machine owner approve the representative intervals. Compare later runs at the same point, orientation, speed and load. A quieter wash followed by a louder spin is a reason to select a different reference. After remounting or changing acquisition settings, collect and approve a new version.

## Review a machine and record the outcome

Open **Vibi** in the station’s Skills menu. In **Machine Monitoring → Station probes**, use **Registered device** to select the unit you matched in Devices. With the probe powered down, its last timestamp stays fixed. After power returns, look for the next report before reviewing the machine. For each axis, check the observation time, quality and valid-bin count. The 10–100 Hz and 1000–3000 Hz values summarize power in those bands. **Incomplete band** means the required bins could not support a value. The **Simulated fleet** link opens example machines and service records.

The read-only station view can report **unassessed**. Use the approved reference from the maintenance log. A candidate Machine Monitoring workflow adds state-specific reference versions and inspection suggestions. On a station released with that workflow, confirm the selected machine, operating state, reference version and evidence before acting on a suggestion. If there is no matching reference or coverage, record “insufficient evidence” and collect another comparable interval.

For a repeated change in a matched state, open the device spectrum and identify the affected axis and frequency range. Ask the maintenance technician to inspect under site procedures. Enter the time, device, state/load, reference version, sample and revision, changed band, quality, technician's observation, action and follow-up reading in the service record. An entry such as “mount loose, refitted, new reference required” distinguishes what the technician saw from a possible cause suggested by a chart.

## Inspect and export reported spectra

1. In **Devices → Live Data → Vibi Basic**, read **Latest measurement** for the newest receipt age and XYZ coverage. AC RMS gives the changing acceleration level in g. Absolute peak gives the largest absolute acceleration during the interval. The peak *PSD* in Vibi Basic identifies the strongest received frequency bin in g²/Hz.
2. Use **Axis** to choose X, Y or Z and **Sample** to choose the receipt of interest. **Magnitude** combines the axes and needs usable data from all three at that bin. Under **Power spectral density**, move **Frequency bin** to read the lower and upper frequency edges and linear PSD. Report the range shown. A single bin can include several sources of vibration.
3. Read **Spectral history** from left to right in receipt time and bottom to top in frequency. Color shows PSD in dB. A blank bin means the value is unavailable. **Show waterfall** displays successive spectra with frequency across each trace. Receipt time can lag acquisition, especially around a change of machine state.
4. Select **Export selected spectrum CSV**. Match the receipt time, source epoch, capture session, sample number, revision and axis in the file to your chosen reading before attaching it to a service note. The export contains reported frequency bins and quality; a time-domain waveform cannot be recovered from it.
5. A late packet can revise the same sample. After **Refresh history**, recheck the selection and exported identity. In the candidate with the history fix, selection follows the same sample to its new revision and an out-of-window selection has no export. On earlier versions, reselect the receipt explicitly. Discard any mismatched export.

## Recover a reading

### The station will not open

Check station power, site network and the address in the handover. Follow [Basestation troubleshooting](../reference/support-and-troubleshooting.md).

### The device is listed but has no fresh report

Match the label DevEUI. Check the approved supply and external antenna connection. Ask the administrator to confirm Vibi registration, a fresh uplink and the effective configuration. Verify that two new sample numbers arrive.

### Vibi Basic shows stale data

Check receipt age and effective interval. **Stale data** appears when the age exceeds the greater of 90 seconds and two expected intervals. Find the last good receipt in history. Resume comparison when new usable samples arrive.

### A recent report has gaps

For blank bins, an incomplete band or missing RMS, inspect each axis and its quality details. Record missing, invalid, clipped or conflicting data. Refresh history and record the new revision if coverage improves. Preserve a valid numeric zero.

### One temperature is missing or stale

Confirm the installed versions support paired temperatures. Inspect the affected channel's quality. For the machine channel, check the accessible probe attachment or connection under site procedures. Verify fresh readings on both channels separately.

### A restart or update was interrupted

1. Record the last receipt, device identity, configuration status and any update message.
2. Follow the restart procedure supplied for this kit. Contact Modulink for signed-image recovery or if the unit remains offline.
3. After service, match the device and effective configuration again. Record the new session if it changed and repeat the [operator acceptance checks](#operator-acceptance).

### Contact support

Use the support contact in your handover. Include machine and point, versions, time zone, last good sample and revision, first affected receipt, a description of what changed, and the authorized screenshots or CSV that show the problem. Keep credentials and device keys out of attachments.
