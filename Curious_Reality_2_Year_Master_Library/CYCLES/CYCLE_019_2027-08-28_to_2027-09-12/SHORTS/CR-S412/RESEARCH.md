# CR-S412 — Research dossier

**Question:** What Is the Difference Between Self and Mutual Capacitance?
**Cycle:** 019
**Relationship:** STANDALONE
**Anchor connection:** Standalone; distinct question and viewer payoff.

## Core mechanism / explanation
Side-by-side self-cap electrode-to-ground and mutual-cap Tx/Rx diagrams.

## Evidence notes
- Self-capacitance measures an electrode relative to ground.
- A finger typically increases that measured capacitance.
- Mutual capacitance measures coupling between two defined electrodes.
- A finger can reduce that coupling by disturbing the field.
- The two methods have different strengths and trade-offs.
- Self-capacitance can be simpler for basic touch regions.
- Mutual-capacitance grids support dense multi-touch sensing.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Texas Instruments, CapTIvate Technology Guide — Capacitive Sensing Basics. Explains capacitance, self-capacitance and mutual/projected-capacitance sensing; in mutual-cap systems a finger disrupts the electric-field coupling between Tx and Rx electrodes, reducing measured mutual capacitance. https://software-dl.ti.com/msp430/msp430_public_sw/mcu/msp430/MSPWare/2_40_00_37/exports/MSPWare_2_40_00_37/captivate/docs/users_guide/html/ch_basics.html
- Analog Devices, Projected-Capacitive Touch Systems from the Controller Point of View (2011). Discusses sensor/controller architecture, self vs mutual capacitance, multi-touch, signal-to-noise ratio, display and environmental noise, stylus and glove use. https://www.analog.com/en/resources/technical-articles/projectedcapacitive-touch-systems-from-the-controller-point-of-view.html
