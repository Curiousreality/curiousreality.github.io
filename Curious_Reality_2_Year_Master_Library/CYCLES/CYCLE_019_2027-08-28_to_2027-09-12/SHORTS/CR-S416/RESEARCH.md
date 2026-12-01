# CR-S416 — Research dossier

**Question:** Why Can Some Touchscreens Work Through Thick Glass While Others Cannot?
**Cycle:** 019
**Relationship:** LONG_RELATED
**Anchor connection:** How Does a Touchscreen Know Exactly Where You Touched?

## Core mechanism / explanation
Cover-glass thickness cross-section and field strength comparison.

## Evidence notes
- A thicker dielectric layer changes the electric field coupling.
- The finger’s signal can become weaker as the distance increases.
- Electrode geometry and controller sensitivity determine usable thickness.
- A stronger signal design may improve the margin.
- But noise and display integration still matter.
- A different material also changes the dielectric properties.
- Manufacturers tune the sensor stack for the intended cover.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Texas Instruments, CapTIvate Technology Guide — Capacitive Sensing Basics. Explains capacitance, self-capacitance and mutual/projected-capacitance sensing; in mutual-cap systems a finger disrupts the electric-field coupling between Tx and Rx electrodes, reducing measured mutual capacitance. https://software-dl.ti.com/msp430/msp430_public_sw/mcu/msp430/MSPWare/2_40_00_37/exports/MSPWare_2_40_00_37/captivate/docs/users_guide/html/ch_basics.html
- Analog Devices, Projected-Capacitive Touch Systems from the Controller Point of View (2011). Discusses sensor/controller architecture, self vs mutual capacitance, multi-touch, signal-to-noise ratio, display and environmental noise, stylus and glove use. https://www.analog.com/en/resources/technical-articles/projectedcapacitive-touch-systems-from-the-controller-point-of-view.html
