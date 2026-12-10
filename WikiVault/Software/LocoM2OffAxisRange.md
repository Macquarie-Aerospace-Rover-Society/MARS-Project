# LocoM2 @ 45 degrees off axis

Range estimate for the Ubiquiti NanoStation LocoM2 when the rover is 45 degrees off the antenna's axis. Created 29 September 2026.

The beam plots are in the datasheet: <https://dl.ubnt.com/datasheets/nanostationm/nsm_ds_web.pdf>

The 45 degree values, corresponding to a 90 degree beam, are marked in red:

![Vertical and horizontal azimuth beam plots with the 45 degree line marked](../images/locom2-beam-plots-45deg.png)

The signal loss at 45 degree off axis is approx -5 dB for the vertical signal. (The LocoM2 has two antennas: Vertical & horizontal polarisation)

Looking at the specs the output power ON AXIS is:

![2.4 GHz TX power specifications: 18 dBm at 54 Mbps](../images/locom2-tx-power-spec.png)

So 45 degree off axis, the TX power is 18-5 = 13 dBm

The calculations below show the 45 degree off-axis range will be approx 540m

![Link budget calculation: 13 dBm transmit, 8.5 dBi antenna gain each end, -70 dBm receiver sensitivity, maximum range 0.54 km](../images/locom2-link-budget-45deg.png)
