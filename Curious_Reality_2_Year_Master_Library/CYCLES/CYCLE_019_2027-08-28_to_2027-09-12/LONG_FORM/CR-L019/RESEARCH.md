# CR-L019 — Research dossier

**Central question:** How Does a Touchscreen Know Exactly Where You Touched?
**Editorial theme:** The invisible electric-field grid that converts touch into coordinates.
**Research classification:** Source-backed engineering explainer. Claims below are bounded to the cited technical documents and standards; implementation details vary.

## Central mechanism
A projected-capacitive touchscreen estimates touch position by measuring changes in capacitance across a patterned electrode grid. In common mutual-capacitance panels, transmitter (Tx) and receiver (Rx) electrodes form insulated crossings; a finger perturbs the electric field and changes the coupling measured at nearby nodes. A controller scans and processes the pattern to estimate X/Y coordinates and separate multiple contacts. This is not a pressure measurement or a camera image, and implementation details vary by device.

## Established findings
- A mutual-capacitance sensor uses transmitter and receiver electrodes whose intersections form sensing nodes.
- A finger near a mutual-capacitance node disrupts the electric field and reduces measured coupling between Tx and Rx.
- Controllers estimate touch coordinates from a pattern of measurements across the matrix.
- Mutual-capacitance designs can support multiple simultaneous touches.
- Self-capacitance measures an electrode relative to ground and usually changes in the opposite direction to mutual-cap touch sensing.
- Water, gloves and electromagnetic noise can affect touch sensing.
- A standard capacitive panel does not inherently measure applied force.

## Uncertainty and context
- Specific sensor layouts, electrode materials and scan strategies vary by manufacturer and product.
- Signal processing details and coordinate-estimation algorithms are often proprietary.
- Water, glove and noise performance depend on the complete sensor-controller stack and cannot be generalized from one application note.

## What must not be claimed
- Every touchscreen uses an identical two-layer electrode stack.
- All touchscreens use mutual capacitance; self-capacitance and other sensing technologies exist.
- A standard capacitive screen directly measures finger pressure.
- Water or every glove always causes the same touch behaviour.
- The sensor has one physical detector under every display pixel.

## Source register
- Texas Instruments, CapTIvate Technology Guide — Capacitive Sensing Basics. Explains capacitance, self-capacitance and mutual/projected-capacitance sensing; in mutual-cap systems a finger disrupts the electric-field coupling between Tx and Rx electrodes, reducing measured mutual capacitance. https://software-dl.ti.com/msp430/msp430_public_sw/mcu/msp430/MSPWare/2_40_00_37/exports/MSPWare_2_40_00_37/captivate/docs/users_guide/html/ch_basics.html
- Todd O’Connor, Microchip Technology, TB3064 / DS93064A, mTouch Projected Capacitive Touch Screen Sensing Theory of Operation. Describes orthogonal insulated electrode layers, commonly transparent conductive ITO, Tx/Rx intersections, mutual-capacitance measurement and coordinate mapping for multi-touch. https://ww1.microchip.com/downloads/en/DeviceDoc/93064A.pdf
- Analog Devices, Projected-Capacitive Touch Systems from the Controller Point of View (2011). Discusses sensor/controller architecture, self vs mutual capacitance, multi-touch, signal-to-noise ratio, display and environmental noise, stylus and glove use. https://www.analog.com/en/resources/technical-articles/projectedcapacitive-touch-systems-from-the-controller-point-of-view.html
- NXP Semiconductors, AN12083, Capacitive Touch software and sensitivity test results on LPC800 CAPTouch Module (2017). Reports one demonstrator’s tested results for plastic/rubber gloves, water and electromagnetic interference; these are implementation-specific results, not universal guarantees. https://www.nxp.com/docs/en/application-note/AN12083.pdf
- MIT Touch Technology Brief, Projected Capacitive Technology. Describes self-capacitance and mutual-capacitance detection, and how measured capacitance changes are converted to X/Y positions. https://circuits.mit.edu/_static/S26/labs/rc/3m_capsense.pdf

## Production representation rules
- Use a real device or real network equipment for documentary footage where possible.
- Label cross-sections, electric fields, packet flows and routing diagrams as explanatory visualization or standards-based schematic.
- Do not invent numerical scan rates, capacitance values, internet latency, route counts or provider rankings.
- Keep the visual explanation aligned to the cited source's actual scope.
