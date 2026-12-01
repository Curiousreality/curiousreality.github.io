# CR-S411 — Research dossier

**Question:** Why Does a Finger Create More Than One Changed Sensor Node?
**Cycle:** 019
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Fingertip field footprint across multiple crossed electrode nodes.

## Evidence notes
- Its contact area spreads across nearby electrodes.
- The electric field also extends through the cover glass.
- That means several nodes can change together.
- The controller reads a spatial pattern rather than one on-off switch.
- The strongest response may not be exactly at the centre.
- Interpolation estimates a more stable coordinate.
- Contact angle and skin condition affect the pattern.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Todd O’Connor, Microchip Technology, TB3064 / DS93064A, mTouch Projected Capacitive Touch Screen Sensing Theory of Operation. Describes orthogonal insulated electrode layers, commonly transparent conductive ITO, Tx/Rx intersections, mutual-capacitance measurement and coordinate mapping for multi-touch. https://ww1.microchip.com/downloads/en/DeviceDoc/93064A.pdf
- Texas Instruments, CapTIvate Technology Guide — Capacitive Sensing Basics. Explains capacitance, self-capacitance and mutual/projected-capacitance sensing; in mutual-cap systems a finger disrupts the electric-field coupling between Tx and Rx electrodes, reducing measured mutual capacitance. https://software-dl.ti.com/msp430/msp430_public_sw/mcu/msp430/MSPWare/2_40_00_37/exports/MSPWare_2_40_00_37/captivate/docs/users_guide/html/ch_basics.html
