# CR-S405 — Research dossier

**Question:** Why Does a Phone Screen Sometimes Ignore a Very Light Touch?
**Cycle:** 019
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Signal trace near a threshold with noise floor and touch impulse.

## Evidence notes
- The controller must decide whether a signal is real or noise.
- It compares measurements with a baseline and a detection threshold.
- The threshold helps avoid false touches.
- If the signal is too small, the contact may not be accepted.
- Sensor geometry and cover thickness affect sensitivity.
- Noise from the display can also hide a small signal.
- Designers balance sensitivity against accidental activation.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Analog Devices, Projected-Capacitive Touch Systems from the Controller Point of View (2011). Discusses sensor/controller architecture, self vs mutual capacitance, multi-touch, signal-to-noise ratio, display and environmental noise, stylus and glove use. https://www.analog.com/en/resources/technical-articles/projectedcapacitive-touch-systems-from-the-controller-point-of-view.html
- Texas Instruments, CapTIvate Technology Guide — Capacitive Sensing Basics. Explains capacitance, self-capacitance and mutual/projected-capacitance sensing; in mutual-cap systems a finger disrupts the electric-field coupling between Tx and Rx electrodes, reducing measured mutual capacitance. https://software-dl.ti.com/msp430/msp430_public_sw/mcu/msp430/MSPWare/2_40_00_37/exports/MSPWare_2_40_00_37/captivate/docs/users_guide/html/ch_basics.html
