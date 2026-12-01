# CR-S406 — Research dossier

**Question:** Does a Capacitive Screen Measure Pressure?
**Cycle:** 019
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Position sensing grid contrasted with separate force sensor strain gauge.

## Evidence notes
- It measures changes in capacitance across electrodes.
- That is not the same as measuring force.
- The contact area can change with pressure, but that is an indirect cue.
- Dedicated force sensors can measure deformation or load separately.
- Some devices combine several sensing methods.
- Software should not treat every touch coordinate as a pressure reading.
- Pressure-sensitive features depend on the hardware design.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Texas Instruments, CapTIvate Technology Guide — Capacitive Sensing Basics. Explains capacitance, self-capacitance and mutual/projected-capacitance sensing; in mutual-cap systems a finger disrupts the electric-field coupling between Tx and Rx electrodes, reducing measured mutual capacitance. https://software-dl.ti.com/msp430/msp430_public_sw/mcu/msp430/MSPWare/2_40_00_37/exports/MSPWare_2_40_00_37/captivate/docs/users_guide/html/ch_basics.html
- Analog Devices, Projected-Capacitive Touch Systems from the Controller Point of View (2011). Discusses sensor/controller architecture, self vs mutual capacitance, multi-touch, signal-to-noise ratio, display and environmental noise, stylus and glove use. https://www.analog.com/en/resources/technical-articles/projectedcapacitive-touch-systems-from-the-controller-point-of-view.html
