# Install and use Vibi R1

**Draft for operator rehearsal.** Use this guide with a configured Basestation and a Vibi R1 released for your site by Modulink. The signed-kit installation and independent operator rehearsal are pending. Ask your installer which firmware, station software and Machine Monitoring features your handover covers.

## Check the kit and mount

1. Match the enclosed R1 and its 16-character device identifier (DevEUI) to the handover. Check the specified power supply and lead, mount and attachment instructions, antenna and coax, external temperature probe and its attachment. Confirm which items the site supplies. Obtain the station address, access for the installer and operator, and the support contact.
2. Agree on one fixed measurement point with the equipment owner. Record the machine, panel or housing, and how the sensor axes face relative to the machine. Two points on the same machine can give different spectra. If the mounting method, axis orientation or supply specification is missing, resolve it with the installer before fitting the unit.
3. With the equipment safe to approach under the site's procedures, fit the enclosure to the approved stationary surface using the supplied mount instructions. Check that it sits firmly. Secure the external probe at the specified machine contact point. Route its lead and the antenna cable clear of moving parts, hot surfaces and service access. Follow the kit instructions for antenna connection and power.
4. Photograph the point, case orientation and probe contact with the site owner's permission. Record the mount method and photo reference so another technician can reproduce the position after service.

## Commission one point

1. Open the supplied [Basestation](../hardware/basestation.md). Have the station administrator confirm radio registration for the label DevEUI and Vibi profile. In **Devices**, match that identifier, even if another unit has the same display name. After power-up, wait for the authenticated device announcement. A registration row or radio join alone can appear before any measurements.
2. Open the device's **Configuration** tab. If there is already an effective acquisition configuration, check it against the handover. On a new unit, the administrator can choose **Create acquisition draft** when offered. Its defaults are acquisition enabled, a 30-second interval and ±4 g. Confirm the site's approved values.
3. When the device is available, the administrator selects **Review configuration application**, checks the settings and deadline, confirms **Allow Core to apply these acquisition settings**, then selects **Apply reviewed configuration**. Use **Check original request status** to follow the same request. After the device reports application, refresh configuration and check the effective settings. If the request is rejected or times out, record the status and consult the installer.
4. Open **Live Data → Vibi Basic**. Watch at least two successive report numbers from this device and session. Check X, Y and Z for AC RMS acceleration, absolute peak acceleration and a spectrum. Record the interval, sample number, revision, receipt time and valid-bin coverage. A recent summary can arrive while parts of the spectrum are still missing.
5. For a handover specifying paired temperatures, verify the two readings below, including their times and quality, before accepting the point. Record any missing measurement in the [installation record](../reference/installation-record.md).

## Read the two temperatures

The paired-temperature firmware and Core decoder are candidates. The two sensors have been read on a bench unit and the Core path has been tested with fixtures. Acceptance requires fresh readings from your released unit in **Devices → Live Data**. Use **Telemetry History** to check whether each stream advances.

| Stream | What it measures | What to check |
| --- | --- | --- |
| Machine temperature (`machine_temperature`, °C) | The external DS18B20 at the documented machine contact point. | Check contact, timestamp, sensor age and quality. A disconnected probe should leave this channel without a value. |
| Ambient temperature (`ambient_temperature`, °C) | The STM32 package inside the enclosure. Enclosure conditions and electronics heating affect this reading. | Compare with a nearby air thermometer during commissioning and record placement and difference. Use the site-qualified interpretation for air temperature. |

Treat each channel independently. A fresh ambient reading can accompany a disconnected machine probe. A stale value describes an earlier measurement. A valid 0 °C is a reading. Preserve the quality reason for an unavailable value and leave its numeric field blank.

## Capture a normal operating reference

1. Ask the machine owner to identify a known-good run. Give the reference a name and version. Record the device, mount and orientation, applied settings, machine state, speed, load and program. Use the maintenance log for the reference and service notes.
2. Start before the run and continue through the return to idle. Note times with the time zone as the machine changes state. On a washer, for example, mark idle, acceleration, stable spin and stop. Label a report that spans two phases as a transition. If you cannot align a receipt with the actual phase, label it unknown.
3. Save complete, fresh X/Y/Z readings from repeated intervals in each stable state you intend to compare. Use the spectrum export below. Keep the sample identities, coverage and both temperature records with the operator's state notes. Exclude clipped, partial or stale intervals from the reference. Record where coverage was insufficient.
4. Have the machine owner approve the representative intervals. Compare later runs at the same point, orientation, speed and load. A quieter wash followed by a louder spin is a reason to select a different reference. After remounting or changing acquisition settings, collect and approve a new version.

## Review a machine and record the outcome

Open **Vibi → Station probes** on a station with the Skill enabled. Under **Registered device**, select the installed unit. For each axis, check the observation time, quality and valid-bin count. The 10–100 Hz and 1000–3000 Hz values summarize power in those bands. **Incomplete band** means the required bins could not support a value. The **Demo fleet** contains simulated machines and service records.

The read-only station view can report **unassessed**. Use the approved reference from the maintenance log. A candidate Machine Monitoring workflow adds state-specific reference versions and inspection suggestions. On a station released with that workflow, confirm the selected machine, operating state, reference version and evidence before acting on a suggestion. If there is no matching reference or coverage, record “insufficient evidence” and collect another comparable interval.

For a repeated change in a matched state, open the device spectrum and identify the affected axis and frequency range. Ask the maintenance technician to inspect under site procedures. Enter the time, device, state/load, reference version, sample and revision, changed band, quality, technician's observation, action and follow-up reading in the service record. An entry such as “mount loose, refitted, new reference required” distinguishes what the technician saw from a possible cause suggested by a chart.

## Inspect and export reported spectra

1. In **Devices → Live Data → Vibi Basic**, read **Latest measurement** for the newest receipt age and XYZ coverage. AC RMS gives the changing acceleration level in g. Absolute peak gives the largest absolute acceleration during the interval. The peak *PSD* in Vibi Basic identifies the strongest received frequency bin in g²/Hz.
2. Use **Axis** to choose X, Y or Z and **Sample** to choose the receipt of interest. **Magnitude** combines the axes and needs usable data from all three at that bin. Under **Power spectral density**, move **Frequency bin** to read the lower and upper frequency edges and linear PSD. Report the range shown. A single bin can include several sources of vibration.
3. Read **Spectral history** from left to right in receipt time and bottom to top in frequency. Color shows PSD in dB. A blank bin means the value is unavailable. **Show waterfall** displays successive spectra with frequency across each trace. Receipt time can lag acquisition, especially around a change of machine state.
4. Select **Export selected spectrum CSV**. Match the receipt time, source epoch, capture session, sample number, revision and axis in the file to your chosen reading before attaching it to a service note. The export contains reported frequency bins and quality; a time-domain waveform cannot be recovered from it.
5. A late packet can revise the same sample. After **Refresh history**, recheck the selection and exported identity. In the candidate with the history fix, selection follows the same sample to its new revision and an out-of-window selection has no export. On earlier versions, reselect the receipt explicitly. Discard any mismatched export.

## Recover a reading

| Observation | Operator action and recovery check |
| --- | --- |
| The station cannot be opened | Check station power, site network and the address in the handover. Follow [Basestation troubleshooting](../reference/support-and-troubleshooting.md). |
| The device is listed but has no fresh report | Match the label DevEUI, check the approved supply and external antenna connection, and ask the station administrator to confirm Vibi registration, a fresh uplink and effective configuration. Check that two new sample numbers arrive. |
| **Stale data** or the same old sample | Read the receipt age and effective interval. The Vibi Basic warning appears when age exceeds the greater of 90 seconds and two expected intervals. Use history to identify the last good receipt. Resume comparison after new usable samples arrive. |
| Recent report with blank bins, incomplete band or missing RMS | Inspect each axis and the stream's quality details. Record missing, invalid, clipped or conflicting data. Refresh history and record the new revision if coverage improves. Keep a valid numeric zero as zero. |
| One temperature is missing or stale | Check that the handed-over versions include paired temperatures. Inspect that channel's quality and the accessible probe attachment or connection under site procedures. Verify fresh readings on both channels separately. |
| A restart or update was interrupted | Record the last receipt, device identity, configuration status and any update message. Follow only the restart procedure provided for this kit. After service, match the device and effective configuration again, record the new session if it changed, and repeat the commissioning checks. Contact Modulink for signed-image recovery or if the unit remains offline. |

Use the support contact in your handover. Include machine and point, versions, time zone, last good sample and revision, first affected receipt, a description of what changed, and the authorized screenshots or CSV that show the problem. Keep credentials and device keys out of attachments.
