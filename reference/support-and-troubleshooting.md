# Support and Troubleshooting

Use this page when a terminal does not report or a reading is not correct.

## Basestation does not open

Check that the Basestation has power and a site-network connection. Use a computer
on the same site network. If `https://modulink.local` does not open, ask the site
network owner for the Basestation address.

## Terminal does not report

Check terminal power. Check the terminal identity and product profile. For Indi LoRa
or Agri, check LoRaWAN coverage and registration.

## Reading is not correct

Check the field wiring and the instrument data sheet. Check the configured signal
type, unit, and range. Do not change scaling values until you confirm the
instrument model and wiring.

## Output does not give the expected result

Make the equipment safe. Check the output configuration and the terminal report.
Use an independent field check to confirm the equipment state. Do not bypass an
independent safety interlock.

## LoRa joins but no Modulink data appears

Check the exact DevEUI, the assigned radio profile, and fresh uplink frames.
Confirm the device belongs to the configured Modulink application in ChirpStack.
A join-accept alone is insufficient; verify a subsequent uplink and its receipt
in **Devices → Live Data**. Check the unit's key against its private handover.

## Falcon is blank while Devices has readings

Check the site's asset-group membership and application availability. On current
Falcon, check registered measurement assignments, type, freshness, and time policy.
On the older raw-channel form, check that CH1 uses channel 0 and CH2 uses channel 1,
and that each channel has a saved sensor model. Do not leave a current-input row
on voltage channel 16.

## Reading is consistently offset

Check sensor output endpoints, unit, physical input, and saved calibration path.
Use the [sensor verification procedure](../workflows/configure-sensors.md).
Do not apply legacy ADC counts to current Core electrical-unit fields.

## Contact support

Provide the product name, terminal identity, site, time, observed condition,
connected equipment model, and any alert text. Do not send passwords or device
keys.

Last reviewed: 2026-09-25.
