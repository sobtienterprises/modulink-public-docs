# Install and use Vibi R1

**Draft installation and operator guide.** An independent operator used an ordinary station account to find a reviewed appliance report and export its spectrum. Hands-on installation and recovery still await independent rehearsal. Confirm the kit, firmware, station software and Machine Monitoring features in your site handover.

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
3. On a station with the Machine Monitoring review controls, open **Vibi → Station probes** and select the physical device. Expand **Review or approve a report**. Select the machine profile and enter the mount and orientation, load or program, observed state and **Reference version**. For a pump, fan or treadmill, fill in the additional operating details shown for that profile.
4. When the owner confirms those conditions held for the whole interval, check the report number and select **Approve reference report**. Wait for a new complete report before the next approval. For a washer the Skill needs six distinct, known-normal reports in the same state. Include representative motion; choosing only the quiet settling intervals can make ordinary agitation trigger an inspection prompt. Exclude intervals with clipping, missing readings or a phase change.
5. At **Reference ready**, use **Use a saved reference** to select these settings for a later run. Check the mount, state, speed and load, then select **Compare this report**. Commission a new reference version after a remount or settings change. Keep the reference version and any [exported spectra](#inspect-and-export-reported-spectra) with the maintenance record.

## Review a machine and record the outcome

Open **Vibi → Station probes** and select the unit under **Registered device**. Match the identifier to the physical probe. On a station with the review controls, check the report number and time in each section.

- **Latest probe measurement** shows the newest report, its quality and the combined vibration power across X, Y and Z at 10–100 Hz. A powered probe can send fresh, quiet readings while the machine is off. If power is unavailable, open **Latest axis readings** and check all three timestamps, valid-bin counts and band values. After a probe loses power, wait for a new report before assessing current motion.
- **Last reviewed report** shows the specific report an operator assessed, with the state and load entered at that time. It can be from a previous cycle. **Reference needed** gives the approval count for that review. **Insufficient evidence** gives the reason a comparison could not be made. **Awaiting repeat measurement** calls for another interval under the same conditions.

![Example station screen. Report 303 has fresh three-axis power. An earlier review of report 34 says Reference needed, with zero of six approvals.](../assets/screenshots/vibi-measurement-and-review.png)

**Recording replay** opens an annotated recording supplied for a training session. Select **Choose file**, open the recording and use **Play** or the bin controls to follow its notes. **First inspection suggestion** jumps to the first such result when the recording contains one. The file and its reference are used for playback in your browser. Return to **Station probes** for the physical machine. **Simulated fleet** opens the example machines.

For a repeated change in a matched state, inspect the spectrum for the reviewed report and record the affected axis and frequency range. Ask the maintenance technician to inspect under site procedures. Enter the time, device, state/load, reference version, sample and revision, changed band, quality, technician's observation, action and follow-up reading in the service record. An entry such as “mount loose, refitted, new reference required” distinguishes what the technician saw from a possible cause suggested by a chart.

## Inspect and export reported spectra

### Open the report from Machine Monitoring

The report link requires both the Machine Monitoring and Vibi Basic candidate updates. Check your station handover for availability.

1. In **Machine Monitoring → Station probes**, choose the physical Vibi under **Registered device**. If two probes have the same name, use the last four characters shown in the picker to find yours. Confirm the full DevEUI in **Devices** against the label on the unit.
2. Expand **Recent inspections, references, panel observations and findings**. Find the event you reviewed and select **Inspect spectrum for report …** beside its report number and revision. The same link appears under **Last reviewed report**. A panel-only observation has no associated sample.
3. In **Vibi Basic**, read **Opened from report …, reviewed at revision …**. The report is already selected in a 30-minute window around its first receipt. Leave **Sample** on that report and choose X, Y or Z under **Axis**.
4. Scroll down past **Power spectral density**. Just below the **Frequency bin** slider, select **Export selected spectrum CSV**. The file contains the bins for the selected axis, including each bin’s frequency range and quality.
5. Open the completed download, `vibi-spectrum.csv`. Match `sample_number`, `sample_revision` and `axis` to the report on screen. Keep the file with your service note. Its receipt time, source epoch and capture session distinguish reports that reuse the same number.

![Vibi Basic on a phone. Export selected spectrum CSV sits between the Frequency bin slider and the Spectral history heading. Below it, diagonal stripes mark clipped or saturated readings.](../assets/screenshots/vibi-spectrum-export.png)

**If the revision changed**, the page also says **Core now shows revised data at revision …**. The CSV contains that newer revision of the same report. Record both the revision originally reviewed and the revision exported.

**If the reviewed spectrum is unavailable**, Core may retain only an earlier revision, or the matching report may be missing from history. The reviewed selection has no export. Record the unavailable report number and revision. **Open latest spectrum in Vibi Basic** and **Back to latest measurements** take you to current readings. A current reading or a neighboring report cannot stand in for the reviewed sample.

### Find a report manually on an older station

1. Note the event's device, report number, revision and receipt time with its time zone. In **Devices**, select the same physical unit. Use **Telemetry History** to locate the receipt if needed, then open **Live Data → Vibi Basic**.
2. If the receipt falls outside the displayed history and your version offers **History window**, set **Window ending (local time)** so the receipt falls inside the preceding 30 minutes. Select **Show window**.
3. Under **Sample**, choose the matching report and receipt. Choose **Axis**, then **Export selected spectrum CSV**. Check the epoch, session, sample number, revision and axis against the event, including after **Refresh history**. If you cannot match the report, record the gap and leave the export out of the service note.

### Read the spectrum

- **Frequency bin** shows the frequency range and linear power spectral density (PSD) in g²/Hz. **Magnitude** combines usable X, Y and Z data in that bin. Record the range shown, since several vibration sources can fall within it.
- **Spectral history** runs from left to right in receipt time and bottom to top in frequency. Color shows measured PSD in dB. A blank bin is unavailable. Where the legend marks clipping or saturation, the bin has no measured PSD. **Show waterfall** displays successive spectra with frequency across each trace. Receipt time can lag acquisition around a change of machine state.
- In **Latest measurement**, AC RMS describes changing acceleration in g. Absolute peak is the largest absolute acceleration during the interval. Peak XYZ spectral density identifies the strongest received frequency bin in g²/Hz. A spectrum CSV contains frequency bins and their quality. It cannot reconstruct the time-domain waveform.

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
