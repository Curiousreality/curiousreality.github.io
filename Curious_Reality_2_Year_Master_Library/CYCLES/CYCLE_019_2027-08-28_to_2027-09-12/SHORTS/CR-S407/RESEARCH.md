# CR-S407 — Research dossier

**Question:** Why Does a Wet Finger Sometimes Work Better Than a Gloved One?
**Cycle:** 019
**Relationship:** LONG_RELATED
**Anchor connection:** How Does a Touchscreen Know Exactly Where You Touched?

## Core mechanism / explanation
Comparative field visualizations: fingertip, thin wet film, insulating glove.

## Evidence notes
- A glove adds another insulating distance.
- Water changes the electric field in a different way.
- A small amount of moisture may improve some contact coupling.
- A broad water film can create false or unstable changes.
- Controller algorithms must classify the spatial pattern.
- The result varies with water amount and device construction.
- A single demo’s result cannot describe all screens.

## Claim boundaries
- Keep each statement within the scope of its technical guide, standard or demonstrator.
- Explain schematic fields, packet flows and hardware cutaways as technical visualization, not recorded imagery.
- Device implementation and network policy can differ; avoid universalizing one design or operator.

## Sources
- Texas Instruments, CapTIvate Technology Guide — Capacitive Sensing Basics. Explains capacitance, self-capacitance and mutual/projected-capacitance sensing; in mutual-cap systems a finger disrupts the electric-field coupling between Tx and Rx electrodes, reducing measured mutual capacitance. https://software-dl.ti.com/msp430/msp430_public_sw/mcu/msp430/MSPWare/2_40_00_37/exports/MSPWare_2_40_00_37/captivate/docs/users_guide/html/ch_basics.html
- NXP Semiconductors, AN12083, Capacitive Touch software and sensitivity test results on LPC800 CAPTouch Module (2017). Reports one demonstrator’s tested results for plastic/rubber gloves, water and electromagnetic interference; these are implementation-specific results, not universal guarantees. https://www.nxp.com/docs/en/application-note/AN12083.pdf
