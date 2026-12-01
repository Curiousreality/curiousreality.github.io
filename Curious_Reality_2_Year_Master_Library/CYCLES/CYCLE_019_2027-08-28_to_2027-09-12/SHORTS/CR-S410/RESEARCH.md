# CR-S410 — Research dossier

**Question:** Why Does a Phone Reject Your Palm but Notice a Finger?
**Cycle:** 019
**Relationship:** LONG_RELATED
**Anchor connection:** How Does a Touchscreen Know Exactly Where You Touched?

## Core mechanism / explanation
Large palm contact and small fingertip cluster separated by classification layer.

## Evidence notes
- The sensor may see several electrical contact patterns.
- Palm rejection uses size, shape, timing and context.
- The controller and operating system classify likely intentional touches.
- A broad contact can be treated differently from a fingertip.
- Stylus-aware devices may use additional rules.
- No rejection algorithm is perfect in every posture.
- Edge contacts and wet skin can complicate classification.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Analog Devices, Projected-Capacitive Touch Systems from the Controller Point of View (2011). Discusses sensor/controller architecture, self vs mutual capacitance, multi-touch, signal-to-noise ratio, display and environmental noise, stylus and glove use. https://www.analog.com/en/resources/technical-articles/projectedcapacitive-touch-systems-from-the-controller-point-of-view.html
- Texas Instruments, CapTIvate Technology Guide — Capacitive Sensing Basics. Explains capacitance, self-capacitance and mutual/projected-capacitance sensing; in mutual-cap systems a finger disrupts the electric-field coupling between Tx and Rx electrodes, reducing measured mutual capacitance. https://software-dl.ti.com/msp430/msp430_public_sw/mcu/msp430/MSPWare/2_40_00_37/exports/MSPWare_2_40_00_37/captivate/docs/users_guide/html/ch_basics.html
