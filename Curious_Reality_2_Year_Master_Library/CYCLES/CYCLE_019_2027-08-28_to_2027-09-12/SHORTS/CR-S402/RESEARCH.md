# CR-S402 — Research dossier

**Question:** Why Do Some Gloves Work on Touchscreens?
**Cycle:** 019
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Thin and thick glove comparison with field penetration / reduced coupling.

## Evidence notes
- The sensor responds to an electrical coupling change.
- A thick insulating glove increases the distance to the finger.
- That can make the signal too small to detect.
- Thin gloves or conductive fingertip materials may still couple enough.
- Controllers can also use different sensitivity thresholds.
- One NXP demo passed a plastic-glove test with its specific setup.
- A different device may behave differently.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- NXP Semiconductors, AN12083, Capacitive Touch software and sensitivity test results on LPC800 CAPTouch Module (2017). Reports one demonstrator’s tested results for plastic/rubber gloves, water and electromagnetic interference; these are implementation-specific results, not universal guarantees. https://www.nxp.com/docs/en/application-note/AN12083.pdf
- Analog Devices, Projected-Capacitive Touch Systems from the Controller Point of View (2011). Discusses sensor/controller architecture, self vs mutual capacitance, multi-touch, signal-to-noise ratio, display and environmental noise, stylus and glove use. https://www.analog.com/en/resources/technical-articles/projectedcapacitive-touch-systems-from-the-controller-point-of-view.html
- Texas Instruments, CapTIvate Technology Guide — Capacitive Sensing Basics. Explains capacitance, self-capacitance and mutual/projected-capacitance sensing; in mutual-cap systems a finger disrupts the electric-field coupling between Tx and Rx electrodes, reducing measured mutual capacitance. https://software-dl.ti.com/msp430/msp430_public_sw/mcu/msp430/MSPWare/2_40_00_37/exports/MSPWare_2_40_00_37/captivate/docs/users_guide/html/ch_basics.html
