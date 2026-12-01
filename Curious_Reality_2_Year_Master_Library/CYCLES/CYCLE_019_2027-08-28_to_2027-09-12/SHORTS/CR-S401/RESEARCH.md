# CR-S401 — Research dossier

**Question:** Why Does a Wet Screen Sometimes Register Ghost Touches?
**Cycle:** 019
**Relationship:** LONG_RELATED
**Anchor connection:** How Does a Touchscreen Know Exactly Where You Touched?

## Core mechanism / explanation
Droplets on glass distort a capacitance heatmap; reject/accept patterns shown.

## Evidence notes
- That is because liquids can alter capacitance too.
- A water film may bridge or distort parts of the electric field.
- The controller sees a change in its measured signal.
- A broad droplet pattern may resemble an actual touch.
- Rejection algorithms try to distinguish irregular water from a finger.
- Their success depends on sensor design and software.
- A 2017 NXP demo tested particular water conditions on one module.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Texas Instruments, CapTIvate Technology Guide — Capacitive Sensing Basics. Explains capacitance, self-capacitance and mutual/projected-capacitance sensing; in mutual-cap systems a finger disrupts the electric-field coupling between Tx and Rx electrodes, reducing measured mutual capacitance. https://software-dl.ti.com/msp430/msp430_public_sw/mcu/msp430/MSPWare/2_40_00_37/exports/MSPWare_2_40_00_37/captivate/docs/users_guide/html/ch_basics.html
- NXP Semiconductors, AN12083, Capacitive Touch software and sensitivity test results on LPC800 CAPTouch Module (2017). Reports one demonstrator’s tested results for plastic/rubber gloves, water and electromagnetic interference; these are implementation-specific results, not universal guarantees. https://www.nxp.com/docs/en/application-note/AN12083.pdf
- Analog Devices, Projected-Capacitive Touch Systems from the Controller Point of View (2011). Discusses sensor/controller architecture, self vs mutual capacitance, multi-touch, signal-to-noise ratio, display and environmental noise, stylus and glove use. https://www.analog.com/en/resources/technical-articles/projectedcapacitive-touch-systems-from-the-controller-point-of-view.html
